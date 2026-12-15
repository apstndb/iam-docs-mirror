---
name: documents/docs.cloud.google.com/sdk/gcloud/reference/iam/principal-access-boundary-policies/update
uri: https://docs.cloud.google.com/sdk/gcloud/reference/iam/principal-access-boundary-policies/update
title: gcloud iam principal-access-boundary-policies update
description: Offers tools and libraries that allow you to create and manage resources across Google Cloud.
data_source: docs.cloud.google.com
---

NAME

gcloud iam principal-access-boundary-policies update - update PrincipalAccessBoundaryPolicy instance

SYNOPSIS

`gcloud iam principal-access-boundary-policies update` ( [`PRINCIPAL_ACCESS_BOUNDARY_POLICY`](https://docs.cloud.google.com/sdk/gcloud/reference/iam/principal-access-boundary-policies/update#PRINCIPAL_ACCESS_BOUNDARY_POLICY) : [`--location`](https://docs.cloud.google.com/sdk/gcloud/reference/iam/principal-access-boundary-policies/update#--location) = `LOCATION` [`--organization`](https://docs.cloud.google.com/sdk/gcloud/reference/iam/principal-access-boundary-policies/update#--organization) = `ORGANIZATION` ) \[ [`--async`](https://docs.cloud.google.com/sdk/gcloud/reference/iam/principal-access-boundary-policies/update#--async) \] \[ [`--display-name`](https://docs.cloud.google.com/sdk/gcloud/reference/iam/principal-access-boundary-policies/update#--display-name) = `DISPLAY_NAME` \] \[ [`--etag`](https://docs.cloud.google.com/sdk/gcloud/reference/iam/principal-access-boundary-policies/update#--etag) = `ETAG` \] \[ [`--annotations`](https://docs.cloud.google.com/sdk/gcloud/reference/iam/principal-access-boundary-policies/update#--annotations) =\[ `ANNOTATIONS` , …\] \| [`--update-annotations`](https://docs.cloud.google.com/sdk/gcloud/reference/iam/principal-access-boundary-policies/update#--update-annotations) =\[ `UPDATE_ANNOTATIONS` , …\] [`--clear-annotations`](https://docs.cloud.google.com/sdk/gcloud/reference/iam/principal-access-boundary-policies/update#--clear-annotations) \| [`--remove-annotations`](https://docs.cloud.google.com/sdk/gcloud/reference/iam/principal-access-boundary-policies/update#--remove-annotations) = `REMOVE_ANNOTATIONS` \] \[ [`--clear-details`](https://docs.cloud.google.com/sdk/gcloud/reference/iam/principal-access-boundary-policies/update#--clear-details) [`--details-enforcement-version`](https://docs.cloud.google.com/sdk/gcloud/reference/iam/principal-access-boundary-policies/update#--details-enforcement-version) = `DETAILS_ENFORCEMENT_VERSION` [`--details-rules`](https://docs.cloud.google.com/sdk/gcloud/reference/iam/principal-access-boundary-policies/update#--details-rules) =\[ `description` = `DESCRIPTION` \], \[ `effect` = `EFFECT` \], \[ `resources` = `RESOURCES` \] \| [`--add-details-rules`](https://docs.cloud.google.com/sdk/gcloud/reference/iam/principal-access-boundary-policies/update#--add-details-rules) =\[ `description` = `DESCRIPTION` \], \[ `effect` = `EFFECT` \], \[ `resources` = `RESOURCES` \] [`--clear-details-rules`](https://docs.cloud.google.com/sdk/gcloud/reference/iam/principal-access-boundary-policies/update#--clear-details-rules) \| [`--remove-details-rules`](https://docs.cloud.google.com/sdk/gcloud/reference/iam/principal-access-boundary-policies/update#--remove-details-rules) =\[ `description` = `DESCRIPTION` \], \[ `effect` = `EFFECT` \], \[ `resources` = `RESOURCES` \]\] \[ [`GCLOUD_WIDE_FLAG`](https://docs.cloud.google.com/sdk/gcloud/reference/iam/principal-access-boundary-policies/update#GCLOUD-WIDE-FLAGS)` …` \]

DESCRIPTION

Update PrincipalAccessBoundaryPolicy instance.

EXAMPLES

To update display name of `my-policy` in organization `123` , run:

```bash
gcloud iam principal-access-boundary-policies update my-policy --organization=123 --location=global --display-name=new-display-name
```

POSITIONAL ARGUMENTS

PrincipalAccessBoundaryPolicy resource - Identifier. The resource name of the principal access boundary policy.

The following format is supported: `organizations/{organization_id}/locations/{location}/principalAccessBoundaryPolicies/{policy_id}` The arguments in this group can be used to specify the attributes of this resource.

This must be specified.

`PRINCIPAL_ACCESS_BOUNDARY_POLICY`  
ID of the principalAccessBoundaryPolicy or fully qualified identifier for the principalAccessBoundaryPolicy.

To set the `principal_access_boundary_policy` attribute:

- provide the argument `principal_access_boundary_policy` on the command line.

This positional argument must be specified if any of the other arguments in this group are specified.

`--location` = `LOCATION`  
The location id of the principalAccessBoundaryPolicy resource.

To set the `location` attribute:

- provide the argument `principal_access_boundary_policy` on the command line with a fully specified name;
- provide the argument `--location` on the command line.

`--organization` = `ORGANIZATION`  
The organization id of the principalAccessBoundaryPolicy resource.

To set the `organization` attribute:

- provide the argument `principal_access_boundary_policy` on the command line with a fully specified name;
- provide the argument `--organization` on the command line.

FLAGS

`--async`

Return immediately, without waiting for the operation in progress to complete.

`--display-name` = `DISPLAY_NAME`

The description of the principal access boundary policy. Must be less than or equal to 63 characters.

`--etag` = `ETAG`

The etag for the principal access boundary. If this is provided on update, it must match the server's etag.

Update annotations.

At most one of these can be specified:

`--annotations` =\[ `ANNOTATIONS` ,…\]

Set annotations to new value. User defined annotations. See <https://google.aip.dev/148#annotations> for more details such as format and size limitations.

`KEY`  
Sets `KEY` value.

`VALUE`  
Sets `VALUE` value.

`Shorthand Example:`

```bash
--annotations=string=string
```

`JSON Example:`

```bash
--annotations='{"string": "string"}'
```

`File Example:`

```bash
--annotations=path_to_file.(yaml|json)
```

Or at least one of these can be specified:

`--update-annotations` =\[ `UPDATE_ANNOTATIONS` ,…\]

Update annotations value or add key value pair. User defined annotations. See <https://google.aip.dev/148#annotations> for more details such as format and size limitations.

`KEY`  
Sets `KEY` value.

`VALUE`  
Sets `VALUE` value.

`Shorthand Example:`

```bash
--update-annotations=string=string
```

`JSON Example:`

```bash
--update-annotations='{"string": "string"}'
```

`File Example:`

```bash
--update-annotations=path_to_file.(yaml|json)
```

At most one of these can be specified:

`--clear-annotations`  
Clear annotations value and set to empty map.

`--remove-annotations` = `REMOVE_ANNOTATIONS`  
Remove existing value from map annotations. Sets `remove_annotations` value. `Shorthand Example:`

```bash
--remove-annotations=string,string
```

`JSON Example:`

```bash
--remove-annotations=["string"]
```

`File Example:`

```bash
--remove-annotations=path_to_file.(yaml|json)
```

Principal access boundary policy details

`--clear-details`

Set googleIamV3PrincipalAccessBoundaryPolicy.details back to default value.

`--details-enforcement-version` = `DETAILS_ENFORCEMENT_VERSION`

The version number (for example, `1` or `latest` ) that indicates which permissions are able to be blocked by the policy. If empty, the PAB policy version will be set to the most recent version number at the time of the policy's creation.

Update details_rules.

At most one of these can be specified:

`--details-rules` =\[ `description` = `DESCRIPTION` \],\[ `effect` = `EFFECT` \],\[ `resources` = `RESOURCES` \]

Set details_rules to new value. A list of principal access boundary policy rules. The number of rules in a policy is limited to 500.

`description`  
The description of the principal access boundary policy rule. Must be less than or equal to 256 characters.

`effect`  
The access relationship of principals to the resources in this rule.

`resources`  
A list of Resource Manager resources. If a resource is listed in the rule, then the rule applies for that resource and its descendants. The number of resources in a policy is limited to 500 across all rules in the policy.

The following resource types are supported:

- Organizations, such as `//cloudresourcemanager.googleapis.com/organizations/123` .
- Folders, such as `//cloudresourcemanager.googleapis.com/folders/123` .
- Projects, such as `//cloudresourcemanager.googleapis.com/projects/123` or `//cloudresourcemanager.googleapis.com/projects/my-project-id` .

`Shorthand Example:`

```bash
--details-rules=description=string,effect=string,resources=[string] --details-rules=description=string,effect=string,resources=[string]
```

`JSON Example:`

```bash
--details-rules='[{"description": "string", "effect": "string", "resources": ["string"]}]'
```

`File Example:`

```bash
--details-rules=path_to_file.(yaml|json)
```

Or at least one of these can be specified:

`--add-details-rules` =\[ `description` = `DESCRIPTION` \],\[ `effect` = `EFFECT` \],\[ `resources` = `RESOURCES` \]

Add new value to details_rules list. A list of principal access boundary policy rules. The number of rules in a policy is limited to 500.

`description`  
The description of the principal access boundary policy rule. Must be less than or equal to 256 characters.

`effect`  
The access relationship of principals to the resources in this rule.

`resources`  
A list of Resource Manager resources. If a resource is listed in the rule, then the rule applies for that resource and its descendants. The number of resources in a policy is limited to 500 across all rules in the policy.

The following resource types are supported:

- Organizations, such as `//cloudresourcemanager.googleapis.com/organizations/123` .
- Folders, such as `//cloudresourcemanager.googleapis.com/folders/123` .
- Projects, such as `//cloudresourcemanager.googleapis.com/projects/123` or `//cloudresourcemanager.googleapis.com/projects/my-project-id` .

`Shorthand Example:`

```bash
--add-details-rules=description=string,effect=string,resources=[string] --add-details-rules=description=string,effect=string,resources=[string]
```

`JSON Example:`

```bash
--add-details-rules='[{"description": "string", "effect": "string", "resources": ["string"]}]'
```

`File Example:`

```bash
--add-details-rules=path_to_file.(yaml|json)
```

At most one of these can be specified:

`--clear-details-rules`  
Clear details_rules value and set to empty list.

`--remove-details-rules` =\[ `description` = `DESCRIPTION` \],\[ `effect` = `EFFECT` \],\[ `resources` = `RESOURCES` \]  
Remove existing value from details_rules list. A list of principal access boundary policy rules. The number of rules in a policy is limited to 500.

`description`  
The description of the principal access boundary policy rule. Must be less than or equal to 256 characters.

`effect`  
The access relationship of principals to the resources in this rule.

`resources`  
A list of Resource Manager resources. If a resource is listed in the rule, then the rule applies for that resource and its descendants. The number of resources in a policy is limited to 500 across all rules in the policy.

The following resource types are supported:

- Organizations, such as `//cloudresourcemanager.googleapis.com/organizations/123` .
- Folders, such as `//cloudresourcemanager.googleapis.com/folders/123` .
- Projects, such as `//cloudresourcemanager.googleapis.com/projects/123` or `//cloudresourcemanager.googleapis.com/projects/my-project-id` .

`Shorthand Example:`

```bash
--remove-details-rules=description=string,effect=string,resources=[string] --remove-details-rules=description=string,effect=string,resources=[string]
```

`JSON Example:`

```bash
--remove-details-rules='[{"description": "string", "effect": "string", "resources": ["string"]}]'
```

`File Example:`

```bash
--remove-details-rules=path_to_file.(yaml|json)
```

GCLOUD WIDE FLAGS

These flags are available to all commands: [`--access-token-file`](https://docs.cloud.google.com/sdk/gcloud/reference#--access-token-file) , [`--account`](https://docs.cloud.google.com/sdk/gcloud/reference#--account) , [`--billing-project`](https://docs.cloud.google.com/sdk/gcloud/reference#--billing-project) , [`--configuration`](https://docs.cloud.google.com/sdk/gcloud/reference#--configuration) , [`--flags-file`](https://docs.cloud.google.com/sdk/gcloud/reference#--flags-file) , [`--flatten`](https://docs.cloud.google.com/sdk/gcloud/reference#--flatten) , [`--format`](https://docs.cloud.google.com/sdk/gcloud/reference#--format) , [`--help`](https://docs.cloud.google.com/sdk/gcloud/reference#--help) , [`--impersonate-service-account`](https://docs.cloud.google.com/sdk/gcloud/reference#--impersonate-service-account) , [`--log-http`](https://docs.cloud.google.com/sdk/gcloud/reference#--log-http) , [`--project`](https://docs.cloud.google.com/sdk/gcloud/reference#--project) , [`--quiet`](https://docs.cloud.google.com/sdk/gcloud/reference#--quiet) , [`--trace-token`](https://docs.cloud.google.com/sdk/gcloud/reference#--trace-token) , [`--user-output-enabled`](https://docs.cloud.google.com/sdk/gcloud/reference#--user-output-enabled) , [`--verbosity`](https://docs.cloud.google.com/sdk/gcloud/reference#--verbosity) .

Run `$ `[`gcloud help`](https://docs.cloud.google.com/sdk/gcloud/reference) for details.

API REFERENCE

This command uses the `iam/v3` API. The full documentation for this API can be found at: <https://cloud.google.com/iam/>

NOTES

This variant is also available:

```bash
gcloud beta iam principal-access-boundary-policies update
```
