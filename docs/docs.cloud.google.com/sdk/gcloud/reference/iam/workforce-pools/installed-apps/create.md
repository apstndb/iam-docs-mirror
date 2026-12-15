---
name: documents/docs.cloud.google.com/sdk/gcloud/reference/iam/workforce-pools/installed-apps/create
uri: https://docs.cloud.google.com/sdk/gcloud/reference/iam/workforce-pools/installed-apps/create
title: gcloud iam workforce-pools installed-apps create
description: Offers tools and libraries that allow you to create and manage resources across Google Cloud.
data_source: docs.cloud.google.com
---

NAME

gcloud iam workforce-pools installed-apps create - create a workforce pool installed app

SYNOPSIS

`gcloud iam workforce-pools installed-apps create` ( [`INSTALLED_APP`](https://docs.cloud.google.com/sdk/gcloud/reference/iam/workforce-pools/installed-apps/create#INSTALLED_APP) : [`--location`](https://docs.cloud.google.com/sdk/gcloud/reference/iam/workforce-pools/installed-apps/create#--location) = `LOCATION` [`--workforce-pool`](https://docs.cloud.google.com/sdk/gcloud/reference/iam/workforce-pools/installed-apps/create#--workforce-pool) = `WORKFORCE_POOL` ) [`--all-scopes-granted`](https://docs.cloud.google.com/sdk/gcloud/reference/iam/workforce-pools/installed-apps/create#--all-scopes-granted) [`--client-id`](https://docs.cloud.google.com/sdk/gcloud/reference/iam/workforce-pools/installed-apps/create#--client-id) = `CLIENT_ID` \[ [`--description`](https://docs.cloud.google.com/sdk/gcloud/reference/iam/workforce-pools/installed-apps/create#--description) = `DESCRIPTION` \] \[ [`--display-name`](https://docs.cloud.google.com/sdk/gcloud/reference/iam/workforce-pools/installed-apps/create#--display-name) = `DISPLAY_NAME` \] \[ [`GCLOUD_WIDE_FLAG`](https://docs.cloud.google.com/sdk/gcloud/reference/iam/workforce-pools/installed-apps/create#GCLOUD-WIDE-FLAGS)` …` \]

DESCRIPTION

Create a workforce pool installed app.

EXAMPLES

To create an installed app with ID `my-installed-app` in the workforce pool `my-workforce-pool` with OAuth Client ID `my-client-id` , run:

```bash
gcloud iam workforce-pools installed-apps create my-installed-app --workforce-pool="my-workforce-pool" --location="global" --client-id="my-client-id" --all-scopes-granted --display-name="My Installed App" --description="My Installed App description"
```

POSITIONAL ARGUMENTS

Workforce pool installed app resource - The Workforce Pool Installed App to create. The arguments in this group can be used to specify the attributes of this resource.

This must be specified.

`INSTALLED_APP`  
ID of the workforce pool installed app or fully qualified identifier for the workforce pool installed app.

To set the `installed_app` attribute:

- provide the argument `installed_app` on the command line.

This positional argument must be specified if any of the other arguments in this group are specified.

`--location` = `LOCATION`  
The location for the workforce pool.

To set the `location` attribute:

- provide the argument `installed_app` on the command line with a fully specified name;
- provide the argument `--location` on the command line.

`--workforce-pool` = `WORKFORCE_POOL`  
The ID to use for the workforce pool, which becomes the final component of the resource name. This value must be a globally unique string of 6 to 63 lowercase letters, digits, or hyphens. It must start with a letter, and cannot have a trailing hyphen. The prefix `gcp-` is reserved for use by Google, and may not be specified. To set the `workforce-pool` attribute:

- provide the argument `installed_app` on the command line with a fully specified name;
- provide the argument `--workforce-pool` on the command line.

REQUIRED FLAGS

`--all-scopes-granted`  
Whether all scopes supported by Workforce Identity Federation are granted for the installed app.

`--client-id` = `CLIENT_ID`  
OAuth client ID of the app to be installed.

OPTIONAL FLAGS

`--description` = `DESCRIPTION`  
Description of the workforce pool installed app. Cannot exceed 256 characters in length.

`--display-name` = `DISPLAY_NAME`  
Display name for the workforce pool installed app. Cannot exceed 32 characters in length.

GCLOUD WIDE FLAGS

These flags are available to all commands: [`--access-token-file`](https://docs.cloud.google.com/sdk/gcloud/reference#--access-token-file) , [`--account`](https://docs.cloud.google.com/sdk/gcloud/reference#--account) , [`--billing-project`](https://docs.cloud.google.com/sdk/gcloud/reference#--billing-project) , [`--configuration`](https://docs.cloud.google.com/sdk/gcloud/reference#--configuration) , [`--flags-file`](https://docs.cloud.google.com/sdk/gcloud/reference#--flags-file) , [`--flatten`](https://docs.cloud.google.com/sdk/gcloud/reference#--flatten) , [`--format`](https://docs.cloud.google.com/sdk/gcloud/reference#--format) , [`--help`](https://docs.cloud.google.com/sdk/gcloud/reference#--help) , [`--impersonate-service-account`](https://docs.cloud.google.com/sdk/gcloud/reference#--impersonate-service-account) , [`--log-http`](https://docs.cloud.google.com/sdk/gcloud/reference#--log-http) , [`--project`](https://docs.cloud.google.com/sdk/gcloud/reference#--project) , [`--quiet`](https://docs.cloud.google.com/sdk/gcloud/reference#--quiet) , [`--trace-token`](https://docs.cloud.google.com/sdk/gcloud/reference#--trace-token) , [`--user-output-enabled`](https://docs.cloud.google.com/sdk/gcloud/reference#--user-output-enabled) , [`--verbosity`](https://docs.cloud.google.com/sdk/gcloud/reference#--verbosity) .

Run `$ `[`gcloud help`](https://docs.cloud.google.com/sdk/gcloud/reference) for details.

API REFERENCE

This command uses the `iam/v1` API. The full documentation for this API can be found at: <https://cloud.google.com/iam/>

NOTES

This variant is also available:

```bash
gcloud alpha iam workforce-pools installed-apps create
```
