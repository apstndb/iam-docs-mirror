---
name: documents/docs.cloud.google.com/sdk/gcloud/reference/iam/workforce-pools/subjects/revoke-sessions
uri: https://docs.cloud.google.com/sdk/gcloud/reference/iam/workforce-pools/subjects/revoke-sessions
title: gcloud iam workforce-pools subjects revoke-sessions
description: Offers tools and libraries that allow you to create and manage resources across Google Cloud.
data_source: docs.cloud.google.com
---

NAME

gcloud iam workforce-pools subjects revoke-sessions - revoke all sessions for a workforce pool subject

SYNOPSIS

`gcloud iam workforce-pools subjects revoke-sessions` ( [`SUBJECT`](https://docs.cloud.google.com/sdk/gcloud/reference/iam/workforce-pools/subjects/revoke-sessions#SUBJECT) : [`--location`](https://docs.cloud.google.com/sdk/gcloud/reference/iam/workforce-pools/subjects/revoke-sessions#--location) = `LOCATION` [`--workforce-pool`](https://docs.cloud.google.com/sdk/gcloud/reference/iam/workforce-pools/subjects/revoke-sessions#--workforce-pool) = `WORKFORCE_POOL` ) \[ [`--async`](https://docs.cloud.google.com/sdk/gcloud/reference/iam/workforce-pools/subjects/revoke-sessions#--async) \] \[ [`GCLOUD_WIDE_FLAG`](https://docs.cloud.google.com/sdk/gcloud/reference/iam/workforce-pools/subjects/revoke-sessions#GCLOUD-WIDE-FLAGS)` …` \]

DESCRIPTION

Revoke all sessions for a workforce pool subject.

EXAMPLES

The following command revokes all sessions for a workforce pool subject with the ID `my-workforce-pool-subject` :

```bash
gcloud iam workforce-pools subjects revoke-sessions my-workforce-pool-subject --workforce-pool="my-workforce-pool" --location="global"
```

POSITIONAL ARGUMENTS

Workforce pool subject resource - The workforce pool subject to revoke all sessions for. The arguments in this group can be used to specify the attributes of this resource.

This must be specified.

`SUBJECT`  
ID of the workforce pool subject or fully qualified identifier for the workforce pool subject.

To set the `subject` attribute:

- provide the argument `subject` on the command line.

This positional argument must be specified if any of the other arguments in this group are specified.

`--location` = `LOCATION`  
The location for the workforce pool.

To set the `location` attribute:

- provide the argument `subject` on the command line with a fully specified name;
- provide the argument `--location` on the command line.

`--workforce-pool` = `WORKFORCE_POOL`  
The ID to use for the workforce pool, which becomes the final component of the resource name. This value must be a globally unique string of 6 to 63 lowercase letters, digits, or hyphens. It must start with a letter, and cannot have a trailing hyphen. The prefix `gcp-` is reserved for use by Google, and may not be specified. To set the `workforce-pool` attribute:

- provide the argument `subject` on the command line with a fully specified name;
- provide the argument `--workforce-pool` on the command line.

FLAGS

`--async`  
Return immediately, without waiting for the operation in progress to complete.

GCLOUD WIDE FLAGS

These flags are available to all commands: [`--access-token-file`](https://docs.cloud.google.com/sdk/gcloud/reference#--access-token-file) , [`--account`](https://docs.cloud.google.com/sdk/gcloud/reference#--account) , [`--billing-project`](https://docs.cloud.google.com/sdk/gcloud/reference#--billing-project) , [`--configuration`](https://docs.cloud.google.com/sdk/gcloud/reference#--configuration) , [`--flags-file`](https://docs.cloud.google.com/sdk/gcloud/reference#--flags-file) , [`--flatten`](https://docs.cloud.google.com/sdk/gcloud/reference#--flatten) , [`--format`](https://docs.cloud.google.com/sdk/gcloud/reference#--format) , [`--help`](https://docs.cloud.google.com/sdk/gcloud/reference#--help) , [`--impersonate-service-account`](https://docs.cloud.google.com/sdk/gcloud/reference#--impersonate-service-account) , [`--log-http`](https://docs.cloud.google.com/sdk/gcloud/reference#--log-http) , [`--project`](https://docs.cloud.google.com/sdk/gcloud/reference#--project) , [`--quiet`](https://docs.cloud.google.com/sdk/gcloud/reference#--quiet) , [`--trace-token`](https://docs.cloud.google.com/sdk/gcloud/reference#--trace-token) , [`--user-output-enabled`](https://docs.cloud.google.com/sdk/gcloud/reference#--user-output-enabled) , [`--verbosity`](https://docs.cloud.google.com/sdk/gcloud/reference#--verbosity) .

Run `$ `[`gcloud help`](https://docs.cloud.google.com/sdk/gcloud/reference) for details.

API REFERENCE

This command uses the `iam/v1` API. The full documentation for this API can be found at: <https://cloud.google.com/iam/>
