---
name: documents/docs.cloud.google.com/sdk/gcloud/reference/iam/list-testable-permissions
uri: https://docs.cloud.google.com/sdk/gcloud/reference/iam/list-testable-permissions
title: gcloud iam list-testable-permissions
description: Offers tools and libraries that allow you to create and manage resources across Google Cloud.
data_source: docs.cloud.google.com
---

NAME

gcloud iam list-testable-permissions - list IAM testable permissions for a resource

SYNOPSIS

`gcloud iam list-testable-permissions` [`RESOURCE`](https://docs.cloud.google.com/sdk/gcloud/reference/iam/list-testable-permissions#RESOURCE) \[ [`--filter`](https://docs.cloud.google.com/sdk/gcloud/reference/iam/list-testable-permissions#--filter) = `EXPRESSION` \] \[ [`GCLOUD_WIDE_FLAG`](https://docs.cloud.google.com/sdk/gcloud/reference/iam/list-testable-permissions#GCLOUD-WIDE-FLAGS)` …` \]

DESCRIPTION

Testable permissions mean the permissions that user can add or remove in a role at a given resource. The resource can be referenced either via the full resource name or via a URI.

EXAMPLES

List testable permissions for a resource identified via full resource name:

```bash
gcloud iam list-testable-permissions //cloudresourcemanager.googleapis.com/organizations/1234567
```

List testable permissions for a resource identified via URI:

```bash
gcloud iam list-testable-permissions https://www.googleapis.com/compute/v1/projects/example-project
```

POSITIONAL ARGUMENTS

`RESOURCE`  
The full resource name or URI to get the testable permissions for.

See ["Resource Names"](https://cloud.google.com/apis/design/resource_names) for details. To get a URI from most `list` commands in [`gcloud`](https://docs.cloud.google.com/sdk/gcloud/reference) , pass the `--uri` flag. For example:

```bash
gcloud compute instances list --project prj --uri https://compute.googleapis.com/compute/v1/projects/prj/zones/us-east1-c/instances/i1 https://compute.googleapis.com/compute/v1/projects/prj/zones/us-east1-d/instances/i2
```

LIST COMMAND FLAGS

`--filter` = `EXPRESSION`  
Apply a Boolean filter `EXPRESSION` to each resource item to be listed. If the expression evaluates `True` , then that item is listed. For more details and examples of filter expressions, run \$ [gcloud topic filters](https://docs.cloud.google.com/sdk/gcloud/reference/topic/filters) . This flag interacts with other flags that are applied in this order: `--flatten` , `--sort-by` , `--filter` , `--limit` .

GCLOUD WIDE FLAGS

These flags are available to all commands: [`--access-token-file`](https://docs.cloud.google.com/sdk/gcloud/reference#--access-token-file) , [`--account`](https://docs.cloud.google.com/sdk/gcloud/reference#--account) , [`--billing-project`](https://docs.cloud.google.com/sdk/gcloud/reference#--billing-project) , [`--configuration`](https://docs.cloud.google.com/sdk/gcloud/reference#--configuration) , [`--flags-file`](https://docs.cloud.google.com/sdk/gcloud/reference#--flags-file) , [`--flatten`](https://docs.cloud.google.com/sdk/gcloud/reference#--flatten) , [`--format`](https://docs.cloud.google.com/sdk/gcloud/reference#--format) , [`--help`](https://docs.cloud.google.com/sdk/gcloud/reference#--help) , [`--impersonate-service-account`](https://docs.cloud.google.com/sdk/gcloud/reference#--impersonate-service-account) , [`--log-http`](https://docs.cloud.google.com/sdk/gcloud/reference#--log-http) , [`--project`](https://docs.cloud.google.com/sdk/gcloud/reference#--project) , [`--quiet`](https://docs.cloud.google.com/sdk/gcloud/reference#--quiet) , [`--trace-token`](https://docs.cloud.google.com/sdk/gcloud/reference#--trace-token) , [`--user-output-enabled`](https://docs.cloud.google.com/sdk/gcloud/reference#--user-output-enabled) , [`--verbosity`](https://docs.cloud.google.com/sdk/gcloud/reference#--verbosity) .

Run `$ `[`gcloud help`](https://docs.cloud.google.com/sdk/gcloud/reference) for details.

NOTES

These variants are also available:

```bash
gcloud alpha iam list-testable-permissions
```

```bash
gcloud beta iam list-testable-permissions
```
