<!--
Replace this comment with an introduction about the module!
Text and markdown up here will be preserved over time,
while the rest of the wiki page is generated from the release process.
-->
<!-- WARNING: Sections below this comment will be replaced and/or added to automatically. -->

<!-- BEGIN DOCS -->
# Module Location
To use this module in your Terraform, use the below source value.
```hcl
module "s3_copy_module" {
  source = "git::https://github.com/idragoi/test-tf-monorepo.git?ref=s3_copy_module/v1.0.1"
  # also any inputs for the module (see below)
}
```
# Module Attributes

<!-- BEGIN_TF_DOCS -->
## Requirements

| Name | Version |
|------|---------|
| <a name="requirement_terraform"></a> [terraform](#requirement\_terraform) | >= 1.9.4 |
| <a name="requirement_aws"></a> [aws](#requirement\_aws) | >= 5.0 |

## Providers

| Name | Version |
|------|---------|
| <a name="provider_aws"></a> [aws](#provider\_aws) | >= 5.0 |

## Modules

| Name | Source | Version |
|------|--------|---------|
| <a name="module_eventbridge_lambda_schedule"></a> [eventbridge\_lambda\_schedule](#module\_eventbridge\_lambda\_schedule) | terraform-aws-modules/eventbridge/aws | 3.11.0 |
| <a name="module_lambda_function"></a> [lambda\_function](#module\_lambda\_function) | terraform-aws-modules/lambda/aws | 7.9.0 |
| <a name="module_ssm_parameter"></a> [ssm\_parameter](#module\_ssm\_parameter) | terraform-aws-modules/ssm-parameter/aws | 1.1.1 |
| <a name="module_target_s3_bucket"></a> [target\_s3\_bucket](#module\_target\_s3\_bucket) | terraform-aws-modules/s3-bucket/aws | 4.1.2 |

## Resources

| Name | Type |
|------|------|
| [aws_iam_policy_document.bucket_policy](https://registry.terraform.io/providers/hashicorp/aws/latest/docs/data-sources/iam_policy_document) | data source |

## Inputs

| Name | Description | Type | Default | Required |
|------|-------------|------|---------|:--------:|
| <a name="input_copy_logs_role_arn"></a> [copy\_logs\_role\_arn](#input\_copy\_logs\_role\_arn) | ARN of the IAM role with permissions to copy logs from source bucket | `string` | n/a | yes |
| <a name="input_copy_objects_start_date"></a> [copy\_objects\_start\_date](#input\_copy\_objects\_start\_date) | The date from which we start to copy S3 objects. | `string` | n/a | yes |
| <a name="input_description"></a> [description](#input\_description) | Module instance description | `string` | n/a | yes |
| <a name="input_environment"></a> [environment](#input\_environment) | Module environment type. | `string` | n/a | yes |
| <a name="input_lambda_function_security_group_list"></a> [lambda\_function\_security\_group\_list](#input\_lambda\_function\_security\_group\_list) | List of security group ids when Lambda Function should run in the VPC. | `list(string)` | n/a | yes |
| <a name="input_lambda_function_vpc_subnet_list"></a> [lambda\_function\_vpc\_subnet\_list](#input\_lambda\_function\_vpc\_subnet\_list) | List of subnet ids when Lambda Function should run in the VPC. Usually private or intra subnets. | `list(string)` | n/a | yes |
| <a name="input_module_name"></a> [module\_name](#input\_module\_name) | Name of the module. Will be used as prefix for module resources. | `string` | n/a | yes |
| <a name="input_source_bucket_log_prefix"></a> [source\_bucket\_log\_prefix](#input\_source\_bucket\_log\_prefix) | S3 prefix from the source bucket where logs are stored | `string` | n/a | yes |
| <a name="input_source_bucket_name"></a> [source\_bucket\_name](#input\_source\_bucket\_name) | Name of the source S3 bucket | `string` | n/a | yes |
| <a name="input_copy_schedule"></a> [copy\_schedule](#input\_copy\_schedule) | Trigger for Lambda function to copy logs. Defaults to 3AM daily. | `string` | `"cron(0 3 * * ? *)"` | no |
| <a name="input_encryption_config"></a> [encryption\_config](#input\_encryption\_config) | Map containing server-side encryption configuration. | `map(any)` | <pre>{<br>  "rule": {<br>    "apply_server_side_encryption_by_default": {<br>      "kms_master_key_id": "aws/s3",<br>      "sse_algorithm": "aws:kms"<br>    },<br>    "bucket_key_enabled": true<br>  }<br>}</pre> | no |
| <a name="input_lambda_function_memory_size"></a> [lambda\_function\_memory\_size](#input\_lambda\_function\_memory\_size) | Amount of memory in MB your Lambda Function can use at runtime. Valid value between 128 MB to 10,240 MB (10 GB), in 64 MB increments. | `number` | `128` | no |
| <a name="input_lambda_function_storage_size"></a> [lambda\_function\_storage\_size](#input\_lambda\_function\_storage\_size) | Amount of ephemeral storage (/tmp) in MB your Lambda Function can use at runtime. Valid value between 512 MB to 10,240 MB (10 GB). | `number` | `512` | no |
| <a name="input_lambda_logging_level"></a> [lambda\_logging\_level](#input\_lambda\_logging\_level) | Lambda logging level. Defaults to INFO | `string` | `"INFO"` | no |
| <a name="input_versioning_config"></a> [versioning\_config](#input\_versioning\_config) | Map containing versioning configuration. | `map(any)` | <pre>{<br>  "mfa_delete": false,<br>  "status": false<br>}</pre> | no |

## Outputs

| Name | Description |
|------|-------------|
| <a name="output_eventbridge_rule_arns"></a> [eventbridge\_rule\_arns](#output\_eventbridge\_rule\_arns) | The EventBridge Rule ARNs |
| <a name="output_lambda_cloudwatch_log_group_arn"></a> [lambda\_cloudwatch\_log\_group\_arn](#output\_lambda\_cloudwatch\_log\_group\_arn) | The ARN of the Cloudwatch Log Group |
| <a name="output_lambda_function_arn"></a> [lambda\_function\_arn](#output\_lambda\_function\_arn) | The ARN of the Lambda Function |
| <a name="output_lambda_role_arn"></a> [lambda\_role\_arn](#output\_lambda\_role\_arn) | The ARN of the IAM role created for the Lambda Function |
| <a name="output_s3_bucket_arn"></a> [s3\_bucket\_arn](#output\_s3\_bucket\_arn) | The ARN of the bucket. Will be of format arn:aws:s3:::bucketname. |
| <a name="output_s3_bucket_id"></a> [s3\_bucket\_id](#output\_s3\_bucket\_id) | The name of the bucket. |
| <a name="output_ssm_parameter_arn"></a> [ssm\_parameter\_arn](#output\_ssm\_parameter\_arn) | The ARN of the parameter |
<!-- END_TF_DOCS -->
<!-- END DOCS -->
