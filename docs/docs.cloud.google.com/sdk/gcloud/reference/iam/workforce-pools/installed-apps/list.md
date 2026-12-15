---
name: documents/docs.cloud.google.com/sdk/gcloud/reference/iam/workforce-pools/installed-apps/list
uri: https://docs.cloud.google.com/sdk/gcloud/reference/iam/workforce-pools/installed-apps/list
title: gcloud iam workforce-pools installed-apps list
description: Offers tools and libraries that allow you to create and manage resources across Google Cloud.
data_source: docs.cloud.google.com
---

NAME

gcloud iam workforce-pools installed-apps list - list workforce pool installed apps

SYNOPSIS

`gcloud iam workforce-pools installed-apps list` ( [`--workforce-pool`](https://docs.cloud.google.com/sdk/gcloud/reference/iam/workforce-pools/installed-apps/list#--workforce-pool) = `WORKFORCE_POOL` : [`--location`](https://docs.cloud.google.com/sdk/gcloud/reference/iam/workforce-pools/installed-apps/list#--location) = `LOCATION` ) \[ [`--show-deleted`](https://docs.cloud.google.com/sdk/gcloud/reference/iam/workforce-pools/installed-apps/list#--show-deleted) \] \[ [`--filter`](https://docs.cloud.google.com/sdk/gcloud/reference/iam/workforce-pools/installed-apps/list#--filter) = `EXPRESSION` \] \[ [`--limit`](https://docs.cloud.google.com/sdk/gcloud/reference/iam/workforce-pools/installed-apps/list#--limit) = `LIMIT` \] \[ [`--page-size`](https://docs.cloud.google.com/sdk/gcloud/reference/iam/workforce-pools/installed-apps/list#--page-size) = `PAGE_SIZE` \] \[ [`--sort-by`](https://docs.cloud.google.com/sdk/gcloud/reference/iam/workforce-pools/installed-apps/list#--sort-by) =\[ `FIELD` , …\]\] \[ [`GCLOUD_WIDE_FLAG`](https://docs.cloud.google.com/sdk/gcloud/reference/iam/workforce-pools/installed-apps/list#GCLOUD-WIDE-FLAGS)` …` \]

DESCRIPTION

List workforce pool installed apps.

EXAMPLES

The following command lists the apps that are installed in the workforce pool with ID `my-workforce-pool` , including soft-deleted pools:

```bash
gcloud iam workforce-pools installed-apps list --workforce-pool="my-workforce-pool" --location="global" --show-deleted
```

REQUIRED FLAGS

Workforce pool resource - The parent workforce pool of the workforce pool installed apps to list. The arguments in this group can be used to specify the attributes of this resource.

This must be specified.

`--workforce-pool` = `WORKFORCE_POOL`  
ID of the workforce pool or fully qualified identifier for the workforce pool.

To set the `workforce-pool` attribute:

- provide the argument `--workforce-pool` on the command line.

This flag argument must be specified if any of the other arguments in this group are specified.

`--location` = `LOCATION`  
The location for the workforce pool.

To set the `location` attribute:

- provide the argument `--workforce-pool` on the command line with a fully specified name;
- provide the argument `--location` on the command line.

FLAGS

`--show-deleted`  
Show soft-deleted workforce pool installed apps by specifying this flag.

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

This command uses the `iam/v1` API. The full documentation for this API can be found at: <https://cloud.google.com/iam/>

NOTES

This variant is also available:

```bash
gcloud alpha iam workforce-pools installed-apps list
```
