---
name: documents/docs.cloud.google.com/sdk/gcloud/reference/iam/list-grantable-roles
uri: https://docs.cloud.google.com/sdk/gcloud/reference/iam/list-grantable-roles
title: gcloud iam list-grantable-roles
description: Offers tools and libraries that allow you to create and manage resources across Google Cloud.
data_source: docs.cloud.google.com
---

NAME

gcloud iam list-grantable-roles - list IAM grantable roles for a resource

SYNOPSIS

`gcloud iam list-grantable-roles` [`RESOURCE`](https://docs.cloud.google.com/sdk/gcloud/reference/iam/list-grantable-roles#RESOURCE) \[ [`--filter`](https://docs.cloud.google.com/sdk/gcloud/reference/iam/list-grantable-roles#--filter) = `EXPRESSION` \] \[ [`--page-size`](https://docs.cloud.google.com/sdk/gcloud/reference/iam/list-grantable-roles#--page-size) = `PAGE_SIZE` ; default=300\] \[ [`GCLOUD_WIDE_FLAG`](https://docs.cloud.google.com/sdk/gcloud/reference/iam/list-grantable-roles#GCLOUD-WIDE-FLAGS)` …` \]

DESCRIPTION

This command displays the list of grantable roles for a resource. The resource can be referenced either via the full resource name or via a URI. User can then add IAM policy bindings to grant the roles.

EXAMPLES

List grantable roles for a project:

```bash
gcloud iam list-grantable-roles //cloudresourcemanager.googleapis.com/projects/PROJECT_ID
```

List grantable roles for a resource identified via full resource name:

```bash
gcloud iam list-grantable-roles //compute.googleapis.com/projects/example-project/zones/us-central1-f/instances/example-instance
```

List grantable roles for a resource identified via URI:

```bash
gcloud iam list-grantable-roles https://www.googleapis.com/compute/v1/projects/example-project/\
zones/us-central1-f/instances/example-instance
```

POSITIONAL ARGUMENTS

`RESOURCE`  
The full resource name or URI to get the list of roles for.

See ["Resource Names"](https://cloud.google.com/apis/design/resource_names) for details. To get a URI from most `list` commands in [`gcloud`](https://docs.cloud.google.com/sdk/gcloud/reference) , pass the `--uri` flag. For example:

```bash
gcloud compute instances list --project prj --uri https://compute.googleapis.com/compute/v1/projects/prj/zones/us-east1-c/instances/i1 https://compute.googleapis.com/compute/v1/projects/prj/zones/us-east1-d/instances/i2
```

LIST COMMAND FLAGS

`--filter` = `EXPRESSION`  
Apply a Boolean filter `EXPRESSION` to each resource item to be listed. If the expression evaluates `True` , then that item is listed. For more details and examples of filter expressions, run \$ [gcloud topic filters](https://docs.cloud.google.com/sdk/gcloud/reference/topic/filters) . This flag interacts with other flags that are applied in this order: `--flatten` , `--sort-by` , `--filter` , `--limit` .

`--page-size` = `PAGE_SIZE` ; default=300  
Some services group resource list output into pages. This flag specifies the maximum number of resources per page. The default is `300` . Paging may be applied before or after `--filter` and `--limit` depending on the service.

GCLOUD WIDE FLAGS

These flags are available to all commands: [`--access-token-file`](https://docs.cloud.google.com/sdk/gcloud/reference#--access-token-file) , [`--account`](https://docs.cloud.google.com/sdk/gcloud/reference#--account) , [`--billing-project`](https://docs.cloud.google.com/sdk/gcloud/reference#--billing-project) , [`--configuration`](https://docs.cloud.google.com/sdk/gcloud/reference#--configuration) , [`--flags-file`](https://docs.cloud.google.com/sdk/gcloud/reference#--flags-file) , [`--flatten`](https://docs.cloud.google.com/sdk/gcloud/reference#--flatten) , [`--format`](https://docs.cloud.google.com/sdk/gcloud/reference#--format) , [`--help`](https://docs.cloud.google.com/sdk/gcloud/reference#--help) , [`--impersonate-service-account`](https://docs.cloud.google.com/sdk/gcloud/reference#--impersonate-service-account) , [`--log-http`](https://docs.cloud.google.com/sdk/gcloud/reference#--log-http) , [`--project`](https://docs.cloud.google.com/sdk/gcloud/reference#--project) , [`--quiet`](https://docs.cloud.google.com/sdk/gcloud/reference#--quiet) , [`--trace-token`](https://docs.cloud.google.com/sdk/gcloud/reference#--trace-token) , [`--user-output-enabled`](https://docs.cloud.google.com/sdk/gcloud/reference#--user-output-enabled) , [`--verbosity`](https://docs.cloud.google.com/sdk/gcloud/reference#--verbosity) .

Run `$ `[`gcloud help`](https://docs.cloud.google.com/sdk/gcloud/reference) for details.

NOTES

These variants are also available:

```bash
gcloud alpha iam list-grantable-roles
```

```bash
gcloud beta iam list-grantable-roles
```
