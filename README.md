# tfmodule-aws-api-gateway

Terraform module that provisions an AWS API Gateway **REST API** with its resources, methods, backend integrations, stage deployment, and custom domain.

한국어 문서: [README-ko.md](README-ko.md)

## Overview

The root module creates the REST API itself. Four submodules (`resource`, `method`, `stage`, `domain`) are combined on top of it to build an API in this order:

REST API → resource (path) hierarchy → method / integration → stage deployment → custom domain

The modules are chained through one object, `ids = { rest_api_id, resource_id }`. The root module and every `resource` module export it as the `ids` output, and child `resource` / `method` modules receive it as the `parent_ids` input.

Naming and tagging follow the `context` object produced by [tfmodule-context](https://github.com/oniops/tfmodule-context). Resource names are built from `context.name_prefix` (for example, the REST API is named `{name_prefix}-{api_name}-api`), and `context.tags` is applied to every taggable resource.

## Features

- **REST API** (root module): endpoint type (`EDGE`, `REGIONAL`, `PRIVATE`), binary media types, and an option to disable the default `execute-api` endpoint.
- **Account-level CloudWatch logging** (root module, `create_api_account`): creates the IAM role `{project}APIGatewayLoggingRole` and registers it with `aws_api_gateway_account`.
- **Path hierarchy** (`resource`): one path segment per module instance, including greedy paths such as `{proxy+}`.
- **Methods and integrations** (`method`): `HTTP`, `HTTP_PROXY`, `AWS`, `AWS_PROXY`, and `MOCK` integrations, VPC Link private integrations, method / integration responses, and CORS preflight (`MOCK` + `OPTIONS`).
- **Stage deployment** (`stage`): hash-triggered redeployment, access logs, per-method settings (logging, metrics, caching, throttling), canary settings, X-Ray tracing, cache cluster, and WAFv2 Web ACL association.
- **Custom domain** (`domain`): `REGIONAL` or `EDGE` domain name with ACM certificate lookup and a Route53 alias record.

## Usage

Terraform `>= 1.5.7` and AWS provider `>= 6.0.0` are required by the root module and all submodules (see [Requirements](#requirements)).

Modules are referenced by git tag (`?ref=v1.x.x`). Submodules are addressed by appending `//<submodule>` to the source.

The example below exposes an HTTP backend behind a VPC Link as `/{proxy+}` and deploys it to a stage. `data.aws_lb.openapi` and `data.aws_api_gateway_vpc_link.this` are assumed to be defined by the consuming project.

```hcl

variable "team"             { default = "DevOps" }
variable "api_name"         { default = "demo" }
variable "api_mapping_key"  { default = "demo/v1" }

module "ctx" {
  source  = "git::https://github.com/oniops/tfmodule-context.git?ref=v1.3.5"
  context = {
    project      = "demo"
    region       = "ap-northeast-2"
    environment  = "Development"
    owner        = "demo@mycompany.com"
    customer     = "My Company"
    domain       = "mycompany.com"
    pri_domain   = "mycompany.local"
  }
}


locals {
  account_id       = module.ctx.account_id
  region           = module.ctx.region
  project          = module.ctx.project
  name_prefix      = module.ctx.name_prefix
  openapi_dns_name = data.aws_lb.openapi.dns_name
  deployed_stage   = local.project
  tags             = module.ctx.tags
}

# ROOT
# create_api_account is a global setting that exists once per AWS account and region.
# To use logging_level / metrics_enabled on a stage, set it to true in only one API module instance of the account.
module "api" {
  source             = "git::https://github.com/oniops/tfmodule-aws-api-gateway.git?ref=v1.3.0"
  context            = module.ctx.context
  api_name           = var.api_name
  create_api_account = false
}

# /{proxy+}
module "proxy" {
  source     = "git::https://github.com/oniops/tfmodule-aws-api-gateway.git?ref=v1.3.0//resource"
  parent_ids = module.api.ids
  path_part  = "{proxy+}"
}

# /{proxy+}ANY
module "proxyAny" {
  source             = "git::https://github.com/oniops/tfmodule-aws-api-gateway.git?ref=v1.3.0//method"
  parent_ids         = module.proxy.ids
  http_method        = "ANY"
  type               = "HTTP_PROXY"
  connection_type    = "VPC_LINK"
  connection_id      = data.aws_api_gateway_vpc_link.this.id
  uri                = format("http://%s:9001/platform/v1/{proxy}", local.openapi_dns_name)
  request_parameters = {
    "method.request.path.proxy" = true
  }
  request_parameters_integration = {
    "integration.request.path.proxy" = "method.request.path.proxy"
  }
  passthrough_behavior = "WHEN_NO_MATCH"

  response_models = {
    "application/json" = "Empty"
  }
}

# deploy to stage
module "stage" {
  source             = "git::https://github.com/oniops/tfmodule-aws-api-gateway.git?ref=v1.3.0//stage"
  name               = local.deployed_stage
  api_name           = var.api_name
  context            = module.ctx.context
  rest_api_id        = module.api.rest_api_id
  enable_access_logs = true
  method_settings    = [
    {
      method_path = "*/*"
      settings    = {
        logging_level   = "ERROR"
        metrics_enabled = true
      }
    },
  ]
  depends_on = [
    module.api,
    module.proxyAny,
  ]
}

resource "aws_apigatewayv2_api_mapping" "this" {
  api_id          = module.api.rest_api_id
  domain_name     = "api.mycompany.com"
  api_mapping_key = var.api_mapping_key
  stage           = local.deployed_stage
  depends_on      = [module.stage]
}


```

The `domain` submodule creates the custom domain name only. Mapping an API stage to that domain is done outside the module, as with `aws_apigatewayv2_api_mapping` above.

### resource

Creates one path segment of the API. REST resources are hierarchical, so each instance needs its parent in `parent_ids`: pass the `ids` output of the root module (for a top-level path) or of the upper `resource` module.

```hcl

# /v1
module "v1" {
  source     = "git::https://github.com/oniops/tfmodule-aws-api-gateway.git?ref=v1.3.0//resource"
  parent_ids = module.api.ids
  path_part  = "v1"
}

# /v1/users
module "users" {
  source     = "git::https://github.com/oniops/tfmodule-aws-api-gateway.git?ref=v1.3.0//resource"
  parent_ids = module.v1.ids
  path_part  = "users"
}

# /v1/users/{proxy+} - a greedy path is defined in the `{proxy+}` form.
module "usersProxy" {
  source     = "git::https://github.com/oniops/tfmodule-aws-api-gateway.git?ref=v1.3.0//resource"
  parent_ids = module.users.ids
  path_part  = "{proxy+}"
}

```

Inputs and outputs: [resource/HELP.md](resource/HELP.md)

<br>

### method

Attaches an HTTP method and its backend integration to a resource. `parent_ids` identifies the resource the method belongs to.

The integration `type` is one of `HTTP`, `HTTP_PROXY`, `AWS`, `AWS_PROXY`, or `MOCK`.

- **Authorization**: `authorization` defaults to `NONE`, which leaves the method open. For endpoints that need authentication, set `AWS_IAM`, `CUSTOM` (with `authorizer_id`), or `COGNITO_USER_POOLS` (with `authorizer_id` and optionally `authorization_scopes`), or require an API key with `api_key_required`.
- **Responses**: a method response and an integration response are created together with status code `200` by default. Set `create_response = false` to skip them. Use `status_code` to change the status code, and `response_models`, `response_parameters`, `integration_response_parameters`, `response_templates`, and `selection_pattern` to shape the response.
- **Backend HTTP method**: `http_method_integration` defaults to the value of `http_method`. AWS service integrations such as Lambda can only be invoked with `POST`, so set it explicitly in that case.
- **CORS preflight**: the combination `type = "MOCK"` and `http_method = "OPTIONS"` is treated as a CORS preflight method, and no backend HTTP method is set for it.

```hcl

# GET /v1/users → HTTP backend integration
module "usersGet" {
  source      = "git::https://github.com/oniops/tfmodule-aws-api-gateway.git?ref=v1.3.0//method"
  parent_ids  = module.users.ids
  http_method = "GET"
  type        = "HTTP"
  uri         = "http://backend.mycompany.local/v1/users"

  response_models = {
    "application/json" = "Empty"
  }
}

# OPTIONS /v1/users → MOCK integration (CORS preflight)
module "usersOptions" {
  source      = "git::https://github.com/oniops/tfmodule-aws-api-gateway.git?ref=v1.3.0//method"
  parent_ids  = module.users.ids
  http_method = "OPTIONS"
  type        = "MOCK"

  request_templates = {
    "application/json" = jsonencode({ statusCode = 200 })
  }

  response_models = {
    "application/json" = "Empty"
  }

  response_parameters = {
    "method.response.header.Access-Control-Allow-Origin"  = true
    "method.response.header.Access-Control-Allow-Methods" = true
    "method.response.header.Access-Control-Allow-Headers" = true
  }

  integration_response_parameters = {
    "method.response.header.Access-Control-Allow-Origin"  = "'*'"
    "method.response.header.Access-Control-Allow-Methods" = "'GET, POST, PUT, DELETE, OPTIONS'"
    "method.response.header.Access-Control-Allow-Headers" = "'Origin, Accept, Content-Type, X-Requested-With, Authorization'"
  }
}

```

Inputs and outputs: [method/HELP.md](method/HELP.md)

<br>

### stage

Deploys the API to a stage.

- **Redeployment**: a new deployment is triggered whenever the SHA1 hash of `redeployment` changes. Passing the `jsonencode`-d contents of the files that define the API redeploys it automatically when those files change.
- **Access logs**: with `enable_access_logs = true`, the module creates the CloudWatch log group `/apigateway/{name_prefix}-{api_name}-api` and enables access logging on the stage. `api_name` is used only for this log group name; when `null` is passed, the stage name (`name`) is used instead.
- **Method settings**: `method_settings` defaults to an empty list, and only the listed entries are applied to the stage. `logging_level` and `metrics_enabled` work only when the account-level CloudWatch role is configured (`create_api_account` of the root module). An entry that omits `logging_level` is applied with `INFO`.
- **Request/response body logging**: `data_trace_enabled` writes request and response bodies to CloudWatch. It defaults to `false`; keep it that way in production.
- **WAF**: setting `web_acl_arn` associates a WAFv2 Web ACL with the stage.

```hcl

module "stage" {
  source             = "git::https://github.com/oniops/tfmodule-aws-api-gateway.git?ref=v1.3.0//stage"
  context            = module.ctx.context
  name               = "dev"
  api_name           = var.api_name
  rest_api_id        = module.api.rest_api_id
  enable_access_logs = true
  retention_in_days  = 90

  redeployment = jsonencode([
    file("${path.module}/main.tf"),
  ])

  method_settings = [
    {
      method_path = "*/*"
      settings    = {
        logging_level   = "INFO"
        metrics_enabled = true
      }
    },
  ]
}

```

Inputs and outputs: [stage/HELP.md](stage/HELP.md)

<br>

### domain

An API Gateway endpoint can be `REGIONAL`, `EDGE`, or `PRIVATE`. `REGIONAL` and `EDGE` endpoints can be connected to a public domain, and this submodule creates one of the two according to `endpoint_type` (default `REGIONAL`).

- `REGIONAL` serves clients in the same region and needs an ACM certificate in that region.
- `EDGE` serves geographically distributed clients through CloudFront and therefore needs an ACM certificate issued in `us-east-1`.

The full domain name is built as `<public_domain_prefix>.<domain>`. When `domain` is not set, `context.domain` is used.

The ACM certificate is looked up by the base domain name (`domain`), taking the most recent certificate in `ISSUED` status. That certificate must cover `<public_domain_prefix>.<domain>`, for example as a `*.<domain>` wildcard.

With `exists_public_hosting_zone = true` (default), the module looks up the public Route53 hosted zone of the domain and creates an alias A record. When DNS is managed outside the module, set it to `false` and use the `gateway_domain_name` output as the record target.

Unlike the other modules, `domain` has no `create` variable.

```hcl

# api.mycompany.com → API Gateway REGIONAL custom domain
module "domain" {
  source               = "git::https://github.com/oniops/tfmodule-aws-api-gateway.git?ref=v1.3.0//domain"
  context              = module.ctx.context
  public_domain_prefix = "api"
  endpoint_type        = "REGIONAL"
}

```

- [API endpoint types for REST APIs in API Gateway](https://docs.aws.amazon.com/apigateway/latest/developerguide/api-gateway-api-endpoint-types.html)

Inputs and outputs: [domain/HELP.md](domain/HELP.md)

## Module structure

| Path | Role | Chaining input |
| ---- | ---- | -------------- |
| `(root)` | REST API, optional account-level CloudWatch logging role, `ids` output | `context` |
| `resource/` | One path segment of the API | `parent_ids` |
| `method/` | Method, integration, method / integration responses | `parent_ids` |
| `stage/` | Deployment, stage, method settings, access log group, WAF association | `rest_api_id`, `context` |
| `domain/` | Custom domain name, ACM certificate lookup, Route53 alias record | `context` |

The `context` type differs between modules. The root module declares it as an object with fixed fields (see [Inputs](#inputs)), while `stage` and `domain` accept `any`. `domain` reads `context.domain`, which is not part of the root object.

## Requirements

| Name | Version |
| ---- | ------- |
| <a name="requirement_terraform"></a> [terraform](#requirement\_terraform) | `>= 1.5.7` |
| <a name="requirement_aws"></a> [aws](#requirement\_aws) | `>= 6.0.0` |

## Providers

| Name | Version |
| ---- | ------- |
| <a name="provider_aws"></a> [aws](#provider\_aws) | `>= 6.0.0` |

## Modules

No modules.

## Resources

| Name | Type |
| ---- | ---- |
| [aws_api_gateway_account.apigw_account](https://registry.terraform.io/providers/hashicorp/aws/latest/docs/resources/api_gateway_account) | resource |
| [aws_api_gateway_rest_api.this](https://registry.terraform.io/providers/hashicorp/aws/latest/docs/resources/api_gateway_rest_api) | resource |
| [aws_iam_role.apigw](https://registry.terraform.io/providers/hashicorp/aws/latest/docs/resources/iam_role) | resource |
| [aws_iam_role_policy_attachment.apigw_logging](https://registry.terraform.io/providers/hashicorp/aws/latest/docs/resources/iam_role_policy_attachment) | resource |
| [aws_iam_policy.apigw_cw](https://registry.terraform.io/providers/hashicorp/aws/latest/docs/data-sources/iam_policy) | data source |
| [aws_iam_policy_document.assume_apigw](https://registry.terraform.io/providers/hashicorp/aws/latest/docs/data-sources/iam_policy_document) | data source |

## Inputs

| Name | Description | Type | Default | Required |
| ---- | ----------- | ---- | ------- | :------: |
| <a name="input_api_name"></a> [api\_name](#input\_api\_name) | The name of the API Gateway REST API. The full resource name is built as '{name\_prefix}-{api\_name}-api'. | `string` | n/a | yes |
| <a name="input_binary_media_types"></a> [binary\_media\_types](#input\_binary\_media\_types) | List of binary media types (MIME types) supported by the REST API, such as 'application/octet-stream' or 'image/png'. By default, the REST API supports only UTF-8-encoded text payloads. | `list(string)` | `null` | no |
| <a name="input_context"></a> [context](#input\_context) | Provides standardized naming policy and attribute information for data source reference to define cloud resources for a Project. | <pre>object({<br/>    region       = string # describe default region to create a resource from aws<br/>    project      = string # project name is usally account's project name or platform name<br/>    environment  = string # Runtime Environment such as develop, stage, production<br/>    owner        = string # project owner<br/>    team         = string # Team name of Devops Transformation<br/>    name_prefix  = string # resource name prefix<br/>    pri_domain   = string # private domain name (ex, tools.customer.co.kr)<br/>    tags         = map(string)<br/>  })</pre> | n/a | yes |
| <a name="input_create"></a> [create](#input\_create) | If true, creates the API Gateway REST API. Set to false to skip resource creation while keeping the module wired in. | `bool` | `true` | no |
| <a name="input_create_api_account"></a> [create\_api\_account](#input\_create\_api\_account) | If true, creates an IAM role for pushing logs to CloudWatch and registers it on the account-level API Gateway settings (aws\_api\_gateway\_account). This setting is global per AWS account and region, so enable it in only one module instance. | `bool` | `false` | no |
| <a name="input_description"></a> [description](#input\_description) | The description of the API Gateway REST API. If not set, defaults to '{full API name} RestAPI Gateway'. | `string` | `null` | no |
| <a name="input_disable_execute_api_endpoint"></a> [disable\_execute\_api\_endpoint](#input\_disable\_execute\_api\_endpoint) | If true, disables the default execute-api endpoint ('https://{api\_id}.execute-api.{region}.amazonaws.com') so that clients can reach the REST API only through a custom domain name. The change takes effect after the stage is redeployed. | `bool` | `false` | no |
| <a name="input_endpoint_type"></a> [endpoint\_type](#input\_endpoint\_type) | Endpoint type of the REST API, one of EDGE, REGIONAL or PRIVATE. If not set, the endpoint\_configuration block is omitted and AWS defaults to EDGE. | `string` | `null` | no |

## Outputs

| Name | Description |
| ---- | ----------- |
| <a name="output_api_gw_name"></a> [api\_gw\_name](#output\_api\_gw\_name) | The full name of the API Gateway REST API, built as '{name\_prefix}-{api\_name}-api'. |
| <a name="output_cloudwatch_role_arn"></a> [cloudwatch\_role\_arn](#output\_cloudwatch\_role\_arn) | The ARN of the IAM role registered on the account-level API Gateway settings for CloudWatch logging. Returns an empty string unless create\_api\_account is true. |
| <a name="output_ids"></a> [ids](#output\_ids) | Object containing rest\_api\_id and the root resource\_id. Pass this as 'parent\_ids' to the resource and method submodules to chain the API hierarchy. |
| <a name="output_resource_id"></a> [resource\_id](#output\_resource\_id) | The resource ID of the REST API's root resource ('/'). Returns an empty string if the REST API is not created. |
| <a name="output_rest_api_id"></a> [rest\_api\_id](#output\_rest\_api\_id) | The ID of the REST API. Returns an empty string if the REST API is not created. |
