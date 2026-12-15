---
name: documents/docs.cloud.google.com/sdk/gcloud/reference/iam/service-accounts/keys/list
uri: https://docs.cloud.google.com/sdk/gcloud/reference/iam/service-accounts/keys/list
title: gcloud iam service-accounts keys list
description: Offers tools and libraries that allow you to create and manage resources across Google Cloud.
data_source: docs.cloud.google.com
---

NAME

gcloud iam service-accounts keys list - list the keys for a service account

SYNOPSIS

`gcloud iam service-accounts keys list` [`--iam-account`](https://docs.cloud.google.com/sdk/gcloud/reference/iam/service-accounts/keys/list#--iam-account) = `IAM_ACCOUNT` \[ [`--created-before`](https://docs.cloud.google.com/sdk/gcloud/reference/iam/service-accounts/keys/list#--created-before) = `CREATED_BEFORE` \] \[ [`--managed-by`](https://docs.cloud.google.com/sdk/gcloud/reference/iam/service-accounts/keys/list#--managed-by) = `MANAGED_BY` ; default="any"\] \[ [`--filter`](https://docs.cloud.google.com/sdk/gcloud/reference/iam/service-accounts/keys/list#--filter) = `EXPRESSION` \] \[ [`--limit`](https://docs.cloud.google.com/sdk/gcloud/reference/iam/service-accounts/keys/list#--limit) = `LIMIT` \] \[ [`--page-size`](https://docs.cloud.google.com/sdk/gcloud/reference/iam/service-accounts/keys/list#--page-size) = `PAGE_SIZE` \] \[ [`--sort-by`](https://docs.cloud.google.com/sdk/gcloud/reference/iam/service-accounts/keys/list#--sort-by) =\[ `FIELD` , …\]\] \[ [`GCLOUD_WIDE_FLAG`](https://docs.cloud.google.com/sdk/gcloud/reference/iam/service-accounts/keys/list#GCLOUD-WIDE-FLAGS)` …` \]

DESCRIPTION

If the service account does not exist, this command returns a `PERMISSION_DENIED` error.

EXAMPLES

To list all user-managed keys created before noon on July 19th, 2015 (to perform key rotation, for example), run:

```bash
gcloud iam service-accounts keys list --iam-account=my-iam-account@my-project.iam.gserviceaccount.com --managed-by=user --created-before=2015-07-19T12:00:00Z
```

REQUIRED FLAGS

`--iam-account` = `IAM_ACCOUNT`  
A textual name to display for the account.

FLAGS

`--created-before` = `CREATED_BEFORE`  
Return only keys created before the specified time. Common time formats are accepted. This is equivalent to --filter="validAfterTime\<DATE_TIME". See \$ [gcloud topic datetimes](https://docs.cloud.google.com/sdk/gcloud/reference/topic/datetimes) for information on time formats.

`--managed-by` = `MANAGED_BY` ; default="any"  
The types of keys to list. `MANAGED_BY` must be one of: `user` , `system` , `any` .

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

NOTES

These variants are also available:

```bash
gcloud alpha iam service-accounts keys list
```

```bash
gcloud beta iam service-accounts keys list
```
