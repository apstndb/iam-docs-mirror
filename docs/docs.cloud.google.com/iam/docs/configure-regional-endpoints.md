---
name: documents/docs.cloud.google.com/iam/docs/configure-regional-endpoints
uri: https://docs.cloud.google.com/iam/docs/configure-regional-endpoints
title: Configure regional and multi-regional endpoints for Agent Identity
description: Learn how to configure regional and multi-regional endpoints for Agent Identity to help meet data residency and sovereignty requirements.
data_source: docs.cloud.google.com
---

Regional and multi-regional endpoints let you route request traffic directly to Agent Identity and auth manager resources in a specific location to help meet [data residency](https://docs.cloud.google.com/assured-workloads/docs/data-residency) and data sovereignty requirements. These endpoints terminate Transport Layer Security (TLS) sessions in the location specified by the endpoint and allow requests to proceed only if the target resource's location matches the location that is specified by the endpoint.

For example, if you send a request to create or access an auth provider by using the `https://agentidentity.us-central1.rep.googleapis.com` endpoint, the request succeeds only if the auth provider's location is the `us-central1` region. For a list of locations that support regional and multi-regional endpoints, see [Agent Identity locations](https://docs.cloud.google.com/iam/docs/agent-identity-locations) .

> **Note:** Regional and multi-regional endpoints support only HTTPS requests. HTTP requests aren't supported.

## Before you begin

1.  Enable the Agent Identity API, if it is not already enabled.

    **Roles required to enable APIs**

    To enable APIs, you need the `serviceusage.services.enable` permission. If you created the project, then you likely already have this permission through the Owner role ( `roles/owner` ). Otherwise, you can get this permission through the Service Usage Admin role ( `roles/serviceusage.serviceUsageAdmin` ). [Learn how to grant roles](https://docs.cloud.google.com/iam/docs/granting-changing-revoking-access) .

2.  Verify that your target region or multi-region supports regional or multi-regional endpoints in [Agent Identity locations](https://docs.cloud.google.com/iam/docs/agent-identity-locations) .

## Construct a regional or multi-regional endpoint URL

To send requests to a specific region or multi-region, use the following endpoint URL formats for Agent Identity:

- **Agent Identity API (for managing agent identities and auth providers)** : `https://agentidentity. `` LOCATION `` .rep.googleapis.com`
- **Agent Identity Credentials API (for retrieving credentials and handling OAuth callbacks)** : `https://agentidentitycredentials. `` LOCATION `` .rep.googleapis.com`

Replace `LOCATION` with a [region or multi-region](https://docs.cloud.google.com/iam/docs/agent-identity-locations) that supports regional or multi-regional endpoints (for example, `us-central1` , `us` , or `eu` ).

> **Note:** Resources are stored in their specified location, regardless of which endpoint you use to create them. If you create a resource in a supported location by using the default global endpoint ( `https://agentidentity.googleapis.com` ), you can view and manage that resource by using the matching regional or multi-regional endpoint ( `https://agentidentity. `` LOCATION `` .rep.googleapis.com` ). Similarly, if you create a resource by using a regional or multi-regional endpoint, you can view and manage it by using the global endpoint.

### OAuth callback redirect URI host matching

When you create a [3-legged OAuth auth provider](https://docs.cloud.google.com/iam/docs/auth-with-3lo-v2) , the auth manager sets the `threeLeggedOauth.redirectUrl` field based on the Agent Identity API endpoint that you use:

- If you create the auth provider by using a regional or multi-regional endpoint ( `https://agentidentity. `` LOCATION `` .rep.googleapis.com` ), then the generated OAuth callback redirect URI uses the matching regional or multi-regional credentials endpoint:

  ```
  https://agentidentitycredentials.LOCATION.rep.googleapis.com/v1/projects/PROJECT_ID/locations/LOCATION/authProviders/AUTH_PROVIDER_NAME/oauthcallback
  ```

- If you create the auth provider by using the default global endpoint ( `https://agentidentity.googleapis.com` ), the generated OAuth callback redirect URI uses the global credentials endpoint:

  ```
  https://agentidentitycredentials.googleapis.com/v1/projects/PROJECT_ID/locations/LOCATION/authProviders/AUTH_PROVIDER_NAME/oauthcallback
  ```

Replace the following:

- `LOCATION` : The [region or multi-region](https://docs.cloud.google.com/iam/docs/agent-identity-locations) where your auth provider is deployed (for example, `us-west1` ).
- `PROJECT_ID` : Your Google Cloud project ID.
- `AUTH_PROVIDER_NAME` : The name of your auth provider.

For example, if you create the auth provider by using the `us-west1` regional endpoint, then register the following redirect URI in your OAuth client application:

```
https://agentidentitycredentials.us-west1.rep.googleapis.com/v1/projects/my-project/locations/us-west1/authProviders/bigquery-mcp-3lo-authprovider/oauthcallback
```

During the 3-legged OAuth flow, the `/oauthcallback` endpoint verifies that the HTTP request host matches the host in the auth provider's stored `threeLeggedOauth.redirectUrl` field. If the hosts don't match, the endpoint returns an HTTP `400 Bad Request` status code with a `Callback host mismatch` error message. For instructions on configuring your OAuth client application, see [Register the redirect URI](https://docs.cloud.google.com/iam/docs/auth-with-3lo-v2#update-oauth-client) .

If you implement a [custom UI validation endpoint](https://docs.cloud.google.com/iam/docs/auth-with-3lo-v2#validation-endpoint) that calls the `FinalizeCredentials` API method directly, then send the `FinalizeCredentials` request to the matching regional or multi-regional credentials endpoint ( `https://agentidentitycredentials. `` LOCATION `` .rep.googleapis.com/v1` ).

## Configure regional endpoints in tools and SDKs

You can configure the Google Cloud CLI and the Agent Development Kit (ADK) to send requests to regional or multi-regional endpoints.

### Configure the gcloud CLI

To send Agent Identity API requests to a regional or multi-regional endpoint by using the gcloud CLI, do one of the following:

- Set the `api_endpoint_overrides/agentidentity` property to the regional or multi-regional endpoint:

  ```bash
  gcloud config set api_endpoint_overrides/agentidentity \
      https://agentidentity.LOCATION.rep.googleapis.com/
  ```

- Set the `CLOUDSDK_API_ENDPOINT_OVERRIDES_AGENTIDENTITY` environment variable:

  ```bash
  export CLOUDSDK_API_ENDPOINT_OVERRIDES_AGENTIDENTITY="https://agentidentity.LOCATION.rep.googleapis.com/"
  ```

Replace `LOCATION` with a supported region or multi-region (for example, `us-central1` , `us` , or `eu` ).

### Configure the ADK

To configure an agent built with the ADK to retrieve credentials from a regional or multi-regional endpoint, set the `AGENT_IDENTITY_CREDENTIALS_TARGET_HOST` environment variable in your agent environment:

```bash
export AGENT_IDENTITY_CREDENTIALS_TARGET_HOST="agentidentitycredentials.LOCATION.rep.googleapis.com"
```

Replace `LOCATION` with a supported region or multi-region (for example, `us-central1` , `us` , or `eu` ).

## Restrict global endpoint usage

To help enforce the use of regional or multi-regional endpoints, use the `constraints/gcp.restrictEndpointUsage` organization policy constraint to block requests to the global API endpoint. For more information, see [Restrict endpoint usage](https://docs.cloud.google.com/assured-workloads/docs/restrict-endpoint-usage) in the Assured Workloads documentation.

## What's next

- [Agent Identity locations](https://docs.cloud.google.com/iam/docs/agent-identity-locations)
- [Agent Identity overview](https://docs.cloud.google.com/iam/docs/agent-identity-overview)
- [Agent Identity auth manager overview](https://docs.cloud.google.com/iam/docs/auth-manager-overview)
- [Authenticate using 3-legged OAuth with auth manager](https://docs.cloud.google.com/iam/docs/auth-with-3lo-v2)
- [Manage Agent Identity auth providers](https://docs.cloud.google.com/iam/docs/manage-auth-providers-v2)
- [Troubleshoot Agent Identity authentication issues](https://docs.cloud.google.com/iam/docs/troubleshoot-auth-manager)
- [Regional and multi-regional service endpoints](https://docs.cloud.google.com/vpc/docs/regional-service-endpoints)
