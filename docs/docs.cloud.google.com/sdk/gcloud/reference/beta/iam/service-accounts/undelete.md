---
name: documents/docs.cloud.google.com/sdk/gcloud/reference/beta/iam/service-accounts/undelete
uri: https://docs.cloud.google.com/sdk/gcloud/reference/beta/iam/service-accounts/undelete
title: gcloud beta iam service-accounts undelete
description: Offers tools and libraries that allow you to create and manage resources across Google Cloud.
data_source: docs.cloud.google.com
---

NAME

gcloud beta iam service-accounts undelete - undelete a service account for a project

SYNOPSIS

`gcloud beta iam service-accounts undelete` [`ACCOUNT_ID`](https://docs.cloud.google.com/sdk/gcloud/reference/beta/iam/service-accounts/undelete#ACCOUNT_ID) \[ [`GCLOUD_WIDE_FLAG`](https://docs.cloud.google.com/sdk/gcloud/reference/beta/iam/service-accounts/undelete#GCLOUD-WIDE-FLAGS)` …` \]

DESCRIPTION

`(BETA)` Undelete a service account for a project.

If the service account does not exist, this command returns a `PERMISSION_DENIED` error.

EXAMPLES

The following command undeletes a service account with unique id `103271949540120710052` :

```bash
gcloud beta iam service-accounts undelete 103271949540120710052
```

POSITIONAL ARGUMENTS

`ACCOUNT_ID`  
The deleted service account's unique ID must be provided when using the undelete command. Unique IDs are a 21 digit number, such as 103271949540120710052.

GCLOUD WIDE FLAGS

These flags are available to all commands: [`--access-token-file`](https://docs.cloud.google.com/sdk/gcloud/reference#--access-token-file) , [`--account`](https://docs.cloud.google.com/sdk/gcloud/reference#--account) , [`--billing-project`](https://docs.cloud.google.com/sdk/gcloud/reference#--billing-project) , [`--configuration`](https://docs.cloud.google.com/sdk/gcloud/reference#--configuration) , [`--flags-file`](https://docs.cloud.google.com/sdk/gcloud/reference#--flags-file) , [`--flatten`](https://docs.cloud.google.com/sdk/gcloud/reference#--flatten) , [`--format`](https://docs.cloud.google.com/sdk/gcloud/reference#--format) , [`--help`](https://docs.cloud.google.com/sdk/gcloud/reference#--help) , [`--impersonate-service-account`](https://docs.cloud.google.com/sdk/gcloud/reference#--impersonate-service-account) , [`--log-http`](https://docs.cloud.google.com/sdk/gcloud/reference#--log-http) , [`--project`](https://docs.cloud.google.com/sdk/gcloud/reference#--project) , [`--quiet`](https://docs.cloud.google.com/sdk/gcloud/reference#--quiet) , [`--trace-token`](https://docs.cloud.google.com/sdk/gcloud/reference#--trace-token) , [`--user-output-enabled`](https://docs.cloud.google.com/sdk/gcloud/reference#--user-output-enabled) , [`--verbosity`](https://docs.cloud.google.com/sdk/gcloud/reference#--verbosity) .

Run `$ `[`gcloud help`](https://docs.cloud.google.com/sdk/gcloud/reference) for details.

API REFERENCE

This command uses the `iam/v1` API. The full documentation for this API can be found at: <https://cloud.google.com/iam/>

NOTES

This command is currently in beta and might change without notice. These variants are also available:

```bash
gcloud iam service-accounts undelete
```

```bash
gcloud alpha iam service-accounts undelete
```
