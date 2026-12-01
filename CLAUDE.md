# CLAUDE.md — tfmodule-aws-api-gateway

이 문서는 Claude Code가 본 저장소에서 작업할 때 반드시 따르는 규칙을 정의한다. 구현 세부 로직은 코드가 기준이다.

IMPORTANT: 이 모듈은 여러 프로젝트가 git 태그로 고정해 쓰는 공유 모듈이다. 변수·출력의 삭제·이름 변경·기본값 변경, `parent_ids` 인터페이스 변경, `required_version`·provider 버전 상향은 사용자에게 영향 범위를 알리고 확인받은 뒤에만 진행한다.

## 1. 프로젝트 개요

- 프로젝트명: `tfmodule-aws-api-gateway`
- 주 언어: Terraform (HCL)
- 기본 브랜치: `main`
- 배포 방식: git 태그(`v1.x.x`). 소비 프로젝트가 `?ref=v1.x.x`로 버전을 고정해 참조한다

AWS API Gateway **REST API**를 구성하는 재사용 Terraform 모듈이다. 루트 모듈과 네 개의 서브모듈로 "API 본체 → 경로(리소스) 계층 → 메서드/백엔드 통합 → 스테이지 배포 → 커스텀 도메인"을 조립한다. 사용법과 예시는 `README.md`에 둔다.

## 2. 기술 스택

| 구분 | 값 |
| --- | --- |
| 언어 | Terraform 100% |
| Terraform·AWS provider 요구 버전 | 각 모듈의 `versions.tf` (루트와 모든 서브모듈이 같은 제약을 쓴다) |
| 패키지 매니저 | 해당 없음 |
| CI 시스템 | 미탐지 |
| 문서 도구 | terraform-docs (README의 표, 각 서브모듈의 `HELP.md`) |

## 3. 디렉터리 구조

| 경로 | 역할 |
| --- | --- |
| `(root)` | REST API 본체, CloudWatch 로깅용 계정 설정(`create_api_account`), `context` 입력 정의, 하위 모듈로 넘길 `ids` 출력 |
| `resource/` | API 경로 한 단계 생성. 상위의 `ids`를 `parent_ids`로 받아 계층을 이어간다 |
| `method/` | 메서드 + 통합 + (메서드/통합) 응답. CORS preflight용 MOCK+OPTIONS 특수 처리 포함 |
| `stage/` | 배포·스테이지·메서드 설정, 액세스 로그 그룹, WAF Web ACL 연결 |
| `domain/` | REGIONAL/EDGE 커스텀 도메인, ACM 인증서 조회, Route53 A(alias) 레코드 |

`examples/`, `test-modules/`, `target/`, `logs/`, `dist/`는 `.gitignore` 대상인 로컬 작업 디렉터리다. 커밋하지 않으며 모듈 코드에서 참조하지 않는다.

모듈을 이어 주는 인터페이스는 `ids = { rest_api_id, resource_id }` 객체다. 루트 모듈은 루트 경로(`/`)의 ID를, `resource` 모듈은 자신이 만든 경로의 ID를 `ids`로 내보내고, 하위 `resource`·`method` 모듈은 이를 `parent_ids`로 받는다. `stage`는 `rest_api_id`와 `context`를, `domain`은 `context`만 받는다.

작업 전에 알아야 할 설계 포인트는 다음과 같다.

- `context` 타입이 모듈마다 다르며 의도된 차이다. 루트 모듈은 필드가 고정된 object이고, `stage`·`domain`은 `any`다. `domain`은 루트 object에 없는 `context.domain`을 쓴다. 루트 object에 필드를 추가할 때는 `tfmodule-context`가 실제로 제공하는 필드인지 확인한다.
- `create_api_account`는 AWS 계정·리전당 하나만 존재하는 전역 설정(`aws_api_gateway_account`)을 바꾼다. 기본값은 `false`이며 같은 계정의 모듈 인스턴스 중 하나에서만 켠다. `stage`의 `logging_level`·`metrics_enabled`는 이 설정이 있어야 동작한다.
- `disable_execute_api_endpoint`(루트)는 기본 `execute-api` 엔드포인트를 막아 커스텀 도메인으로만 접근하게 한다. 스테이지를 재배포해야 반영된다.
- `method` 모듈은 별도 지정이 없으면 200 상태의 메서드 응답과 통합 응답을 함께 만든다(`create_response = false`로 생략).
- `stage`의 재배포는 `redeployment` 문자열의 SHA1 해시 변화로 트리거된다. API를 정의한 파일 내용을 넘기는 것이 관례다.
- `domain` 모듈은 `create` 변수가 없고 `endpoint_type`에 따라 REGIONAL 또는 EDGE 도메인 중 하나만 만든다. ACM 인증서는 기본 도메인(`domain` 또는 `context.domain`) 이름으로 조회하므로, 서브도메인을 포함하는(와일드카드 등) 발급 완료 인증서가 있어야 한다.

참고할 문서는 다음과 같다.

- `README.md`(영문), `README-ko.md`(한글) — 사용 예시(HCL)와 루트 모듈의 terraform-docs 표. 두 파일은 같은 내용의 언어별 판본이다
- `<submodule>/HELP.md` — terraform-docs로 생성한 서브모듈별 Inputs/Outputs 표

## 4. 빌드 · 실행 · 테스트 명령

| 구분 | 명령 | 비고 |
| --- | --- | --- |
| 문법 검증 | `terraform init -backend=false && terraform validate` | 루트와 각 서브모듈 디렉터리에서 각각 실행한다 |
| 포맷 검사 | `terraform fmt -check -recursive` | 저장소 전체가 fmt 준수 상태다 |
| 테스트 | `terraform test` | 현재 테스트 파일(`*.tftest.hcl`)이 없다. 7절 참고 |
| plan | `terraform plan` | 이 저장소 단독으로는 실행 불가(`api_name`, `context` 등 필수 입력 없음). 모듈을 소비하는 프로젝트에서 실행한다 |

## 5. 코드 컨벤션

- 조건부 생성: 리소스 생성 여부는 `create` 변수(또는 이를 조합한 local)를 `count`로 제어한다. 예외적으로 `domain` 모듈은 `endpoint_type`으로 생성 대상을 고른다.
- 출력 안전 참조: count 기반 리소스를 output에서 참조할 때는 `try(..., "")` 폴백을 둔다. 같은 생성 조건을 공유하는 리소스 사이에서는 `[0]` 직접 참조를 쓴다. legacy 패턴(`concat(splat)[0]`, `one()`)은 쓰지 않는다.
- 네이밍: 리소스 이름은 `context.name_prefix`를 기반으로 조합한다(API 이름 `<name_prefix>-<api_name>-api`, 로그 그룹 `/apigateway/<name_prefix>-<api_name>-api`, 로깅 역할 `<project>APIGatewayLoggingRole`).
- 태깅: 태그를 지원하는 모든 리소스는 `context.tags`에 `Name` 태그를 합쳐 부여한다.
- 변수 선언: `type`과 `description`을 함께 작성한다. 선택 변수는 보통 `default = null`을 쓰되, 빈 값이 의미를 갖는 경우 `""`, `{}`, `[]`를 기본값으로 둔 변수도 있다.
- 변수 검증: 허용값이 정해진 변수(`endpoint_type`, `type`, `authorization` 등)는 `validation` 블록으로 검증한다. 선택 변수의 검증은 `coalesce(var.x, <기본값>)`으로 null을 통과시킨다.
- 하위 호환: 기존 변수의 기본값 변경도 동작 변경이므로 브레이킹 체인지로 다룬다. 새 변수는 기존 동작을 유지하는 기본값으로 추가한다.
- 문서 언어: 이 저장소는 6절 1항의 `tfmodule` 예외 대상이므로 `README.md`는 영문이다. 한글 판본은 `README-ko.md`에 두며, `CLAUDE.md`·`HELP.md` 등 그 밖의 마크다운은 한글로 작성한다.
- 문서 동기화: 루트 변수·출력을 바꾸면 `README.md`와 `README-ko.md`의 terraform-docs 표를 둘 다 갱신한다. 서브모듈 변수·출력을 바꾸면 해당 `HELP.md`를 갱신한다. 사용 예시나 설명을 바꿀 때도 두 README에 같은 내용을 반영한다.
- 문서 예시 값: 실제 계정 ID, ARN, 도메인을 쓰지 않고 `mycompany.com` 같은 예시 값을 쓴다.

## 6. 필수 작업 지침

<!-- 이 블록은 프로젝트 종류와 무관하게 항상 동일하게 포함된다. 내용을 임의로 수정하거나 축약하지 않는다. -->

#### 1. 언어 및 문서 규칙

- 소스 코드, 주석, 변수 정의는 영문으로 작성한다.
- 마크다운 문서는 한글로 작성한다.
- 단, 프로젝트명이 `tfmodule`로 시작하는 프로젝트에 한하여 `README.md`는 영문으로 작성한다.
- 마크다운 문서의 표 형식은 반드시 한 줄을 띄우고 추가한다.

#### 2. 코드 변경 원칙

- 기존 코드를 먼저 읽는다.
- 작업과 명시적으로 관련된 코드 및 파일만 리팩터링한다. 요청 없이 인접한 함수나 파일을 리팩터링하지 않는다.
- 불필요한 리팩터링을 하지 않는다.
- 사용자의 명시적인 확인 없이 새로운 라이브러리, 패키지를 추가하지 않는다.

#### 3. 보안 원칙

- 크리덴셜, 액세스 키, 토큰, 비밀번호를 소스 코드와 문서에 하드코딩하지 않는다. 환경 변수 또는 시크릿 저장소를 사용한다.
- 로그, 에러 응답, 디버그 출력에 개인정보와 내부 식별자를 노출하지 않는다.
- 커밋 전에 시크릿 패턴 스캔을 수행한다.

#### 4. 테스트 원칙

- 모듈 단위의 기능 구현을 추가하면 Mock 테스트를 작성하고 통과시킨다.
- 버그를 수정할 때는 먼저 실패하는 회귀 테스트를 작성한 다음, 수정 사항을 구현하여 통과시킨다.
- 단위 또는 통합 테스트에서 실제 네트워크 및 외부 API 호출을 금지한다.
- 단위 테스트 프레임워크가 없는 저장소(IaC, 문서 등)는 7절 테스트 정책에 정의한 검증 절차를 대신 따른다.

#### 5. 운영 안전 원칙

- REAL(운영) 환경을 대상으로 하는 파괴적 작업을 금지한다.
- 파괴적인 git 명령은 자동 실행하지 않는다. (`git push --force`, `git reset --hard`, `git clean` 등) 사용자가 명시적으로 요청한 경우에만, 영향 범위를 설명한 뒤 실행한다.
- 커밋과 푸시는 사용자의 요청이 있을 때만 수행한다.

## 7. 테스트 정책

| 항목 | 값 |
| --- | --- |
| 테스트 파일 수 | 0 (`*.tftest.hcl` 없음) |
| 테스트 명령 | `terraform test` |

테스트 작성 규칙은 6절 4항을 따른다. 이 저장소의 검증 절차는 다음과 같다.

1. `terraform fmt -check -recursive`를 통과시킨다.
2. 변경한 모듈 디렉터리마다 `terraform init -backend=false && terraform validate`를 통과시킨다.
3. 기능 추가·버그 수정이면 `mock_provider` 블록을 쓰는 `.tftest.hcl` 테스트를 작성하고 `terraform test`로 통과시킨다.

3번에는 버전 조건이 있다.

- `mock_provider`는 Terraform 1.7 이상에서만 동작한다. 작업 전에 `terraform version`으로 로컬 버전을 확인한다.
- 모듈의 `required_version` 하한은 1.7보다 낮다. 테스트를 실행하려고 `required_version`을 올리지 않는다(소비 프로젝트에 영향을 주는 브레이킹 체인지).
- 로컬 Terraform이 1.7 미만이면 1·2번까지만 수행하고, 테스트를 작성하지 못했다는 사실을 작업 결과에 명시한다.
- TODO(확인 필요): 테스트 파일의 위치(각 모듈의 `tests/` 디렉터리 등)와 파일명 규칙은 첫 테스트를 도입할 때 사용자와 정한다.

## 8. 보안 정책

공통 보안 원칙은 6절 3항을 따른다.

이 저장소는 자체 시크릿·환경 변수·provider 자격 증명을 갖지 않는다. AWS 자격 증명은 모듈을 소비하는 프로젝트의 provider 구성에서 주입되며, ARN·계정 ID·인증서 등 환경 의존 값은 변수 또는 `data` 소스로만 참조한다.

API Gateway 관점의 고려 사항은 다음과 같다.

- `method` 모듈의 `authorization` 기본값은 `NONE`이다. 인증이 필요한 엔드포인트 예시나 기본 설정을 추가할 때는 `AWS_IAM`, `CUSTOM`(+`authorizer_id`), `COGNITO_USER_POOLS`(+`authorizer_id`, `authorization_scopes`) 또는 `api_key_required`를 명시하도록 안내한다.
- `stage`의 `data_trace_enabled`는 요청·응답 본문을 CloudWatch에 기록한다. 운영 환경 예시에서는 기본값(`false`)을 유지한다.

## 9. Git 작업 규칙

| 항목 | 값 |
| --- | --- |
| 원격 저장소 | GitHub `oniops/tfmodule-aws-api-gateway` |
| 브랜치 형식 | `feature/<Jira 티켓 ID>` (예: `feature/OI-1199`) |
| 커밋 제목 형식 | `<Jira 티켓 ID> IaC - <한글 설명>` (예: `OI-1199 IaC - AWS Provider 6.x 기준 모듈 리팩토링`) |
| 머지 방식 | PR을 통해 `main`에 머지 |
| 릴리스 | `v1.x.x` git 태그 |

- 커밋 제목의 티켓 ID는 브랜치명에서 가져온다. 과거 이력의 `DEVT-xxxx - 설명` 형식은 쓰지 않는다.
- 릴리스 태그를 올리면 `README.md`와 `README-ko.md`의 사용 예시(`?ref=v1.x.x`)를 함께 갱신한다.
- 파괴적 git 명령과 커밋·푸시 시점은 6절 5항을 따른다.
