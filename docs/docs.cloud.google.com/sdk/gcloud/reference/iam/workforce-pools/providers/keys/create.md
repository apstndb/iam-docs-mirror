---
name: documents/docs.cloud.google.com/sdk/gcloud/reference/iam/workforce-pools/providers/keys/create
uri: https://docs.cloud.google.com/sdk/gcloud/reference/iam/workforce-pools/providers/keys/create
title: gcloud iam workforce-pools providers keys create
description: Offers tools and libraries that allow you to create and manage resources across Google Cloud.
data_source: docs.cloud.google.com
---

NAME

gcloud iam workforce-pools providers keys create - create a new workforce pool provider key

SYNOPSIS

`gcloud iam workforce-pools providers keys create` ( [`KEY`](https://docs.cloud.google.com/sdk/gcloud/reference/iam/workforce-pools/providers/keys/create#KEY) : [`--location`](https://docs.cloud.google.com/sdk/gcloud/reference/iam/workforce-pools/providers/keys/create#--location) = `LOCATION` [`--provider`](https://docs.cloud.google.com/sdk/gcloud/reference/iam/workforce-pools/providers/keys/create#--provider) = `PROVIDER` [`--workforce-pool`](https://docs.cloud.google.com/sdk/gcloud/reference/iam/workforce-pools/providers/keys/create#--workforce-pool) = `WORKFORCE_POOL` ) [`--spec`](https://docs.cloud.google.com/sdk/gcloud/reference/iam/workforce-pools/providers/keys/create#--spec) = `SPEC` [`--use`](https://docs.cloud.google.com/sdk/gcloud/reference/iam/workforce-pools/providers/keys/create#--use) = `USE` \[ [`--async`](https://docs.cloud.google.com/sdk/gcloud/reference/iam/workforce-pools/providers/keys/create#--async) \] \[ [`GCLOUD_WIDE_FLAG`](https://docs.cloud.google.com/sdk/gcloud/reference/iam/workforce-pools/providers/keys/create#GCLOUD-WIDE-FLAGS)` …` \]

DESCRIPTION

Create a new workforce pool provider key.

EXAMPLES

The following command creates a workforce pool provider key with the ID `my-key` . Explicit values for all required and optional parameters are provided.

```bash
gcloud iam workforce-pools providers keys create my-key --location="global" --workforce-pool="my-workforce-pool" --provider="my-provider" --use="ENCRYPTION" --spec="RSA_4096"
```

POSITIONAL ARGUMENTS

Workforce pool provider key resource - The workforce pool provider key to create. The arguments in this group can be used to specify the attributes of this resource.

This must be specified.

`KEY`  
ID of the workforce pool provider key or fully qualified identifier for the workforce pool provider key.

To set the `key` attribute:

- provide the argument `key` on the command line.

This positional argument must be specified if any of the other arguments in this group are specified.

`--location` = `LOCATION`  
The location for the workforce pool.

To set the `location` attribute:

- provide the argument `key` on the command line with a fully specified name;
- provide the argument `--location` on the command line.

`--provider` = `PROVIDER`  
The ID to use for the workforce pool provider, which becomes the final component of the resource name. This value must be unique within the workforce pool, 4-32 characters in length, and may contain the characters \[a-z0-9-\]. The prefix `gcp-` is reserved for use by Google, and may not be specified. To set the `provider` attribute:

- provide the argument `key` on the command line with a fully specified name;
- provide the argument `--provider` on the command line.

`--workforce-pool` = `WORKFORCE_POOL`  
The ID to use for the workforce pool, which becomes the final component of the resource name. This value must be a globally unique string of 6 to 63 lowercase letters, digits, or hyphens. It must start with a letter, and cannot have a trailing hyphen. The prefix `gcp-` is reserved for use by Google, and may not be specified. To set the `workforce-pool` attribute:

- provide the argument `key` on the command line with a fully specified name;
- provide the argument `--workforce-pool` on the command line.

REQUIRED FLAGS

`--spec` = `SPEC`  
The specifications for the key. `SPEC` must be one of: `key-spec-unspecified` , `rsa-2048` , `rsa-3072` , `rsa-4096` .

`--use` = `USE`  
The purpose of the key. `USE` must be one of: `encryption` , `key-use-unspecified` , `signing` .

OPTIONAL FLAGS

`--async`  
Return immediately, without waiting for the operation in progress to complete.

GCLOUD WIDE FLAGS

These flags are available to all commands: [`--access-token-file`](https://docs.cloud.google.com/sdk/gcloud/reference#--access-token-file) , [`--account`](https://docs.cloud.google.com/sdk/gcloud/reference#--account) , [`--billing-project`](https://docs.cloud.google.com/sdk/gcloud/reference#--billing-project) , [`--configuration`](https://docs.cloud.google.com/sdk/gcloud/reference#--configuration) , [`--flags-file`](https://docs.cloud.google.com/sdk/gcloud/reference#--flags-file) , [`--flatten`](https://docs.cloud.google.com/sdk/gcloud/reference#--flatten) , [`--format`](https://docs.cloud.google.com/sdk/gcloud/reference#--format) , [`--help`](https://docs.cloud.google.com/sdk/gcloud/reference#--help) , [`--impersonate-service-account`](https://docs.cloud.google.com/sdk/gcloud/reference#--impersonate-service-account) , [`--log-http`](https://docs.cloud.google.com/sdk/gcloud/reference#--log-http) , [`--project`](https://docs.cloud.google.com/sdk/gcloud/reference#--project) , [`--quiet`](https://docs.cloud.google.com/sdk/gcloud/reference#--quiet) , [`--trace-token`](https://docs.cloud.google.com/sdk/gcloud/reference#--trace-token) , [`--user-output-enabled`](https://docs.cloud.google.com/sdk/gcloud/reference#--user-output-enabled) , [`--verbosity`](https://docs.cloud.google.com/sdk/gcloud/reference#--verbosity) .

Run `$ `[`gcloud help`](https://docs.cloud.google.com/sdk/gcloud/reference) for details.

API REFERENCE

This command uses the `iam/v1` API. The full documentation for this API can be found at: <https://cloud.google.com/iam/>

NOTES

These variants are also available:

```bash
gcloud alpha iam workforce-pools providers keys create
```

```bash
gcloud beta iam workforce-pools providers keys create
```
