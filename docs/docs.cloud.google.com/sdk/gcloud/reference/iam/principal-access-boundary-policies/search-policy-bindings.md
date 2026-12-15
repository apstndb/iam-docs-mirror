---
name: documents/docs.cloud.google.com/sdk/gcloud/reference/iam/principal-access-boundary-policies/search-policy-bindings
uri: https://docs.cloud.google.com/sdk/gcloud/reference/iam/principal-access-boundary-policies/search-policy-bindings
title: gcloud iam principal-access-boundary-policies search-policy-bindings
description: Offers tools and libraries that allow you to create and manage resources across Google Cloud.
data_source: docs.cloud.google.com
---

NAME

gcloud iam principal-access-boundary-policies search-policy-bindings - search Principal Access Boundary Policy Bindings

SYNOPSIS

`gcloud iam principal-access-boundary-policies search-policy-bindings` ( [`PRINCIPAL_ACCESS_BOUNDARY_POLICY`](https://docs.cloud.google.com/sdk/gcloud/reference/iam/principal-access-boundary-policies/search-policy-bindings#PRINCIPAL_ACCESS_BOUNDARY_POLICY) : [`--location`](https://docs.cloud.google.com/sdk/gcloud/reference/iam/principal-access-boundary-policies/search-policy-bindings#--location) = `LOCATION` [`--organization`](https://docs.cloud.google.com/sdk/gcloud/reference/iam/principal-access-boundary-policies/search-policy-bindings#--organization) = `ORGANIZATION` ) \[ [`--filter`](https://docs.cloud.google.com/sdk/gcloud/reference/iam/principal-access-boundary-policies/search-policy-bindings#--filter) = `EXPRESSION` \] \[ [`--limit`](https://docs.cloud.google.com/sdk/gcloud/reference/iam/principal-access-boundary-policies/search-policy-bindings#--limit) = `LIMIT` \] \[ [`--page-size`](https://docs.cloud.google.com/sdk/gcloud/reference/iam/principal-access-boundary-policies/search-policy-bindings#--page-size) = `PAGE_SIZE` \] \[ [`--sort-by`](https://docs.cloud.google.com/sdk/gcloud/reference/iam/principal-access-boundary-policies/search-policy-bindings#--sort-by) =\[ `FIELD` , …\]\] \[ [`GCLOUD_WIDE_FLAG`](https://docs.cloud.google.com/sdk/gcloud/reference/iam/principal-access-boundary-policies/search-policy-bindings#GCLOUD-WIDE-FLAGS)` …` \]

DESCRIPTION

Search all policy bindings that bind a specific policy if a user has searchPolicyBindings permission on that policy.

EXAMPLES

To search policy bindings associated with Principal Access Boundary Policy, run:

\$ [gcloud iam principal-access-boundary-policies](https://docs.cloud.google.com/sdk/gcloud/reference/iam/principal-access-boundary-policies) \\

```bash
search-policy-bindings my-policy --organization=123 \
--location=global
```

POSITIONAL ARGUMENTS

PrincipalAccessBoundaryPolicy resource - The name of the principal access boundary policy. Format: `organizations/{organization_id}/locations/{location}/principalAccessBoundaryPolicies/{principal_access_boundary_policy_id}` The arguments in this group can be used to specify the attributes of this resource.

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

LIST COMMAND FLAGS

`--filter` = `EXPRESSION`  
Apply a Boolean filter `EXPRESSION` to each resource item to be listed. If the expression evaluates `True` , then that item is listed. For more details and examples of filter expressions, run \$ [gcloud topic filters](https://docs.cloud.google.com/sdk/gcloud/reference/topic/filters) . This flag interacts with other flags that are applied in this order: `--flatten` , `--sort-by` , `--filter` , `--limit` .

`--limit` = `LIMIT`  
Maximum number of resources to list. The default is `unlimited` . This flag interacts with other flags that are applied in this order: `--flatten` , `--sort-by` , `--filter` , `--limit` .

`--page-size` = `PAGE_SIZE`  
Some services group resource list output into pages. This flag specifies the maximum number of resources per page. The default is determined by the service if it supports paging, otherwise it is `unlimited` (no paging). Paging may be applied before or after `--filter` and `--limit` depending on the service.

`--sort-by` =\[ `FIELD` ,…\]  
Comma-separated list of resource field key names to sort by. The default order is ascending. Prefix a field with \`\`\~´´ for descending order on that field. This flag interacts with other flags that are applied in this order: `--flatten` , `--sort-by` , `--filter` , `--limit` .

GCLOUD WIDE FLAGS

These flags are available to all commands: [`--access-token-file`](https://docs.cloud.google.com/sdk/gcloud/reference#--access-token-file) , [`--account`](https://docs.cloud.google.com/sdk/gcloud/reference#--account) , [`--billing-project`](https://docs.cloud.google.com/sdk/gcloud/reference#--billing-project) , [`--configuration`](https://docs.cloud.google.com/sdk/gcloud/reference#--configuration) , [`--flags-file`](https://docs.cloud.google.com/sdk/gcloud/reference#--flags-file) , [`--flatten`](https://docs.cloud.google.com/sdk/gcloud/reference#--flatten) , [`--format`](https://docs.cloud.google.com/sdk/gcloud/reference#--format) , [`--help`](https://docs.cloud.google.com/sdk/gcloud/reference#--help) , [`--impersonate-service-account`](https://docs.cloud.google.com/sdk/gcloud/reference#--impersonate-service-account) , [`--log-http`](https://docs.cloud.google.com/sdk/gcloud/reference#--log-http) , [`--project`](https://docs.cloud.google.com/sdk/gcloud/reference#--project) , [`--quiet`](https://docs.cloud.google.com/sdk/gcloud/reference#--quiet) , [`--trace-token`](https://docs.cloud.google.com/sdk/gcloud/reference#--trace-token) , [`--user-output-enabled`](https://docs.cloud.google.com/sdk/gcloud/reference#--user-output-enabled) , [`--verbosity`](https://docs.cloud.google.com/sdk/gcloud/reference#--verbosity) .

Run `$ `[`gcloud help`](https://docs.cloud.google.com/sdk/gcloud/reference) for details.

API REFERENCE

This command uses the `iam/v3` API. The full documentation for this API can be found at: <https://cloud.google.com/iam/>

NOTES

This variant is also available:

```bash
gcloud beta iam principal-access-boundary-policies search-policy-bindings
```
