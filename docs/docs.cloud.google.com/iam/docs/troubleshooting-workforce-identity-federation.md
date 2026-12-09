---
name: documents/docs.cloud.google.com/iam/docs/troubleshooting-workforce-identity-federation
uri: https://docs.cloud.google.com/iam/docs/troubleshooting-workforce-identity-federation
title: Troubleshoot Workforce Identity Federation
description: Resolve issues with Workforce Identity Federation.
data_source: docs.cloud.google.com
---

To diagnose and resolve authentication and provisioning errors in [Workforce Identity Federation](https://docs.cloud.google.com/iam/docs/workforce-identity-federation) , inspect your identity provider (IdP) responses and Cloud Audit Logs. These checks help you identify configuration mismatches and restore user access.

## Inspect the IdP response

This section shows you how to inspect the response from your identity provider (IdP) to troubleshoot issues listed in this document.

### Browser-based sign-in

To inspect the response returned by your IdP, generate a [HAR file](https://en.wikipedia.org/wiki/HAR_(file_format)) using a tool of your choice. For example, you can use [Google Admin Toolbox HAR Analyzer](https://toolbox.googleapps.com/apps/har_analyzer/) , which provides instructions for generating a HAR file and the tools to upload and analyze it.

> **Important:** If you are requesting the HAR file from your users, request that they clean up any personally identifiable information (PII) and cookies from the HAR file before sending it.

### SAML

To inspect the SAML IdP response, perform the following steps:

1.  Locate the value of the `SAMLResponse` request parameter in the HAR file that is logged against the URL with path `/signin-callback` .
2.  Decode it using a tool of your choice—for example, you can use [Google Admin Toolbox Encode/Decode](https://toolbox.googleapps.com/apps/encode_decode/) .

### OIDC

To inspect the OIDC IdP response, perform the following steps. This approach doesn't work with code flow.

1.  Look for the `id_token` request parameter in the HAR file that is logged against a URL with the path `/signin-callback` .
2.  Decode it using a JWT debugging tool of your choice.

### gcloud CLI

To inspect the response from your IdP when using the gcloud CLI, copy the contents of the file that you passed in the `--credential-source-file` flag when running the `gcloud iam workforce-pools create-cred-config` command, then perform the following steps:

### SAML

Decode the SAML IdP response using a tool of your choice—for example, you can use [Google Admin Toolbox Encode/Decode](https://toolbox.googleapps.com/apps/encode_decode/) .

### OIDC

Decode the OIDC IdP response using a JWT debugging tool of your choice.

## Review logs

To determine whether Google Cloud is communicating with your IdP and review transaction information, you can inspect the Cloud Audit Logs logs.

To see log examples, see [Example audit logs](https://docs.cloud.google.com/iam/docs/audit-logging/examples-workforce-identity) .

## Workforce pool and provider management errors

This section provides suggestions to fix common errors that you might encounter when managing pools and providers.

### General attribute mapping errors

To troubleshoot workforce identity pool provider attribute mapping issues, do the following:

- Inspect the attributes, otherwise known as claims, in your IdP configuration. Verify how your attribute mappings convert IdP attributes into Google Cloud attributes and how your conditions evaluate those attributes to allow or deny access in the Google Cloud console.

  1.  Ensure that you have the **IAM Workforce Pool Editor** ( `roles/iam.workforcePoolEditor` ) role.

  2.  To enable the browser-based sign-in flow for Workforce Identity Federation, add `https://auth.cloud.google/signin-callback/locations/global/workforcePools/ `` POOL_ID `` /providers/ `` PROVIDER_ID` to your IdP's list of allowed redirect URIs.

  3.  In the Google Cloud console, go to **Workforce Identity Pools** .

  4.  From the list of pools, click the name of the pool you want to verify.

  5.  In the **Workforce pool details** page, click the name of the IdP you want to verify.

  6.  In the **Provider Details** page, click **Debug IdP token** .

  7.  In the **Sign in** dialog, sign in to your IdP as a test user.

  The **Validate your provider attributes** page displays the mapped attributes and the result of your attribute condition.

  The **Mapped attributes from your IdP token** section displays how Google attributes, such as `google.subject` , are populated from your IdP's token based on your mapping configuration. An error icon appears if a mapping is incorrect.

  The **Attribute condition** section shows the boolean result of your condition. If the condition evaluates to `false` , the sign-in is blocked.

  To view the full assertion token, click **View full token** . This shows the raw JSON object from your IdP. Reference a top-level property in your mappings using the format `assertion.PROPERTY_NAME` .

  To correct any errors, you can edit the configuration:

  1.  In the **Validate your provider attributes** page, click **Edit** .
  2.  Make the necessary changes.
  3.  To start a new test and see the updated results, click **Save and refetch token** .

- Inspect tokens that are generated from your IdP. To learn how to generate a token from your IdP, consult your IdP's documentation.

- Review Workforce Identity Federation detailed audit logging in Cloud Audit Logs.

Detailed audit logging logs authentication and authorization errors alongside claims that were received by Workforce Identity Federation.

You can enable detailed audit logging when you create your workforce identity pool provider. To enable detailed audit logging, add the `--detailed-audit-logging` flag when you create your workforce identity pool provider.

### Permission denied

This error occurs when the user attempting to configure Workforce Identity Federation doesn't have the role IAM Workforce Pool Admin ( `roles/iam.workforcePoolAdmin` ).

### INVALID_ARGUMENT: Missing OIDC web single sign-on config

The following error occurs when the `web-sso-response-type` and `web-sso-assertion-claims-behavior` fields are not set when creating an OIDC workforce identity pool provider:

```
ERROR: (gcloud.iam.workforce-pools.providers.create-oidc) INVALID_ARGUMENT: Missing OIDC web single sign-on config.
```

To resolve this error, follow the steps in the [Create a provider](https://docs.cloud.google.com/iam/docs/manage-workforce-identity-pools-providers#create_a_provider) section to set the fields appropriately when you create the OIDC workforce identity pool provider.

### Rate limit exceeded (HTTP 429)

This error occurs when your organization has exhausted its quota for workforce identity pool token exchange ( `sts.googleapis.com/workforce_requests` ).

This quota is enforced for each organization and defaults to 1,000 requests per minute. Because this quota is shared across every workforce identity pool, provider, user, and automated workload in your organization, a single high-frequency client can cause HTTP `429` errors across the organization, including for administrators. For more information, see [Quotas and limits](https://docs.cloud.google.com/iam/quotas) .

To resolve this issue, do the following:

1.  To perform these steps when your quota is exceeded, use an administrator account that doesn't authenticate through Workforce Identity Federation, such as an emergency access super administrator account in Cloud Identity. If you're signed in through Workforce Identity Federation, then Google Cloud CLI commands and new Google Cloud console sign-in sessions might be throttled.

2.  To confirm that the quota is exhausted, go to the **IAM & Admin** \> **Quotas** page in the Google Cloud console. Set the resource selector to your organization rather than a project, and then select the **Workforce Pool token exchange requests** quota.

3.  To identify the source of the traffic, use one of the following methods:

    - **Review your IdP sign-in logs** : Check your IdP sign-in logs for an application, service principal, or user account that issues tokens at an unusually high rate. For example, inspect the Okta System Log or the Microsoft Entra ID sign-in logs.
    - **Review workload configurations** : Check your automated jobs, CI/CD pipelines, daemon agents, and Google Kubernetes Engine workloads that are configured with a workforce credential configuration file.

4.  To contain the traffic, choose the option that resolves the issue with the fewest disruptions to your workforce:

    | Action                                                                                                         | Effect on your users                                                                                                                                                                                                                                    |
    |----------------------------------------------------------------------------------------------------------------|---------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------|
    | **Stop the workload** by scaling the deployment to zero, deleting the job, or revoking the client in your IdP. | This option doesn't affect your users. Use this option when you can identify the specific workload.                                                                                                                                                     |
    | **Disable programmatic sign-in** on the workforce identity pool.                                               | This option blocks all programmatic token exchange for the pool, including `gcloud` and `kubectl` commands for your human users. Signing in to the Google Cloud console continues to work. Use this option when you can't locate the specific workload. |
    | **Disable the pool or provider** to stop all authentication requests.                                          | This option blocks authentication for the entire workforce identity pool or provider.                                                                                                                                                                   |

    To disable programmatic sign-in, run the following command:

    ```
    gcloud iam workforce-pools update WORKFORCE_POOL_ID \
        --location="global" \
        --disable-programmatic-signin
    ```

    Replace `WORKFORCE_POOL_ID` with the ID of the workforce identity pool.

    After you stop the problematic workload, re-enable programmatic sign-in by running the `gcloud iam workforce-pools update` command with the `--no-disable-programmatic-signin` flag.

    > **Note:** Deleting a workforce identity pool subject doesn't reduce quota consumption because the quota is consumed when the token exchange request is received, before authorization is evaluated.

5.  To help prevent future quota exhaustion, apply the following practices:

    - Migrate automated workloads to [Workload Identity Federation](https://docs.cloud.google.com/iam/docs/workload-identity-federation) .
    - Retry throttled requests with exponential backoff and jitter. Tight retry loops increase traffic saturation and extend the outage.
    - Configure [alerts at 80% of your quota](https://docs.cloud.google.com/iam/docs/best-practices-workforce-identity-federation#monitor-quota) so that you're notified before you reach the quota limit.
    - If your steady-state demand regularly exceeds the limit, then request a quota increase through Cloud Customer Care in advance.

## Sign-in errors

This section provides suggestions to fix common errors that a Workforce Identity Federation user might encounter when they sign in.

### Common sign-in errors

#### The given credential is rejected by the attribute condition

This error occurs when the [attribute condition](https://docs.cloud.google.com/iam/docs/workforce-identity-federation#attribute-conditions) that is set on the workforce identity pool provider was not met.

For example, consider the following attribute condition:

### SAML

```
'gcp-users' in assertion.attributes.groups
```

### OIDC

```
'gcp-users' in assertion.groups
```

In this case, you see the error if the list of groups sent in the `groups` attribute by your IdP doesn't contain `gcp-users` .

To resolve this error, perform the following steps:

1.  [Describe the provider](https://docs.cloud.google.com/iam/docs/manage-workforce-identity-pools-providers#describe_a_provider) that was used to sign in, and check that the `attributeCondition` is correct. For information about operations that are supported in conditions, see the [Language Definition](https://github.com/google/cel-spec/blob/master/doc/langdef.md) .

2.  Follow the steps in [inspect the IdP response](https://docs.cloud.google.com/iam/docs/troubleshooting-workforce-identity-federation#inspect-idp-response) to see the attributes that are returned by the IdP, and confirm if the attribute condition is well-formed and accurate.

3.  Sign in to your IdP's admin console, and check if the IdP attributes referenced in the attribute condition are set up correctly. If necessary, consult your IdP's documentation.

#### The mapped attribute must be of type STRING

This error occurs for a SAML workforce identity pool provider when the attribute specified in the error message is expected to be a single-valued STRING, but it is mapped to a list in the [attribute mapping](https://docs.cloud.google.com/iam/docs/workforce-identity-federation#attribute-mappings) .

For example, consider a SAML workforce identity pool provider that has the attribute mapping, `attribute.role=assertion.attributes.userRole` . In a SAML assertion, an `Attribute` can have multiple `AttributeValue` tags as shown in the example that follows. Thus, all SAML attributes are considered lists, so `assertion.attributes.userRole` is a list.

```
<saml:Attribute Name="userRole">
    <saml:AttributeValue>
      security-admin
    </saml:AttributeValue>
    <saml:AttributeValue>
      user
    </saml:AttributeValue>
</saml:Attribute>
```

In this example, you might see the following error:

```
The mapped attribute 'attribute.role' must be of type STRING
```

To resolve this issue, perform the following steps:

1.  [Describe the provider](https://docs.cloud.google.com/iam/docs/manage-workforce-identity-pools-providers#describe_a_provider) that was used to sign in, and identify the IdP attribute that is set in the `attributeMapping` . Check the attribute against the attribute presented in the error message. In the previous example, an IdP attribute called `userRole` is mapped to the `role` attribute and the `role` attribute appears in the error sample.

2.  When updating the attribute mapping, consider the following:

    > **Note:** Only `google.groups` accepts a list.

    - If the attribute that causes the error is list valued, identify an alternative, stable, string-valued attribute. Then, update the attribute mapping to use it by referencing its first item. For the previous example, if `myRole` was identified as the alternative single-valued IdP attribute, then the attribute mapping is the following:

      ```
      attribute.role=assertion.attributes.myRole[0]
      ```

    - Alternatively, if the attribute is known to be single-valued, update the attribute mapping to use the first item from the list. For the previous example, if `userRole` contains only one role, you can use the following mapping:

      ```
      attribute.role=assertion.attributes.userRole[0]
      ```

    - To derive a single-valued, stable identifier from the list, see [Language Definition](https://github.com/google/cel-spec/blob/master/doc/langdef.md) and update your attribute mapping accordingly.

See the [inspect the IdP response](https://docs.cloud.google.com/iam/docs/troubleshooting-workforce-identity-federation#inspect-idp-response) section to see the response that is returned by the IdP.

#### Could not obtain a value for google.subject from the given credential

This error occurs when the required claim `google.subject` couldn't be mapped using the [attribute mapping](https://docs.cloud.google.com/iam/docs/workforce-identity-federation#attribute-mappings) that you set in your workforce identity pool provider configuration.

To resolve this error, perform the following steps:

1.  [Describe the provider](https://docs.cloud.google.com/iam/docs/manage-workforce-identity-pools-providers#describe_a_provider) , and inspect the `attributeMapping` . Identify the mapping that is configured for `google.subject` . If the mapping is not correct, update the workforce identity pool provider.

2.  See the [inspect the IdP response](https://docs.cloud.google.com/iam/docs/troubleshooting-workforce-identity-federation#inspect-idp-response) section to see the response returned by the IdP. Inspect the value of the attribute from IdP response that is mapped to `google.subject` in your attribute mappings.

    If the value is empty or incorrect, log in to your IdP's admin console, and inspect the configured attributes. For the attributes, check if your affected user has corresponding data in your IdP. Update your IdP configuration to correct the attributes or user information accordingly.

3.  Retry sign-in.

#### Size of mapped attributes exceeds the limit

The following error occurs when a federated user attempts to sign in:

```
The size of the entire mapped attributes exceeds the 16 KB limit.
```

To resolve this issue, ask your IdP administrator to reduce the number of attributes that your IdP emits. Your IdP only needs to emit attributes that are needed to federate users to Google Cloud. To learn more about attribute mapping limits, see [attribute mappings](https://docs.cloud.google.com/iam/docs/workforce-identity-federation#attribute-mappings) .

For example, if your IdP emits a large number of `google.groups` that are mapped attributes in your workforce identity pool provider, a sign-in attempt can fail. Ask your administrator to restrict the number of groups that your IdP emits.

#### Count of groups exceeds the limit

The following error occurs when a federated user attempts to sign in:

```
The current count of GROUPS_COUNT mapped attribute google.groups exceeds the GROUPS_COUNT_LIMIT count limit. Either modify your attribute mapping or the incoming assertion to produce a mapped attribute that has fewer than GROUPS_COUNT_LIMIT groups.
```

This error includes the following values:

- `GROUPS_COUNT` : the count of groups that the IdP emits

- `GROUPS_COUNT_LIMIT` : Google Cloud's count limit for groups

This error occurs when the number of groups emitted by the IdP exceeds Google Cloud's limit. Groups are mapped to Google Cloud using the attribute `google.groups` .

To resolve this issue, ask your administrator to reduce the number of groups that your IdP emits. Your IdP only needs to emit groups that are used to federate users to Google Cloud. Learn more about groups-related limits in [attribute mappings](https://docs.cloud.google.com/iam/docs/workforce-identity-federation#attribute-mappings) .

#### 400. That's an error

This error occurs when either the request wasn't received as expected or it was malformed.

To resolve this error, perform the following steps:

1.  Follow the steps in [Inform your users how to sign in](https://docs.cloud.google.com/iam/docs/workforce-console-sso#inform-users) section to verify if you are following the correct steps to sign in.

2.  Compare your workforce identity pool provider configuration with your IdP configuration.

### Extra attributes sign-in errors

This section provides suggestions to fix errors when using [extra attributes](https://docs.cloud.google.com/iam/docs/workforce-sign-in-microsoft-entra-id-scalable-groups#extra-attributes) .

#### Login fails when extra attributes are configured

If you have configured extra attributes, any configuration issue—such as an incorrect client ID, client secret, or issuer URI—causes the sign-in attempt to fail.

To resolve this error, perform the following steps:

1.  [Describe the provider](https://docs.cloud.google.com/iam/docs/manage-workforce-identity-pools-providers#describe_a_provider) and verify that the client ID and issuer URI are correct.
2.  Verify that the client secret is valid and hasn't expired.
3.  In your IdP, verify that the application has the [required permissions](https://docs.cloud.google.com/iam/docs/workforce-sign-in-microsoft-entra-id-scalable-groups#extra-attributes) .

#### Groups from SAML or OIDC assertion are ignored

When extra attributes are configured, Workforce Identity Federation ignores any group information provided directly in the SAML or OIDC claims. Instead, it only uses the groups fetched using the backchannel (for example, using the Microsoft Graph API).

If your users aren't seeing the expected groups, ensure that the groups are correctly retrieved using the backchannel and that any [attribute filters](https://docs.cloud.google.com/iam/docs/workforce-sign-in-microsoft-entra-id-scalable-groups#extra-attributes) are configured correctly.

### OIDC sign-in errors

This section provides suggestions to fix OIDC-specific errors that a Workforce Identity Federation user might encounter when they sign in.

#### Error connecting to the given credential's issuer

This error occurs when an OIDC workforce identity pool provider is unable to reach the OIDC discovery document or JWKS URI.

To resolve this error, perform the following steps:

1.  [Describe the provider](https://docs.cloud.google.com/iam/docs/manage-workforce-identity-pools-providers#describe_a_provider) , and inspect the configured `issuerUri` . Construct the discovery document URL by appending `/.well-known/openid-configuration` to your issuer URI. For example, if your `issuerUri` is `https://example.com` , the discovery document URL would be `https://example.com/.well-known/openid-configuration` .

2.  Open the discovery document URL in an incognito browsing window.

    1.  If the URL doesn't open or the browser displays a `404` error, consult your IdP's documentation to identify the correct issuer URI. If necessary, update the `issuerUri` in your workforce identity pool provider.

        If your IdP is running on premises, consult your IdP's documentation to provision it for access over the internet.

    2.  If the URL opens, check for the following conditions:

        1.  Check that the URL doesn't redirect too many times before serving the discovery document. If it does, consult with your IdP's administrator to remedy the issue.

        2.  Check the IdP response time. Consult with your IdP administrator to reduce the response latency.

        3.  The opened discovery document should be in the [JSON](https://en.wikipedia.org/wiki/JSON) format.

        4.  Look for a `jwks_uri` field in the JSON.

            1.  Verify that the associated URL value also opens.
            2.  Verify that the URL satisfies the conditions as described earlier in this guide.

    3.  Retry sign-in.

### SAML sign-in errors

This section provides suggestions to fix SAML-specific errors that a Workforce Identity Federation user might encounter when they sign in.

#### Failed to verify the signature in SAMLResponse

This error occurs for a SAML workforce identity pool provider when the signature on the IdP response cannot be verified using any of the X.509 certificates provided in the IdP metadata XML that you configured in your workforce identity pool provider. A common cause of this error is that the verification certificate on your IdP was rotated, but you did not update the workforce identity pool provider configuration with the latest IdP metadata XML file.

To resolve this error, perform the following steps:

1.  Optional: Follow the steps in [inspect the IdP response](https://docs.cloud.google.com/iam/docs/troubleshooting-workforce-identity-federation#inspect-idp-response) to see the response returned by the IdP and locate the `X509Certificate` field in it. [Describe the provider](https://docs.cloud.google.com/iam/docs/manage-workforce-identity-pools-providers#describe_a_provider) that you used to sign in, and inspect the `X509Certificate` field present in the `idpMetadataXml` value that is set on the workforce identity pool provider. Compare the certificate with the one seen in the response returned by your IdP. The certificates must match.

2.  Log in to your IdP's admin console, and download the latest metadata XML.

3.  Update the workforce identity pool provider with the downloaded IdP metadata XML.

4.  Retry sign-in.

#### Recipient in SAML assertion is not set to the correct ACS URL

This error occurs for a SAML workforce identity pool provider when the IdP response contains an incorrect value for the `Recipient` field on the `SubjectConfirmationData` tag.

To resolve this error, update the `Recipient URL` , `Redirect URL` , or the equivalent field in your IdP's configuration to use the redirect URL described in the [Set up redirect URLs in your IdP](https://docs.cloud.google.com/iam/docs/workforce-console-sso#set-up-redirect) , and retry sign-in.

Follow the steps in [inspect the IdP response](https://docs.cloud.google.com/iam/docs/troubleshooting-workforce-identity-federation#inspect-idp-response) to see the response returned by the IdP, and confirm that the `Recipient` field is correct.

For example, for the workforce identity pool provider `locations/global/workforcePools/example-pool/providers/example-provider` , the `Recipient` containing the redirect URL appears in the IdP's SAML response as follows:

```
<SubjectConfirmationData Recipient="https://auth.cloud.google/signin-callback/locations/global/workforcePools/example-pool/providers/example-provider"
```

#### SAMLResponse destination does not match RP callback URL

This error occurs for a SAML workforce identity pool provider when the IdP response contains an incorrect value for the `Destination` field on the `Response` tag.

To resolve this error, update the `Destination URL` , `Redirect URL` , or the equivalent field in your IdP's configuration to use the redirect URL described in [Set up redirect URLs in your IdP](https://docs.cloud.google.com/iam/docs/workforce-console-sso#set-up-redirect) .

Follow the steps in [inspect the IdP response](https://docs.cloud.google.com/iam/docs/troubleshooting-workforce-identity-federation#inspect-idp-response) to see the response returned by the IdP and confirm that the `Destination` field is correct.

For example, for a workforce identity pool provider `locations/global/workforcePools/example-pool/providers/example-provider` , the `Destination` containing the redirect URL would appear in the IdP's SAML response as follows:

```
<Response Destination="https://auth.cloud.google/signin-callback/locations/global/workforcePools/example-pool/providers/example-provider"
```

#### Invalid assertion: missing or empty NameID

This error occurs when the SAML response received from your IdP doesn't contain the `NameID` field or it has an empty value.

To resolve this error, consult your IdP documentation to configure it to send the `NameID` , which is the subject of a SAML assertion, typically the user who is being authenticated.

> **Note:** `NameID` is required even if you decide to map a different attribute to `google.subject` in the attribute mapping.

Follow the steps in [inspect the IdP response](https://docs.cloud.google.com/iam/docs/troubleshooting-workforce-identity-federation#inspect-idp-response) to see the response returned by the IdP and the `NameID` that is set on it.

#### All `<AudienceRestriction>` s should contain the SAML RP entity ID

This error occurs when the `AudienceRestriction` tags in the SAML response from your IdP don't set an `Audience` tag with a value that represents the entity ID of the workforce identity pool provider.

To resolve this error, perform the following steps:

1.  Consult your IdP documentation on how to configure the audience in the `AudienceRestriction` tags that it sends in the SAML response. Typically, the audience is configured by setting up the `Entity ID` or `Audience` field in your IdP configuration. See [Create a workforce identity pool provider's](https://docs.cloud.google.com/iam/docs/configuring-workforce-identity-federation#saml) SAML section to see the value `SP Entity ID` that should be set.

2.  After updating your IdP configuration, retry sign-in.

Follow the steps in [inspect the IdP response](https://docs.cloud.google.com/iam/docs/troubleshooting-workforce-identity-federation#inspect-idp-response) to see the response returned by the IdP and the `AudienceRestriction` s that are set on it.

### SCIM sign-in errors

This section describes how to resolve SCIM-specific errors that a Workforce Identity Federation user might encounter when they sign in.

#### SCIM tenant couldn't be found

This error occurs when a user tries to sign in using a workforce identity pool provider that's configured to use SCIM, but no SCIM tenant is configured for that provider.

When this occurs, users get the following error when they try to sign in:

`There was an issue signing in with your identity provider.`

To resolve this error, do the following for your identity provider:

1.  Configure a SCIM tenant and token on Google Cloud ( [Microsoft Entra ID](https://docs.cloud.google.com/iam/docs/configure-scim-ms-entra#configure-scim-tenant-token-gcp) \| [Okta](https://docs.cloud.google.com/iam/docs/configure-scim-okta#configure-scim-tenant-token-gcp) ).
2.  Link the provider to a SCIM tenant ( [Microsoft Entra ID](https://docs.cloud.google.com/iam/docs/configure-scim-ms-entra#update-provider-enable-scim) \| [Okta](https://docs.cloud.google.com/iam/docs/configure-scim-okta#update-provider-enable-scim) ).

#### Sign-in fails when SCIM usage is enabled for users and groups

When `--scim-usage` is set to `enabled-for-users-groups` , web sign-in and OAuth sign-in attempts might fail with the following error messages:

- **SCIM user not found or inactive:**

  - **Error:** `The workforce identity pool provider is configured to use identity information that is provided using SCIM, but a SCIM User could not be associated with the google.subject from the given credential.` or `... the SCIM User associated with the google.subject from the given credential is not active.`
  - **Cause:** The user hasn't synced to Google Cloud by using SCIM, the mapped `google.subject` in the provider does not match the SCIM user mapping, or the user is marked `active: false` in the IdP.
  - **Resolution:** In your IdP, verify that the user is provisioned by using SCIM, ensure their status is active, and verify that the provider attribute mapping and SCIM tenant claim mapping for `google.subject` refer to the same identity.

- **CEL evaluation or claim mapping error:**

  - **Error:** `Failed to map attributes from the given credential with SCIM Tenant config.`
  - **Cause:** A CEL expression in `--claim-mapping` is invalid or failed during evaluation.
  - **Resolution:** Review your SCIM tenant's `--claim-mapping` expressions to ensure valid CEL syntax and supported attribute names.

- **Mapped attribute size limits exceeded:**

  - **Error:** `The size of SCIM mapped attribute google.display_name exceeds the 100 bytes limit.` or `The size of entire SCIM mapped attributes exceeds the 16 kB limit.`
  - **Cause:** An individual mapped attribute exceeded its size limit (for example, 100 bytes for `google.display_name` , 32 bytes for `google.posix_username` , 127 bytes for `google.subject` ), or the total serialized mapped claims exceeded 16 kB.
  - **Resolution:** Adjust your SCIM tenant claim mappings or update IdP attribute values to remain within the allowed limits.

## SCIM provisioning and synchronization errors

This section describes how to resolve issues with SCIM provisioning and synchronization in Workforce Identity Federation.

### SCIM token authentication failure (HTTP 401 or 403)

This error occurs when identity provider (IdP) logs report authentication failures ( `HTTP 401 Unauthorized` or `HTTP 403 Forbidden` ). Common causes include the following:

- The SCIM token is missing, invalid, or expired.
- The SCIM token contains extra spaces.
- The request lacks the `Authorization: Bearer <TOKEN>` header.
- The SCIM token has insufficient permissions.

To resolve this issue, do the following:

1.  In your IdP provisioning configuration, verify that the SCIM token matches the secret token generated in Google Cloud without extra whitespace.

2.  If the token is lost or invalid, generate a new SCIM token:

    > **Note:** Each SCIM tenant supports a maximum of two SCIM tokens. If you already have two tokens, you must delete an existing token before creating a new one. For more information, see [SCIM token creation fails](https://docs.cloud.google.com/iam/docs/troubleshooting-workforce-identity-federation#scim-token-creation-fails) .

    ```
    gcloud iam workforce-pools providers scim-tenants tokens create SCIM_TOKEN_ID \
        --workforce-pool="WORKFORCE_POOL_ID" \
        --provider="PROVIDER_ID" \
        --scim-tenant="SCIM_TENANT_ID" \
        --location="global"
    ```

    Replace the following:

    - `SCIM_TOKEN_ID` : an ID for the new SCIM token.
    - `WORKFORCE_POOL_ID` : the ID of the workforce identity pool.
    - `PROVIDER_ID` : the ID of the workforce identity pool provider.
    - `SCIM_TENANT_ID` : the ID of the SCIM tenant.

3.  Update the secret token in your IdP configuration.

### Workload Identity Federation token exchange failure

This error occurs when Microsoft Entra ID fails to exchange an OAuth token for a short-lived Google Cloud access token during SCIM connection testing or provisioning and reports the following error:

`An error occurred when attaining an access token from the third-party`

Common causes include the following:

- The **Audience** field in the **Admin credentials** section in Microsoft Entra ID doesn't match the `workloadIdentityFederationConfig.audience` value of the SCIM tenant.
- The SCIM tenant's `issuerUri` ( `--workload-identity-federation-issuer-uri` ) or `clientId` ( `--workload-identity-federation-client-id` ) doesn't match the **Token Issuer ( `iss` claim)** or **Audience ( `aud` claim)** value in the **Configure trust in the target application** section in Microsoft Entra ID.
- The **Service account email** field in Microsoft Entra ID doesn't match the `serviceAgent` email address of the SCIM tenant, or the **OAuth token endpoint** field isn't set to `https://sts.googleapis.com/v1/token` .
- Workload Identity Federation was disabled on the SCIM tenant.

To resolve this issue, do the following:

1.  Inspect your SCIM tenant configuration in Google Cloud:

    ```
    gcloud iam workforce-pools providers scim-tenants describe SCIM_TENANT_ID \
        --workforce-pool="WORKFORCE_POOL_ID" \
        --provider="PROVIDER_ID" \
        --location="global"
    ```

    Replace the following:

    - `SCIM_TENANT_ID` : the ID of the SCIM tenant.
    - `WORKFORCE_POOL_ID` : the ID of the workforce identity pool.
    - `PROVIDER_ID` : the ID of the workforce identity pool provider.

2.  In the output, verify that `workloadIdentityFederationConfig.issuerUri` matches the **Token Issuer ( `iss` claim)** value and `workloadIdentityFederationConfig.clientId` matches the **Audience ( `aud` claim)** value in the **Configure trust in the target application** section in Microsoft Entra ID. If either value is incorrect, then update the SCIM tenant:

    ```
    gcloud iam workforce-pools providers scim-tenants update SCIM_TENANT_ID \
        --workforce-pool="WORKFORCE_POOL_ID" \
        --provider="PROVIDER_ID" \
        --workload-identity-federation-issuer-uri="ISSUER_URI" \
        --workload-identity-federation-client-id="AUDIENCE_CLAIM" \
        --location="global"
    ```

    Replace the following:

    - `ISSUER_URI` : the **Token Issuer ( `iss` claim)** value from Microsoft Entra ID—for example, `https://login.microsoftonline.com/ `` ENTRA_TENANT_ID `` /v2.0` .
    - `AUDIENCE_CLAIM` : the **Audience ( `aud` claim)** value from Microsoft Entra ID.

3.  In Microsoft Entra ID, open your enterprise application, go to **Provisioning** \> **Admin credentials** , and verify that the fields match the SCIM tenant output:

    - **Application API URL** : the `baseUri` value, which has the following format: `https://iamscim.googleapis.com/v1alpha1/tenants/ `` SCIM_TENANT_UID`
    - **OAuth token endpoint** : `https://sts.googleapis.com/v1/token`
    - **Audience** : the `workloadIdentityFederationConfig.audience` value, which has the following format: `//iam.googleapis.com/projects/ `` PROJECT_NUMBER `` /locations/global/workloadIdentityPools/scim-pool- `` SCIM_TENANT_UID `` /providers/scim-provider- `` SCIM_TENANT_UID`
    - **Service account email** : the `serviceAgent` email address, which has the following format: `o- `` ORGANIZATION_ID `` - `` SCIM_TENANT_UID `` @gcp-sa-iamscim.iam.gserviceaccount.com`

### SCIM tenant Workload Identity Federation configuration fails (HTTP 400)

When you create or update a SCIM tenant with Workload Identity Federation settings, the request might fail with an HTTP `400 Bad Request` and `INVALID_ARGUMENT` error:

| Error message                                                                                                                      | Cause                                                                                                                                                                                                                         | Resolution                                                                                                                                                                                                                                                             |
|------------------------------------------------------------------------------------------------------------------------------------|-------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------|------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------|
| `Missing Workload Identity Federation issuer URI.` or `Missing Workload Identity Federation client ID.`                            | You enabled Workload Identity Federation on a new or existing SCIM tenant and specified only one of `--workload-identity-federation-issuer-uri` ( `issuerUri` ) or `--workload-identity-federation-client-id` ( `clientId` ). | Provide both `--workload-identity-federation-issuer-uri` and `--workload-identity-federation-client-id` when you enable Workload Identity Federation on a SCIM tenant. You can update a single field only after you enable Workload Identity Federation on the tenant. |
| `Invalid Workload Identity Federation issuer URI.` or `Invalid Workload Identity Federation issuer URI. The scheme must be https.` | The `issuerUri` value isn't a valid absolute URI or doesn't use the `https://` scheme.                                                                                                                                        | Specify a valid `https://` issuer URI matching the **Token Issuer ( `iss` claim)** value in Microsoft Entra ID—for example, `https://login.microsoftonline.com/ `` ENTRA_TENANT_ID `` /v2.0` .                                                                         |
| `The maximum length of a Workload Identity Federation client ID is 256 characters.`                                                | The `clientId` value exceeds 256 characters.                                                                                                                                                                                  | Verify that you entered a valid **Audience ( `aud` claim)** value from the **Configure trust in the target application** section in Microsoft Entra ID. This value is a 36-character UUID, and the field supports up to 256 characters.                                |

### Rate limit exceeded (HTTP 429 Too Many Requests)

This error occurs when IdP request rates exceed the SCIM tenant quota. By default, write and read requests are limited to 3,000 requests per SCIM tenant per organization per minute, which is equivalent to 50 queries per second (QPS). For more information, see [Quotas and limits](https://docs.cloud.google.com/iam/quotas#quotas) .

To resolve this issue, do the following:

1.  Check that your IdP synchronization request rate is within quota limits.
2.  In the Google Cloud console, go to **IAM & Admin** \> **Quotas** and filter for `iamscim.googleapis.com` to monitor quota usage.
3.  If you need higher throughput, request a quota increase in the Google Cloud console.

### SCIM tenant creation fails

This error occurs when the `gcloud iam workforce-pools providers scim-tenants create` command fails.

Common causes include the following:

- A SCIM tenant already exists in the workforce identity pool. Each workforce identity pool supports only one SCIM tenant.
- A recently deleted SCIM tenant is still in its 30-day soft-delete period.
- You don't have the IAM Workforce Pool Admin ( `roles/iam.workforcePoolAdmin` ) role.
- The `--claim-mapping` flag contains unsupported Common Expression Language (CEL) expressions.

To resolve this issue, do the following:

1.  Verify that you have the IAM Workforce Pool Admin ( `roles/iam.workforcePoolAdmin` ) role.

2.  List existing SCIM tenants to check if a tenant already exists:

    ```
    gcloud iam workforce-pools providers scim-tenants list \
        --workforce-pool="WORKFORCE_POOL_ID" \
        --provider="PROVIDER_ID" \
        --location="global"
    ```

    Replace the following:

    - `WORKFORCE_POOL_ID` : the ID of the workforce identity pool.
    - `PROVIDER_ID` : the ID of the workforce identity pool provider.

3.  If a previously deleted tenant is soft-deleted, then permanently delete it by using the `--hard-delete` flag:

    ```
    gcloud iam workforce-pools providers scim-tenants delete SCIM_TENANT_ID \
        --workforce-pool="WORKFORCE_POOL_ID" \
        --provider="PROVIDER_ID" \
        --location="global" \
        --hard-delete
    ```

    Replace `SCIM_TENANT_ID` with the ID of the SCIM tenant.

4.  Ensure that `--claim-mapping` uses only supported CEL expressions. For more information, see [Claim mapping](https://docs.cloud.google.com/iam/docs/workforce-identity-federation-scim#mapping-examples) .

### SCIM token creation fails

This error occurs when the `gcloud iam workforce-pools providers scim-tenants tokens create` command fails.

Common causes include the following:

- The SCIM tenant already has the maximum of two SCIM tokens.
- You don't have the IAM Workforce Pool Admin ( `roles/iam.workforcePoolAdmin` ) role.

To resolve this issue, do the following:

1.  Verify that you have the IAM Workforce Pool Admin ( `roles/iam.workforcePoolAdmin` ) role.

2.  List existing SCIM tokens to check if the limit of two tokens has been reached:

    ```
    gcloud iam workforce-pools providers scim-tenants tokens list \
        --workforce-pool="WORKFORCE_POOL_ID" \
        --provider="PROVIDER_ID" \
        --scim-tenant="SCIM_TENANT_ID" \
        --location="global"
    ```

    Replace the following:

    - `WORKFORCE_POOL_ID` : the ID of the workforce identity pool.
    - `PROVIDER_ID` : the ID of the workforce identity pool provider.
    - `SCIM_TENANT_ID` : the ID of the SCIM tenant.

3.  If the SCIM tenant already has two tokens, delete an unused or invalid token:

    ```
    gcloud iam workforce-pools providers scim-tenants tokens delete SCIM_TOKEN_ID \
        --workforce-pool="WORKFORCE_POOL_ID" \
        --provider="PROVIDER_ID" \
        --scim-tenant="SCIM_TENANT_ID" \
        --location="global"
    ```

    Replace `SCIM_TOKEN_ID` with the ID of the SCIM token to delete.

4.  After deleting the token, retry creating the new SCIM token.

### Duplicate attribute mapping conflict (HTTP 409 Conflict)

This error occurs when identity provider (IdP) logs report an `HTTP 409 Conflict` during synchronization because the IdP sends duplicate values for `google.subject` or `google.group` , or non-unique `userName` or `displayName` values.

To resolve this issue, do the following:

1.  In your IdP administrator console, verify that attributes mapped to `google.subject` and `google.group` produce non-overlapping values.
2.  Ensure that every user has a unique `userName` and every group has a unique `displayName` .

### Microsoft Entra ID PATCH requests fail

This error occurs when user updates or PATCH requests from Microsoft Entra ID fail because the **Tenant URL** is missing the `?aadOptscim062020` query parameter, which is required for RFC-compliant PATCH requests.

To resolve this issue, do the following:

1.  In Microsoft Entra ID, go to your enterprise application and select **Provisioning** \> **Manage provisioning** \> **Admin Credentials** .

2.  In the **Tenant URL** field, append `?aadOptscim062020` to the base URI:

    ```
    https://iamscim.googleapis.com/v1alpha1/tenants/SCIM_TENANT_UID?aadOptscim062020
    ```

    Replace `SCIM_TENANT_UID` with the unique ID of your SCIM tenant.

3.  Click **Test Connection** , and then save the configuration.

### User or group-based access or sharing not working

This issue occurs when synchronized users can't access Google Cloud resources, or when sharing notebooks in Gemini Notebook for business or agents in the Gemini Enterprise app fails.

Common causes include the following:

- Silent synchronization failures or delays from the IdP.
- Inconsistent claim mappings between the provider ( `--attribute-mapping` ) and the SCIM tenant ( `--claim-mapping` ).
- Changes in the IdP to attributes mapped to `google.subject` or `google.group` . Google Cloud expects values mapped to these attributes to be immutable.
- SCIM usage ( `--scim-usage=enabled-for-users-groups` or `--scim-usage=enabled-for-groups` ) isn't enabled on the workforce pool provider that owns the SCIM tenant.

To resolve this issue, do the following:

1.  **Verify synchronization and membership** : Confirm that users, groups, and group memberships synced successfully to Google Cloud:

    - **Verify user sync** :

      ```
      curl -G -H "Authorization: Bearer SCIM_TOKEN" \
        "https://iamscim.googleapis.com/v1alpha1/tenants/SCIM_TENANT_UID/Users" \
        --data-urlencode 'filter=userName eq "USER_NAME"'
      ```

    - **Verify group sync** :

      ```
      curl -G -H "Authorization: Bearer SCIM_TOKEN" \
        "https://iamscim.googleapis.com/v1alpha1/tenants/SCIM_TENANT_UID/Groups" \
        --data-urlencode 'filter=displayName eq "GROUP_NAME"'
      ```

    - **Verify group membership** : Confirm that a user is a member of a group:

      ```
      curl -G -H "Authorization: Bearer SCIM_TOKEN" \
        "https://iamscim.googleapis.com/v1alpha1/tenants/SCIM_TENANT_UID/Groups" \
        --data-urlencode 'filter=id eq "GROUP_ID" and members eq "USER_ID"'
      ```

      If the user is a member of the group, the response returns `totalResults: 1` . If the user is not a member, the response returns `totalResults: 0` .

    Replace the following:

    - `SCIM_TOKEN` : your SCIM secret token.
    - `SCIM_TENANT_UID` : the unique ID of your SCIM tenant.
    - `USER_NAME` : the username of the synchronized user.
    - `GROUP_NAME` : the display name of the synchronized group.
    - `GROUP_ID` : the SCIM ID of the synchronized group, returned in the `id` field of the group query response.
    - `USER_ID` : the SCIM ID of the synchronized user, returned in the `id` field of the user query response.

2.  **Check claim mappings** : Ensure that the attribute mapped to `google.subject` in the provider (for example, `google.subject=assertion.email.lowerAscii()` ) matches the identity mapped in the SCIM tenant (for example, `google.subject=user.emails[0].value.lowerAscii()` ). Because claim mappings are immutable, if mappings are inconsistent, you must [hard-delete the SCIM tenant](https://docs.cloud.google.com/iam/docs/workforce-identity-federation-scim#considerations) and recreate it with the correct mapping.

3.  **Ensure identifier immutability** : Verify that the IdP attributes mapped to `google.subject` and `google.group` haven't changed. Google Cloud treats values mapped to these attributes as [immutable identifiers](https://docs.cloud.google.com/iam/docs/workforce-identity-federation-scim#behavior-limitations) . If an attribute value changed in your IdP, revert the change in your IdP, or permanently delete the affected user or group from your IdP and recreate it with the new value so that the identifier matches what Google Cloud expects.

4.  **Verify SCIM usage on the provider** : Check the `scimUsage` field on the workforce pool provider that owns the SCIM tenant:

    ```
    gcloud iam workforce-pools providers describe PROVIDER_ID \
        --workforce-pool="WORKFORCE_POOL_ID" \
        --location="global"
    ```

    Replace the following:

    - `PROVIDER_ID` : the ID of the workforce identity pool provider.
    - `WORKFORCE_POOL_ID` : the ID of the workforce identity pool.

    In the output, confirm that `scimUsage` is set to `ENABLED_FOR_USERS_GROUPS` (recommended) or `ENABLED_FOR_GROUPS` . If `scimUsage` is omitted or set to `SCIM_USAGE_UNSPECIFIED` , SCIM-synced user and group claims aren't evaluated for IAM access checks.

5.  **Enable SCIM usage on the provider** : If SCIM usage isn't enabled, run the update command for your provider type. We recommend that you use `enabled-for-users-groups` . For more information about SCIM usage modes, see [SCIM provisioning considerations](https://docs.cloud.google.com/iam/docs/workforce-identity-federation-scim#considerations) .

    ### OIDC

    ```
    gcloud iam workforce-pools providers update-oidc PROVIDER_ID \
        --workforce-pool="WORKFORCE_POOL_ID" \
        --location="global" \
        --scim-usage="enabled-for-users-groups"
    ```

    ### SAML

    ```
    gcloud iam workforce-pools providers update-saml PROVIDER_ID \
        --workforce-pool="WORKFORCE_POOL_ID" \
        --location="global" \
        --scim-usage="enabled-for-users-groups"
    ```

### Changes made in the IdP are delayed or not reflecting

This issue occurs when IdP updates to users, group memberships, or deletions don't immediately appear in Google Cloud.

Because SCIM is push-based, updates depend on your IdP sync schedule. For example, Microsoft Entra ID synchronizes approximately every 40 minutes.

To resolve this issue, do the following:

1.  Wait for the next scheduled sync cycle from your IdP.
2.  To apply changes immediately, trigger an on-demand sync in your IdP administrator console.

### User provisioning fails due to email format

This error occurs when specific users fail to sync to Google Cloud, and your identity provider (IdP) logs report an HTTP `400 Bad Request` with an `invalidValue` SCIM error.

Google Cloud SCIM requires exactly one work email per user. Provisioning fails if the IdP sends multiple emails or the email is not of type `work` .

To resolve this issue, configure your IdP attribute mapping to send only the primary work email.

### Group updates fail (HTTP PUT not supported)

This error occurs when group updates fail because the client uses HTTP `PUT` , which isn't supported. The Google Cloud SCIM API supports only HTTP `PATCH` for group updates.

To resolve this issue, configure your IdP or custom client to use HTTP `PATCH` for group updates.

### Provider update fails with mutually exclusive configurations

This error occurs when provider creation or update fails with one of the following messages:

- `Select one of scim_usage - ENABLED_FOR_USERS_GROUPS or extra_attributes_oauth2_client, but not both.`
- `Select one of scim_usage or extended_attributes_oauth2_client, but not both.`

Setting `--scim-usage=enabled-for-users-groups` is mutually exclusive with Extra Attributes ( `extra_attributes_oauth2_client` ) and Extended Attributes ( `extended_attributes_oauth2_client` ).

To resolve this issue, remove the conflicting Extra or Extended Attributes configuration from the provider, or change the `--scim-usage` setting.

## Cloud OAuth API token exchange errors

When a token exchange request fails, the Cloud OAuth API returns an HTTP `400 Bad Request` or `401 Unauthorized` status with an OAuth 2.0 error JSON response (RFC 6749). The `error` field indicates one of the following error codes:

| Error code               | Description                                                                                                                                                                           | Remediation                                                                                                                                                                                                          |
|--------------------------|---------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------|----------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------|
| `invalid_request`        | The request is missing a required parameter, includes an invalid parameter value, includes a parameter more than once, or is otherwise malformed.                                     | Verify that all required URL-encoded parameters ( `grant_type` , `code` or `refresh_token` , `redirect_uri` ) are provided.                                                                                          |
| `invalid_client`         | Client authentication failed.                                                                                                                                                         | Verify that your registered OAuth `client_id` and `client_secret` match, that the OAuth client is enabled for your workforce identity pool, and that your `Authorization: Basic` header is Base64-encoded correctly. |
| `invalid_grant`          | The provided authorization code or refresh token is invalid, expired, revoked, does not match the redirection URI used in the authorization request, or was issued to another client. | Ensure the code or token has not expired or been exchanged previously.                                                                                                                                               |
| `unauthorized_client`    | The authenticated OAuth client is not authorized to use the requested `grant_type` .                                                                                                  | Verify that your OAuth client registration allows authorization code or refresh token grants.                                                                                                                        |
| `unsupported_grant_type` | The authorization grant type is not supported by the authorization server.                                                                                                            | Set `grant_type` to `authorization_code` or `refresh_token` .                                                                                                                                                        |
| `invalid_scope`          | The requested scope is invalid, unknown, malformed, or exceeds the scopes granted by the resource owner.                                                                              | Verify that the requested scopes match those configured on the OAuth client and are valid for your application.                                                                                                      |
| `resource_exhausted`     | The request exceeded the Cloud OAuth API token exchange quota.                                                                                                                        | Check your API usage in the Google Cloud console or request a quota increase.                                                                                                                                        |

## Cloud OAuth user info and groups errors

When a request to the `/userinfo` or `/groups` endpoint fails, the Cloud OAuth API returns an HTTP `400 Bad Request` , `401 Unauthorized` , or `403 Forbidden` status with an OAuth 2.0 Bearer token error response (RFC 6750 / OpenID Connect Core). The `error` field indicates one of the following error codes:

| Error code           | HTTP status                             | Description                                                                                                                                                  | Remediation                                                                                                         |
|----------------------|-----------------------------------------|--------------------------------------------------------------------------------------------------------------------------------------------------------------|---------------------------------------------------------------------------------------------------------------------|
| `invalid_request`    | `400 Bad Request` or `401 Unauthorized` | The request is missing the required `Authorization` header or the header is malformed (for example, it does not start with `Bearer` ).                       | Verify that the `Authorization: Bearer `` ACCESS_TOKEN` header is formatted correctly.                              |
| `invalid_token`      | `401 Unauthorized`                      | The provided access token is invalid, expired, or revoked.                                                                                                   | Refresh the access token using the `refresh_token` grant or repeat the authorization code flow.                     |
| `insufficient_scope` | `403 Forbidden`                         | The access token lacks the required `openid` scope, or the token's tenant does not match the organization specified in the organization-scoped endpoint URL. | Verify that the token was requested with the required `openid` scope and that you are calling the correct endpoint. |

## Extended session length and background attribute refresh errors

This section describes how to troubleshoot issues with [extended session length](https://docs.cloud.google.com/access-context-manager/docs/extended-session-length-for-workforce-identity-federation) and background attribute refresh in Workforce Identity Federation. For sample log entries, see [Logs for extended session length and background attribute refresh](https://docs.cloud.google.com/iam/docs/audit-logging/examples-workforce-identity#extended-session-length-logs) .

### Extended session length isn't applied

If user sessions for Looker (Google Cloud core) or the Gemini Enterprise mobile app still expire after the workforce identity pool's default `sessionDuration` value (1 to 12 hours) instead of the configured extended session length (up to 90 days), do the following:

1.  **Check the `OauthSignIn` audit log** : If [Data Access audit logs](https://docs.cloud.google.com/iam/docs/audit-logging#enabling_audit_logging) aren't already enabled for Security Token Service ( `sts.googleapis.com` ), enable them and start a new user session to generate an audit log entry. Then, run the following query in the Logs Explorer at the organization level:

    ```
    log_id("cloudaudit.googleapis.com/data_access")
    protoPayload.serviceName="sts.googleapis.com"
    protoPayload.methodName="google.identity.sts.SecurityTokenService.OauthSignIn"
    protoPayload.metadata.extendedSessionNotProvidedReason:*
    ```

    If the `protoPayload.metadata.extendedSessionNotProvidedReason` field appears in the log entry, then the Access Context Manager `GcpUserAccessBinding` policy matched the sign-in request, but the session reverted to the workforce identity pool's default `sessionDuration` value. The following table lists the `extendedSessionNotProvidedReason` messages, causes, and resolutions:

    <table>
    <colgroup>
    <col style="width: 33%" />
    <col style="width: 33%" />
    <col style="width: 33%" />
    </colgroup>
    <thead>
    <tr class="header">
    <th><code>extendedSessionNotProvidedReason</code> message</th>
    <th>Cause</th>
    <th>Resolution</th>
    </tr>
    </thead>
    <tbody>
    <tr class="odd">
    <td><code>Google Cloud didn't apply the extended session length policy because the workforce identity pool provider has the 'extendedAttributesOauth2Client' field configured for extended group memberships. Remove the extended attributes configuration from the provider. For more information, see https://cloud.google.com/access-context-manager/docs/extended-session-length-for-workforce-identity-federation.</code></td>
    <td>Extended attributes (the <code>extendedAttributesOauth2Client</code> field) are configured on the workforce identity pool provider. Extended attributes are mutually exclusive with extended session length.</td>
    <td>Remove the extended attributes configuration from the provider by using the <code>--clear-extended-attributes-config</code> flag, and then configure <a href="https://docs.cloud.google.com/iam/docs/workforce-identity-federation-scim">SCIM provisioning</a> for both users and groups by using the <code>--scim-usage=enabled-for-users-groups</code> flag.</td>
    </tr>
    <tr class="even">
    <td><code>Google Cloud didn't apply the extended session length policy because the workforce identity pool provider has the 'scimUsage' field set to 'ENABLED_FOR_GROUPS' (groups only). Set the 'scimUsage' field to 'ENABLED_FOR_USERS_GROUPS' and configure SCIM provisioning for both users and groups. For more information, see https://cloud.google.com/access-context-manager/docs/extended-session-length-for-workforce-identity-federation.</code></td>
    <td>The workforce identity pool provider is configured with the <code>--scim-usage=enabled-for-groups</code> flag, which doesn't synchronize user attributes for extended sessions.</td>
    <td>Update the SCIM configuration on the workforce identity pool provider to use the <code>--scim-usage=enabled-for-users-groups</code> flag, and configure SCIM provisioning for both users and groups.</td>
    </tr>
    <tr class="odd">
    <td><code>Google Cloud didn't apply the extended session length policy because the SAML workforce identity pool provider doesn't have SCIM provisioning enabled for users and groups. Configure SCIM provisioning for both users and groups and set the 'scimUsage' field to 'ENABLED_FOR_USERS_GROUPS' on the provider. For more information, see https://cloud.google.com/access-context-manager/docs/extended-session-length-for-workforce-identity-federation.</code></td>
    <td>SAML workforce identity pool providers require SCIM provisioning for users and groups to refresh attributes in the background during an extended session.</td>
    <td>Configure <a href="https://docs.cloud.google.com/iam/docs/workforce-identity-federation-scim">SCIM provisioning</a> on the workforce identity pool provider by using the <code>--scim-usage=enabled-for-users-groups</code> flag.</td>
    </tr>
    <tr class="even">
    <td><code>Google Cloud didn't apply the extended session length policy because the OIDC workforce identity pool provider uses the implicit flow ('ID_TOKEN' response type) without SCIM provisioning. Configure the authorization code flow ('CODE' response type) with the 'offline_access' scope or enable SCIM provisioning for both users and groups. For more information, see https://cloud.google.com/access-context-manager/docs/extended-session-length-for-workforce-identity-federation.</code></td>
    <td>OIDC workforce identity pool providers that use the implicit flow (the <code>--web-sso-response-type=id-token</code> flag) without SCIM can't obtain OAuth 2.0 refresh tokens from the IdP.</td>
    <td>Configure the authorization code flow on the OIDC workforce identity pool provider by using the <code>--web-sso-response-type=code</code> , <code>--client-secret-value</code> , and <code>--web-sso-additional-scopes="offline_access"</code> flags, or enable SCIM provisioning by using the <code>--scim-usage=enabled-for-users-groups</code> flag.</td>
    </tr>
    <tr class="odd">
    <td><code>Google Cloud didn't apply the extended session length policy because the external identity provider didn't return an OAuth refresh token. Add the 'offline_access' scope to the workforce identity pool provider's 'additionalScopes' field and enable offline access in the external identity provider. For more information, see https://cloud.google.com/access-context-manager/docs/extended-session-length-for-workforce-identity-federation.</code></td>
    <td>The OIDC workforce identity pool provider uses the authorization code flow without SCIM, but the IdP didn't return an OAuth 2.0 refresh token during sign-in.</td>
    <td><ol>
    <li>Add the <code>--web-sso-additional-scopes="offline_access"</code> flag to your workforce identity pool provider configuration.</li>
    <li>In your IdP, such as Okta or Microsoft Entra ID, enable the refresh token grant type and the <code>offline_access</code> scope on the OIDC application.</li>
    </ol></td>
    </tr>
    </tbody>
    </table>

2.  **Check the `ExchangeOauthToken` or `ExchangeToken` audit log and access binding scope** : To view log entries for the `cloudoauth.googleapis.com` service, check whether [Data Access audit logs](https://docs.cloud.google.com/iam/docs/audit-logging#enabling_audit_logging) are enabled for the Cloud OAuth API. If the logs aren't enabled, then enable them and start a new user session or repeat the token exchange to generate an audit log entry. Next, inspect the `protoPayload.metadata.refresh_token_expire_time` field in the Data Access audit log entry for the `ExchangeOauthToken` method on `sts.googleapis.com` or the `CloudOAuthService.ExchangeToken` method on `cloudoauth.googleapis.com` :

    - If the `refresh_token_expire_time` timestamp matches the configured `sessionLength` duration (up to 90 days), then Google Cloud granted the extended session. Individual OAuth 2.0 access tokens remain valid for 1 hour and are refreshed by using the long-lived refresh token.
    - If the `extendedSessionNotProvidedReason` field doesn't appear in the `OauthSignIn` audit log entry and the `refresh_token_expire_time` field shows only the workforce identity pool's default `sessionDuration` value, then the Access Context Manager `GcpUserAccessBinding` policy didn't match the sign-in request. Verify the following settings in your access binding:
      - **Organization principal** : Confirm that the binding targets `principalSet://cloudresourcemanager.googleapis.com/organizations/ `` ORG_ID `` /type/WorkforcePool` and sets the `scopedAccessSettings.activeSettings.sessionSettings.sessionLengthEnabled` field to `true` .
      - **Looker (Google Cloud core)** : Confirm that the `scopedAccessSettings` list targets `projects/ `` PROJECT_NUMBER` by using the project number, not the project ID.
      - **Gemini Enterprise mobile app** : Confirm that the `scopedAccessSettings` list targets the exact application display names `"Gemini Enterprise mobile Android"` and `"Gemini Enterprise mobile IOS"` (with uppercase `IOS` ).

### Users with extended sessions are signed out after 24 hours

If users with extended sessions are signed out after 24 hours, then the sign-out usually occurs because Workforce Identity Federation can't refresh their attributes. To maintain security throughout an extended session, Workforce Identity Federation periodically refreshes user attributes and group memberships from your IdP in the background. If Workforce Identity Federation can't refresh a user's attributes within 24 hours, then Workforce Identity Federation ends the extended session. Subsequent refresh token requests then fail with a `400 Bad Request` HTTP status code and the `invalid_grant` error code.

The method that Workforce Identity Federation uses to refresh attributes and the steps to troubleshoot a refresh failure depend on the configuration of your workforce identity pool provider. Check which of the following supported configurations your provider uses, and then follow the troubleshooting steps in the corresponding section:

- **OIDC with the `offline_access` scope** : An OIDC provider that is configured with the authorization code flow ( `--web-sso-response-type=code` flag) and the `offline_access` scope ( `--web-sso-additional-scopes="offline_access"` flag). To troubleshoot refresh failures for this configuration, see [OIDC providers that use the `offline_access` scope](https://docs.cloud.google.com/iam/docs/troubleshooting-workforce-identity-federation#extended-session-refresh-oidc) .
- **SCIM provisioning** : An OIDC or SAML provider that is configured with [SCIM provisioning](https://docs.cloud.google.com/iam/docs/workforce-identity-federation-scim) for both users and groups ( `--scim-usage=enabled-for-users-groups` flag). To troubleshoot refresh failures for this configuration, see [OIDC or SAML providers that use SCIM provisioning](https://docs.cloud.google.com/iam/docs/troubleshooting-workforce-identity-federation#extended-session-refresh-scim) .

If your workforce identity pool provider doesn't use either of these configurations, then Google Cloud can't refresh attributes in the background or grant extended sessions. For example, on an OIDC provider, you must configure either the `offline_access` scope with the authorization code flow or SCIM provisioning for both users and groups. To update your provider configuration, see [Extended session length isn't applied](https://docs.cloud.google.com/iam/docs/troubleshooting-workforce-identity-federation#extended-session-not-applied) .

If a session is denied because its configured `sessionLength` duration expired, then Context-Aware Access writes an audit log entry for the policy denial with `protoPayload.serviceName="contextawareaccess.googleapis.com"` to the `organizations/ `` ORG_ID `` /logs/cloudaudit.googleapis.com%2Fpolicy` log. You can inspect the `protoPayload.metadata.sessionPolicy.scope` , `sessionPolicy.project` , `sessionPolicy.sessionLength` , and `sessionPolicy.lastSignInTime` fields to verify which `GcpUserAccessBinding` policy applied and when the session started.

#### OIDC providers that use the `offline_access` scope

To inspect background attribute refresh failures for OIDC workforce identity pool providers that use the `offline_access` scope, run the following query in the Logs Explorer at the organization level:

```
resource.type="iam.googleapis.com/WorkforcePoolProvider"
log_id("iam.googleapis.com/workforce_pool_attribute_sync")
resource.labels.pool_id="WORKFORCE_POOL_ID"
resource.labels.provider_id="PROVIDER_ID"
severity=ERROR
```

Replace the following:

- `WORKFORCE_POOL_ID` : the ID of the workforce identity pool.
- `PROVIDER_ID` : the ID of the workforce identity pool provider.

To filter for a specific user, append `jsonPayload.subject=" `` SUBJECT `` "` to the query, where `SUBJECT` is the user's mapped `google.subject` identifier.

Inspect the `jsonPayload.failureReason` and `jsonPayload.message` fields in the returned `WorkforcePoolAttributeSyncEventLog` entry. The following table lists each failure reason, the logged message, and how to resolve the issue:

<table>
<colgroup>
<col style="width: 33%" />
<col style="width: 33%" />
<col style="width: 33%" />
</colgroup>
<thead>
<tr class="header">
<th><code>jsonPayload.failureReason</code> value</th>
<th>Logged <code>jsonPayload.message</code> value</th>
<th>Resolution</th>
</tr>
</thead>
<tbody>
<tr class="odd">
<td><code>IDP_REFRESH_TOKEN_EXHAUSTED_OR_EXPIRED</code></td>
<td><code>Workforce Identity Federation couldn't refresh user attributes because the OAuth refresh token from the external identity provider expired or was revoked. Ask the user to sign in again to establish a new session. For more information, see https://cloud.google.com/iam/docs/configuring-workforce-identity-federation.</code></td>
<td>Ask the user to sign in again. To prevent premature expiration, do the following:
<ul>
<li>Configure your IdP's OAuth 2.0 refresh token lifetime to be greater than or equal to the Google Cloud <code>sessionLength</code> duration (up to 90 days).</li>
<li>Check your IdP's non-interactive sign-in logs to verify that Conditional Access, Intune app protection, or device compliance policies aren't blocking backend token refreshes. For more information, see <a href="https://docs.cloud.google.com/iam/docs/troubleshooting-workforce-identity-federation#extended-session-conditional-access">IdP Conditional Access or app protection policies block background refresh</a> .</li>
</ul></td>
</tr>
<tr class="even">
<td><code>IDP_CONNECTION_ERROR</code></td>
<td><p><strong>Missing or expired refresh token:</strong> <code>Workforce Identity Federation couldn't refresh user attributes because the OAuth refresh token from the external identity provider expired or was revoked. Check that the 'offline_access' scope is included in the workforce identity pool provider's 'additionalScopes' field, offline access is enabled in the external identity provider and ask the user to sign in again. For more information, see https://cloud.google.com/iam/docs/configuring-workforce-identity-federation.</code></p>
<p><strong>Unreachable endpoint or invalid response:</strong> <code>Workforce Identity Federation couldn't refresh user attributes because the external identity provider couldn't be reached or returned an invalid response during token verification. Check the 'issuerUri' field in the workforce identity pool provider's 'oidc' configuration. Check that the external identity provider's OIDC discovery document, JSON Web Key Set (JWKS) endpoint, and token endpoint are reachable and return valid responses. For more information, see https://cloud.google.com/iam/docs/configuring-workforce-identity-federation.</code></p></td>
<td>Verify that the <code>offline_access</code> scope is configured on both the workforce identity pool provider and the IdP. If the scope is configured, then check the following based on how often the error occurs:
<ul>
<li><strong>Intermittent errors</strong> : Check your IdP's availability, OIDC discovery and JSON Web Key Set (JWKS) endpoints, and token endpoint rate limits.</li>
<li><strong>Consistent errors on specific platforms</strong> : If the error affects only certain platforms, such as iOS or Android, then check whether your IdP returns a Conditional Access <code>claims</code> challenge during token refresh. For more information, see <a href="https://docs.cloud.google.com/iam/docs/troubleshooting-workforce-identity-federation#extended-session-conditional-access">IdP Conditional Access or app protection policies block background refresh</a> .</li>
</ul></td>
</tr>
<tr class="odd">
<td><code>MISCONFIGURATION_ERROR</code></td>
<td><code>Workforce Identity Federation couldn't refresh user attributes because the OAuth token exchange with the external identity provider failed due to an invalid client configuration. Check the 'issuerUri', 'clientId', and 'clientSecret' fields in the workforce identity pool provider's 'oidc' configuration and the client configuration in the external identity provider. For more information, see https://cloud.google.com/iam/docs/configuring-workforce-identity-federation.</code></td>
<td>Verify the <code>issuerUri</code> , <code>clientId</code> , and <code>clientSecret</code> fields on the workforce identity pool provider. If the OIDC client secret expired or was rotated in your IdP, update the provider by running the <code>gcloud iam workforce-pools providers update-oidc</code> command.</td>
</tr>
<tr class="even">
<td><code>ATTRIBUTE_MAPPING_ERROR</code></td>
<td><p><strong>Mapping or condition failure:</strong> <code>Workforce Identity Federation couldn't refresh user attributes because the attributes returned by the external identity provider couldn't be mapped using the workforce identity pool provider's configuration. Check the Common Expression Language (CEL) expressions in the 'attributeMapping' and 'attributeCondition' fields on the workforce identity pool provider, and configure the external identity provider to return all required claims. For more information, see https://cloud.google.com/iam/docs/configuring-workforce-identity-federation.</code></p>
<p><strong>Subject mismatch:</strong> <code>Workforce Identity Federation couldn't refresh user attributes because the mapped 'google.subject' attribute doesn't match the subject from the user's initial sign-in. Check the 'google.subject' mapping in the 'attributeMapping' field on the workforce identity pool provider and check that the user's subject identifier in the external identity provider hasn't changed. For more information, see https://cloud.google.com/iam/docs/configuring-workforce-identity-federation.</code></p></td>
<td>Check your provider's <code>attributeMapping</code> and <code>attributeCondition</code> CEL expressions, and confirm that the user's <code>google.subject</code> identifier hasn't changed. Some IdPs omit group or profile claims during a <code>refresh_token</code> grant unless you configure the IdP to include those claims in refreshed tokens.</td>
</tr>
<tr class="odd">
<td><code>PROVIDER_NOT_FOUND</code></td>
<td>Not applicable. The <code>message</code> field isn't populated.</td>
<td>Verify that the workforce identity pool and workforce identity pool provider haven't been deleted or disabled.</td>
</tr>
</tbody>
</table>

##### IdP Conditional Access or app protection policies block background refresh

When your OIDC workforce identity pool provider uses the `offline_access` scope, Workforce Identity Federation redeems the IdP OAuth 2.0 refresh token from Google Cloud backend servers rather than from the user's device. Google Cloud backend servers don't have a mobile broker, Primary Refresh Token, or end-user IP address. As a result, IdP Conditional Access policies that require client-side device or application context fail during background refresh, even when initial interactive sign-in on the device succeeds.

Common symptoms include the following:

- Extended sessions work on platforms such as Android or desktop, but users are signed out after 24 hours on platforms such as iOS where a platform-specific Conditional Access policy applies.
- Your IdP's non-interactive sign-in logs show failed refresh token grants for the Workforce Identity Federation OIDC application. For example, Microsoft Entra ID logs might report error `AADSTS53009` with the message `Application needs to enforce Intune protection policies` , or error `AADSTS53000` with the message `Device is not in required device state: compliant` .
- `WorkforcePoolAttributeSyncEventLog` entries report the `IDP_REFRESH_TOKEN_EXHAUSTED_OR_EXPIRED` failure reason, or they report the `IDP_CONNECTION_ERROR` failure reason when the IdP error response includes a Conditional Access `claims` challenge.

To resolve this issue, choose one of the following options:

- **Enable SCIM provisioning** : Configure [SCIM provisioning](https://docs.cloud.google.com/iam/docs/workforce-identity-federation-scim) for both users and groups on the workforce identity pool provider by using the `--scim-usage=enabled-for-users-groups` flag. When SCIM provisioning is enabled, Workforce Identity Federation refreshes attributes from the SCIM tenant without calling the IdP token endpoint. This configuration lets you keep Intune app protection, device compliance, and IP policies in your IdP enforced during sign-in.

- **Adjust IdP Conditional Access scope** : If you don't use SCIM provisioning, then exclude the Workforce Identity Federation OIDC application in your IdP from Conditional Access policies that require client-side context during token refresh. Examples include policies that enforce the **Require app protection policy** or **Require device to be marked as compliant** grant controls, or that limit access by client IP location. Application exclusions apply to the entire Conditional Access policy. To continue enforcing user-level controls such as multi-factor authentication, configure those controls in a separate policy that includes the Workforce Identity Federation OIDC application.

  Excluding the Workforce Identity Federation OIDC application from these policies also disables IdP app protection and device compliance checks during initial sign-in. As a result, users can sign in from browsers or devices that those IdP policies don't manage. If your organization requires IdP app protection or device compliance during sign-in, then use SCIM provisioning instead.

#### OIDC or SAML providers that use SCIM provisioning

When an OIDC or SAML workforce identity pool provider has the `--scim-usage=enabled-for-users-groups` flag set for SCIM provisioning, Workforce Identity Federation refreshes user attributes and group memberships from the SCIM tenant instead of calling the IdP token endpoint. As a result, Workforce Identity Federation doesn't write entries to the `iam.googleapis.com/workforce_pool_attribute_sync` log.

If a user's extended session ends after 24 hours on a SCIM-enabled provider, verify the following:

- **SCIM user status** : Confirm that the user exists and is active ( `active: true` field) in the SCIM tenant. If a user is deactivated or deleted in SCIM, Workforce Identity Federation marks the user as disabled and stops refreshing their attributes.
- **Provider and SCIM tenant configuration** : Confirm that the workforce identity pool provider still has the `--scim-usage=enabled-for-users-groups` flag set and that the linked SCIM tenant hasn't been deleted. Changing the `--scim-usage` flag setting during an active session stops background attribute refresh for existing sessions.
- **Subject identifier and claim mappings** : Confirm that the mapped `google.subject` identifier in the SCIM tenant matches the `google.subject` identifier from the user's initial sign-in. Also confirm that the CEL expressions in the SCIM tenant's `--claim-mapping` flag and the provider's `--attribute-mapping` flag evaluate without errors and stay within attribute size limits.

For steps to query the SCIM tenant and verify claim mappings, see [Sign-in fails when SCIM usage is enabled for users and groups](https://docs.cloud.google.com/iam/docs/troubleshooting-workforce-identity-federation#scim-signin-users-groups-fail) and [User or group-based access or sharing not working](https://docs.cloud.google.com/iam/docs/troubleshooting-workforce-identity-federation#scim-access-not-working) .

### Group membership or attribute changes in the IdP are delayed

When you update a user's attributes or group memberships in your IdP during an active extended session, the delay before those changes take effect in Google Cloud depends on your attribute refresh method and token lifetimes:

- **OIDC background attribute refresh** : Workforce Identity Federation synchronizes attributes every 12 hours ( `43200s` ) by default. On OIDC workforce identity pool providers that use the authorization code flow, you can set the `--attribute-sync-interval` flag ( `attributeSyncInterval` field) to a value between 30 minutes ( `1800s` ) and 12 hours ( `43200s` ):

  ```
  gcloud iam workforce-pools providers update-oidc PROVIDER_ID \
      --workforce-pool="WORKFORCE_POOL_ID" \
      --location="global" \
      --attribute-sync-interval="1800s"
  ```

  Replace the following:

  - `PROVIDER_ID` : the ID of the OIDC workforce identity pool provider.
  - `WORKFORCE_POOL_ID` : the ID of the workforce identity pool.

  To reset the synchronization interval to the 12-hour default, run the `gcloud iam workforce-pools providers update-oidc` command with the `--clear-attribute-sync-interval` flag.

- **SCIM provisioning** : Your IdP synchronizes attributes on its SCIM push schedule, typically every 20 to 40 minutes. The `--attribute-sync-interval` flag doesn't apply to SCIM provisioning.

- **Access token lifetime** : Existing short-lived OAuth 2.0 access tokens remain valid for up to 1 hour after a background attribute synchronization completes.

To verify that OIDC background attribute refreshes succeed, enable [detailed audit logging](https://docs.cloud.google.com/iam/docs/workforce-identity-federation#detailed-audit-logging) on the workforce identity pool provider:

### Google Cloud console

[Edit the provider](https://docs.cloud.google.com/iam/docs/manage-workforce-identity-pools-providers#update-oidc-provider) , turn on the **Enable attribute value audit logging** toggle in the **Detailed logging** section, and then click **Save** .

### gcloud CLI

Run the [`gcloud iam workforce-pools providers update-oidc`](https://docs.cloud.google.com/iam/docs/manage-workforce-identity-pools-providers#update-oidc-provider) command with the `--detailed-audit-logging` flag.

After you enable detailed audit logging, run the following query in the Logs Explorer:

```
log_id("iam.googleapis.com/workforce_pool_attribute_sync")
severity=INFO
jsonPayload.subject="SUBJECT"
```

Replace `SUBJECT` with the user's mapped `google.subject` identifier.

To revoke a user's access without waiting for the next synchronization cycle, run the `gcloud iam workforce-pools subjects revoke-sessions` command. For more information, see [Revoke Workforce Identity Federation user sessions](https://docs.cloud.google.com/iam/docs/workforce-revoke-sessions) .
