---
name: documents/docs.cloud.google.com/sdk/gcloud/reference/iam/workforce-pools/create-login-config
uri: https://docs.cloud.google.com/sdk/gcloud/reference/iam/workforce-pools/create-login-config
title: gcloud iam workforce-pools create-login-config
description: Offers tools and libraries that allow you to create and manage resources across Google Cloud.
data_source: docs.cloud.google.com
---

NAME

gcloud iam workforce-pools create-login-config - create a login configuration file to enable sign-in via a web-based authorization flow using Workforce Identity Federation

SYNOPSIS

`gcloud iam workforce-pools create-login-config` [`AUDIENCE`](https://docs.cloud.google.com/sdk/gcloud/reference/iam/workforce-pools/create-login-config#AUDIENCE) [`--output-file`](https://docs.cloud.google.com/sdk/gcloud/reference/iam/workforce-pools/create-login-config#--output-file) = `OUTPUT_FILE` \[ [`--activate`](https://docs.cloud.google.com/sdk/gcloud/reference/iam/workforce-pools/create-login-config#--activate) \] \[ [`GCLOUD_WIDE_FLAG`](https://docs.cloud.google.com/sdk/gcloud/reference/iam/workforce-pools/create-login-config#GCLOUD-WIDE-FLAGS)` …` \]

DESCRIPTION

This command creates a configuration file to enable browser based third-party sign in with Workforce Identity Federation through `gcloud auth login --login-config=/path/to/config.json` .

EXAMPLES

To create a login configuration by using the short-format audience, run:

```bash
gcloud iam workforce-pools create-login-config $WORKFORCE_POOL_ID/$PROVIDER_ID --output-file=login-config.json
```

To create a login configuration by using the full resource name audience, run:

```bash
gcloud iam workforce-pools create-login-config locations/global/workforcePools/$WORKFORCE_POOL_ID/providers/$PROVIDER_ID --output-file=login-config.json
```

POSITIONAL ARGUMENTS

`AUDIENCE`  
The workforce pool provider resource name in the format "\<pool\>/\<provider\>" or "locations/\<location\>/workforcePools/\<pool\>/providers/\<provider\>".

REQUIRED FLAGS

`--output-file` = `OUTPUT_FILE`  
Location to store the generated login configuration file.

OPTIONAL FLAGS

`--activate`  
Sets the property `auth/login_config_file` to the created login configuration file. Calling [`gcloud auth login`](https://docs.cloud.google.com/sdk/gcloud/reference/auth/login) will automatically use this login configuration unless it is explicitly unset.

GCLOUD WIDE FLAGS

These flags are available to all commands: [`--access-token-file`](https://docs.cloud.google.com/sdk/gcloud/reference#--access-token-file) , [`--account`](https://docs.cloud.google.com/sdk/gcloud/reference#--account) , [`--billing-project`](https://docs.cloud.google.com/sdk/gcloud/reference#--billing-project) , [`--configuration`](https://docs.cloud.google.com/sdk/gcloud/reference#--configuration) , [`--flags-file`](https://docs.cloud.google.com/sdk/gcloud/reference#--flags-file) , [`--flatten`](https://docs.cloud.google.com/sdk/gcloud/reference#--flatten) , [`--format`](https://docs.cloud.google.com/sdk/gcloud/reference#--format) , [`--help`](https://docs.cloud.google.com/sdk/gcloud/reference#--help) , [`--impersonate-service-account`](https://docs.cloud.google.com/sdk/gcloud/reference#--impersonate-service-account) , [`--log-http`](https://docs.cloud.google.com/sdk/gcloud/reference#--log-http) , [`--project`](https://docs.cloud.google.com/sdk/gcloud/reference#--project) , [`--quiet`](https://docs.cloud.google.com/sdk/gcloud/reference#--quiet) , [`--trace-token`](https://docs.cloud.google.com/sdk/gcloud/reference#--trace-token) , [`--user-output-enabled`](https://docs.cloud.google.com/sdk/gcloud/reference#--user-output-enabled) , [`--verbosity`](https://docs.cloud.google.com/sdk/gcloud/reference#--verbosity) .

Run `$ `[`gcloud help`](https://docs.cloud.google.com/sdk/gcloud/reference) for details.

NOTES

These variants are also available:

```bash
gcloud alpha iam workforce-pools create-login-config
```

```bash
gcloud beta iam workforce-pools create-login-config
```
