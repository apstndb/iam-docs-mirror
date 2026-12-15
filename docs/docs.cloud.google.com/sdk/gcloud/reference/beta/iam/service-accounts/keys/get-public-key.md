---
name: documents/docs.cloud.google.com/sdk/gcloud/reference/beta/iam/service-accounts/keys/get-public-key
uri: https://docs.cloud.google.com/sdk/gcloud/reference/beta/iam/service-accounts/keys/get-public-key
title: gcloud beta iam service-accounts keys get-public-key
description: Offers tools and libraries that allow you to create and manage resources across Google Cloud.
data_source: docs.cloud.google.com
---

NAME

gcloud beta iam service-accounts keys get-public-key - get the public key for a service account key pair

SYNOPSIS

`gcloud beta iam service-accounts keys get-public-key` `KEY-ID` [`--iam-account`](https://docs.cloud.google.com/sdk/gcloud/reference/beta/iam/service-accounts/keys/get-public-key#--iam-account) = `IAM_ACCOUNT` [`--output-file`](https://docs.cloud.google.com/sdk/gcloud/reference/beta/iam/service-accounts/keys/get-public-key#--output-file) = `OUTPUT_FILE` \[ [`--type`](https://docs.cloud.google.com/sdk/gcloud/reference/beta/iam/service-accounts/keys/get-public-key#--type) = `TYPE` ; default="pem"\] \[ [`GCLOUD_WIDE_FLAG`](https://docs.cloud.google.com/sdk/gcloud/reference/beta/iam/service-accounts/keys/get-public-key#GCLOUD-WIDE-FLAGS)` …` \]

DESCRIPTION

`(BETA)` Get the public key for a service account key pair in pem or raw format.

EXAMPLES

To get the public key for some key ID for some service account (to validate a blob or JWT signature, for example), run:

```bash
gcloud beta iam service-accounts keys get-public-key keyid --output-file=key-file --iam-account=my-iam-account@my-project.iam.gserviceaccount.com
```

POSITIONAL ARGUMENTS

`KEY-ID`  
The key to get.

REQUIRED FLAGS

`--iam-account` = `IAM_ACCOUNT`  
A textual name to display for the account.

`--output-file` = `OUTPUT_FILE`  
The output file to write the public key.

OPTIONAL FLAGS

`--type` = `TYPE` ; default="pem"  
The type of the public key to get. `TYPE` must be one of: `pem` , `raw` .

GCLOUD WIDE FLAGS

These flags are available to all commands: [`--access-token-file`](https://docs.cloud.google.com/sdk/gcloud/reference#--access-token-file) , [`--account`](https://docs.cloud.google.com/sdk/gcloud/reference#--account) , [`--billing-project`](https://docs.cloud.google.com/sdk/gcloud/reference#--billing-project) , [`--configuration`](https://docs.cloud.google.com/sdk/gcloud/reference#--configuration) , [`--flags-file`](https://docs.cloud.google.com/sdk/gcloud/reference#--flags-file) , [`--flatten`](https://docs.cloud.google.com/sdk/gcloud/reference#--flatten) , [`--format`](https://docs.cloud.google.com/sdk/gcloud/reference#--format) , [`--help`](https://docs.cloud.google.com/sdk/gcloud/reference#--help) , [`--impersonate-service-account`](https://docs.cloud.google.com/sdk/gcloud/reference#--impersonate-service-account) , [`--log-http`](https://docs.cloud.google.com/sdk/gcloud/reference#--log-http) , [`--project`](https://docs.cloud.google.com/sdk/gcloud/reference#--project) , [`--quiet`](https://docs.cloud.google.com/sdk/gcloud/reference#--quiet) , [`--trace-token`](https://docs.cloud.google.com/sdk/gcloud/reference#--trace-token) , [`--user-output-enabled`](https://docs.cloud.google.com/sdk/gcloud/reference#--user-output-enabled) , [`--verbosity`](https://docs.cloud.google.com/sdk/gcloud/reference#--verbosity) .

Run `$ `[`gcloud help`](https://docs.cloud.google.com/sdk/gcloud/reference) for details.

NOTES

This command is currently in beta and might change without notice. This variant is also available:

```bash
gcloud alpha iam service-accounts keys get-public-key
```
