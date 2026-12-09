---
name: documents/docs.cloud.google.com/iam/docs/configure-scim-ms-entra
uri: https://docs.cloud.google.com/iam/docs/configure-scim-ms-entra
title: Configure SCIM in Microsoft Entra ID
description: Learn how to configure Microsoft Entra ID as your SCIM identity provider for Workforce Identity Federation to provision and manage users and groups in {{dynamic_data.site_values.cloud_name_short}}.
data_source: docs.cloud.google.com
---

> **Important:** SCIM provisioning applies only to Gemini Enterprise and Looker.

System for Cross-domain Identity Management (SCIM) provisioning with Microsoft Entra ID lets you automatically synchronize users and groups into your workforce identity pool. Automatic provisioning keeps user lifecycle and group membership changes in your external identity provider (IdP) synchronized with your Google Cloud access controls. For supported configurations and requirements, see [SCIM provisioning for Workforce Identity Federation](https://docs.cloud.google.com/iam/docs/workforce-identity-federation-scim) .

## Before you begin

- Each workforce identity pool supports only one SCIM tenant. To configure a SCIM tenant in a pool that already has one, first [hard-delete the existing tenant](https://docs.cloud.google.com/iam/docs/configure-scim-ms-entra#delete-scim-tenant) .
- The `--claim-mapping` flag for a SCIM tenant supports only specific Common Expression Language (CEL) expressions. For supported expressions, see [Claim mapping](https://docs.cloud.google.com/iam/docs/configure-scim-ms-entra#token-scim-mapping) .
- Configure your IdP to provide unique, non-empty values for attributes mapped to `google.subject` and `google.group` . Syncing duplicate values returns an HTTP `409 Conflict` status code, and null or empty values return an HTTP `400 Bad Request` status code.

## Configure a SCIM tenant and token in Google Cloud

You can authenticate SCIM provisioning requests from Microsoft Entra ID to Google Cloud by using either of the following methods:

- **Workload Identity Federation (recommended):** Used with the **Google Cloud Workforce Identity Federation (SAML)** and **Google Cloud Workforce Identity Federation (OIDC)** gallery applications in Microsoft Entra ID. Microsoft Entra ID exchanges short-lived OAuth tokens for Google Cloud access tokens through the Security Token Service ( `https://sts.googleapis.com/v1/token` ), so you don't need to store or rotate a long-lived secret token.
- **SCIM bearer token:** Used with non-gallery enterprise applications in Microsoft Entra ID. You generate a long-lived secret token on the SCIM tenant and paste it into Microsoft Entra ID.

### Workload Identity Federation

To configure a SCIM tenant with Workload Identity Federation for Microsoft Entra ID, do the following:

1.  In the [Microsoft Entra admin center](https://entra.microsoft.com) , start configuring provisioning on your gallery application to obtain the trust claims needed by Google Cloud:

    1.  Sign in as at least a Cloud Application Administrator or Application Administrator.
    2.  If you haven't added the gallery application for single sign-on, go to **Entra ID** \> **Enterprise applications** \> **New application** . Search for and select **Google Cloud Workforce Identity Federation (SAML)** or **Google Cloud Workforce Identity Federation (OIDC)** , and then click **Create** . For full SSO setup instructions, see [Configure Workforce Identity Federation with Microsoft Entra ID and sign in users](https://docs.cloud.google.com/iam/docs/workforce-sign-in-microsoft-entra-id) .
    3.  Open your gallery application, and then go to **Provisioning** \> **New configuration** .
    4.  In the **Admin credentials** section, in the **Select authentication method** list, verify that **Workload identity based authentication** is selected.
    5.  In the **Enter the Application API URL** section, in the **Application API URL** field, enter the SCIM `baseUri` of your SCIM tenant. If you haven't created a SCIM tenant yet, enter `https://iamscim.googleapis.com/v1alpha1/tenants/` as a placeholder. You replace it with the full `baseUri` in [Configure SCIM in Microsoft Entra ID](https://docs.cloud.google.com/iam/docs/configure-scim-ms-entra#configure-scim-idp) .
    6.  In the **Register the workload identity app** section, click **Select workload identity** , and then either create an app registration on the **Register new** tab or select an existing one on the **Select existing** tab.
    7.  In the **Configure trust in the target application** section, copy the **Token Issuer ( `iss` claim)** and **Audience ( `aud` claim)** values. You need both values in the next step. Keep this browser tab open so you can finish configuring provisioning after you create the SCIM tenant.

2.  When you enable Workload Identity Federation, you must provide both the OIDC issuer URI and the client ID. Omitting either field fails with an HTTP `400 Bad Request` and `INVALID_ARGUMENT` error, such as `Missing Workload Identity Federation issuer URI.` or `Missing Workload Identity Federation client ID.`

    To create a SCIM tenant in Google Cloud with Workload Identity Federation, run the following command:

    ```
    gcloud iam workforce-pools providers scim-tenants create SCIM_TENANT_ID \
        --workforce-pool="WORKFORCE_POOL_ID" \
        --provider="PROVIDER_ID" \
        --display-name="SCIM_TENANT_DISPLAY_NAME" \
        --description="SCIM_TENANT_DESCRIPTION" \
        --claim-mapping="CLAIM_MAPPING" \
        --workload-identity-federation-issuer-uri="ISSUER_URI" \
        --workload-identity-federation-client-id="AUDIENCE_CLAIM" \
        --location="global"
            
    ```

    Replace the following:

    - `SCIM_TENANT_ID` : an ID for your SCIM tenant.

    - `WORKFORCE_POOL_ID` : the ID of the workforce identity pool.

    - `PROVIDER_ID` : the ID of the workforce identity pool provider.

    - `SCIM_TENANT_DISPLAY_NAME` : a display name for your SCIM tenant.

    - `SCIM_TENANT_DESCRIPTION` : a description for your SCIM tenant.

    - `CLAIM_MAPPING` : a comma-separated list of attribute mappings. For the extended list of mapping attributes, see [Claim mapping](https://docs.cloud.google.com/iam/docs/configure-scim-ms-entra#token-scim-mapping) . The `google.subject` attribute mapped in the SCIM tenant must uniquely refer to the same identity mapped in the workforce identity pool provider by using the `--attribute-mapping` flag:

      - Microsoft Entra ID gallery applications map `google.subject` to the object ID by default ( `assertion.oid` for OIDC or `assertion.attributes['http://schemas.microsoft.com/identity/claims/objectidentifier'][0]` for SAML). If your provider uses this mapping, then use the following SCIM claim mapping:

        ```
        google.subject=user.externalId,google.group=group.externalId
        ```

      - If your provider maps `google.subject` to the user's email address, then use the following mapping:

        ```
        google.subject=user.emails[0].value.lowerAscii(),google.group=group.externalId
        ```

      After the SCIM tenant is created, you can't update the claim mapping. To replace it, you must [hard-delete the SCIM tenant](https://docs.cloud.google.com/iam/docs/configure-scim-ms-entra#delete-scim-tenant) and create a new one.

    - `ISSUER_URI` : the **Token Issuer ( `iss` claim)** value from the **Configure trust in the target application** section in Microsoft Entra ID—for example, `https://login.microsoftonline.com/ `` ENTRA_TENANT_ID `` /v2.0` . The issuer URI must be a valid absolute URI that uses the `https://` scheme. Otherwise, the request fails with `Invalid Workload Identity Federation issuer URI. The scheme must be https.`

    - `AUDIENCE_CLAIM` : the **Audience ( `aud` claim)** value from the **Configure trust in the target application** section in Microsoft Entra ID. The maximum length is 256 characters. Exceeding this limit fails with `The maximum length of a Workload Identity Federation client ID is 256 characters.`

3.  When the command completes, save the following values from the output to enter in Microsoft Entra ID:

    - `baseUri` , which has the following format: `https://iamscim.googleapis.com/v1alpha1/tenants/ `` SCIM_TENANT_UID` . If your workforce identity pool provider uses the `--vendor-type=entra-id` flag, then the output automatically includes `?aadOptscim062020` . Also save `SCIM_TENANT_UID` .
    - `workloadIdentityFederationConfig.audience` , which has the following format: `//iam.googleapis.com/projects/ `` PROJECT_NUMBER `` /locations/global/workloadIdentityPools/scim-pool- `` SCIM_TENANT_UID `` /providers/scim-provider- `` SCIM_TENANT_UID` .
    - `serviceAgent` , which has the following format: `o- `` ORGANIZATION_ID `` - `` SCIM_TENANT_UID `` @gcp-sa-iamscim.iam.gserviceaccount.com` .

4.  Optional: Set an IAM allow policy for the SCIM service agent on the organization. If your organization policy restricts automatic role bindings for service agents, then grant the IAM SCIM Syncer role ( `roles/iam.scimSyncer` ) to the service agent:

    ```
    gcloud organizations add-iam-policy-binding ORGANIZATION_ID \
        --member=serviceAccount:SERVICE_AGENT_EMAIL \
        --role=roles/iam.scimSyncer
            
    ```

    Replace `ORGANIZATION_ID` with your organization ID and `SERVICE_AGENT_EMAIL` with the `serviceAgent` email address returned when you created the SCIM tenant.

5.  Optional: To enable or update Workload Identity Federation on an existing SCIM tenant, run `gcloud iam workforce-pools providers scim-tenants update `` SCIM_TENANT_ID` by using the `--workload-identity-federation-issuer-uri` and `--workload-identity-federation-client-id` flags. Both flags are required when you enable Workload Identity Federation for the first time on an existing tenant.

6.  Optional: To disable Workload Identity Federation on an existing SCIM tenant, call the REST API method [`locations.workforcePools.providers.scimTenants.patch`](https://docs.cloud.google.com/iam/docs/reference/rest/v1/locations.workforcePools.providers.scimTenants/patch) with `updateMask=workloadIdentityFederationConfig` and an empty `workloadIdentityFederationConfig: {}` object.

### SCIM bearer token

To configure a SCIM tenant and bearer token in Google Cloud, do the following:

1.  Create a SCIM tenant.

    ```
        gcloud iam workforce-pools providers scim-tenants create SCIM_TENANT_ID \
            --workforce-pool="WORKFORCE_POOL_ID" \
            --provider="PROVIDER_ID" \
            --display-name="SCIM_TENANT_DISPLAY_NAME" \
            --description="SCIM_TENANT_DESCRIPTION" \
            --claim-mapping="CLAIM_MAPPING" \
            --location="global"
        
    ```

    Replace the following:

    - `SCIM_TENANT_ID` : an ID for your SCIM tenant.

    - `WORKFORCE_POOL_ID` : the ID of the workforce identity pool that you created earlier in this document.

    - `PROVIDER_ID` : the ID of the workforce identity pool provider that you created earlier in this document.

    - `SCIM_TENANT_DISPLAY_NAME` : a display name for your SCIM tenant.

    - `SCIM_TENANT_DESCRIPTION` : a description for your SCIM tenant.

    - `CLAIM_MAPPING` : a comma-separated list of attribute mappings. For the extended list of mapping attributes, see [Claim mapping](https://docs.cloud.google.com/iam/docs/configure-scim-ms-entra#token-scim-mapping) . The following mapping is recommended for Gemini Enterprise:

      ```
      google.subject=user.emails[0].value.lowerAscii(),google.group=group.externalId
      ```

      The `google.subject` attribute that you map in the SCIM tenant must uniquely refer to the same identities that are mapped in the `google.subject` attribute in the workforce identity pool provider by using the `--attribute-mapping` flag. After the SCIM tenant is created, you can't update the claim mapping. To replace it, you can [hard-delete the SCIM tenant](https://docs.cloud.google.com/iam/docs/configure-scim-ms-entra#delete-scim-tenant) and immediately create a new one. To learn more about considerations for using SCIM, see [SCIM support](https://docs.cloud.google.com/iam/docs/workforce-identity-federation-scim) .

2.  When the command completes, do the following:

    1.  In the `baseUri` field in the output, save the entire URI, which is formatted as `https://iamscim.googleapis.com/v1alpha1/tenants/ `` SCIM_TENANT_UID` . You need to provide this URI to your IdP.
    2.  Additionally, from the URI, save only the `SCIM_TENANT_UID` . You need this UID to set an IAM allow policy on the SCIM tenant later in this document.

3.  Create a SCIM token:

    ```
        gcloud iam workforce-pools providers scim-tenants tokens create SCIM_TOKEN_ID \
            --display-name DISPLAY_NAME \
            --scim-tenant SCIM_TENANT_ID \
            --workforce-pool WORKFORCE_POOL_ID \
            --provider PROVIDER_ID \
            --location global
        
    ```

    Replace the following:

    - `SCIM_TOKEN_ID` : an ID for the SCIM token
    - `DISPLAY_NAME` : the display name of the SCIM token
    - `WORKFORCE_POOL_ID` : the ID of the workforce identity pool
    - `SCIM_TENANT_ID` : the ID of the SCIM tenant
    - `PROVIDER_ID` : the ID of the workforce identity pool provider

4.  <div id="create-scim-token-complete">

    When the `gcloud iam workforce-pools providers scim-tenants tokens create` command completes, do the following:

    1.  In the output, save the value of `SCIM_TOKEN` in the `securityToken` field. You need to provide this security token to your IdP. The security token is displayed only in this output, and if it's lost, you must create a new SCIM token.

    2.  To check if `SCIM_TOKEN` is rejected by your organization policy, run the following command:

        ```
        curl -v -H "Authorization: Bearer SCIM_TOKEN"  https://iamscim.googleapis.com/v1alpha1/tenants/SCIM_TENANT_UID/Users
        ```

        If the command fails with a permissions-related error, run `gcloud organizations add-iam-policy-binding` , described in a later step. If the command succeeds, you can skip that step.

    </div>

5.  Set an IAM allow policy on the SCIM tenant and token. If the [`curl` command](https://docs.cloud.google.com/iam/docs/configure-scim-ms-entra#create-scim-token-complete) in a previous step failed with a permissions-related error, you must run the following command:

    ```
        gcloud organizations add-iam-policy-binding ORGANIZATION_ID \
            --member=serviceAccount:SERVICE_AGENT_EMAIL \
            --role roles/iam.scimSyncer
        
    ```

    Replace the following:

    - `ORGANIZATION_ID` : the ID of the organization.
    - `SERVICE_AGENT_EMAIL` : the email address of the service agent. The email address is in the following format: `o- `` ORGANIZATION_ID `` - `` SCIM_TENANT_UID `` @gcp-sa-iamscim.iam.gserviceaccount.com` . `SCIM_TENANT_UID` is returned when you create the SCIM tenant.

When you provision groups in your IdP, make sure that each group's display name, as provided in the `displayName` field, is unique within a SCIM tenant. To learn more about groups and SCIM in Microsoft Entra ID, see [Groups](https://learn.microsoft.com/en-us/entra/identity/app-provisioning/use-scim-to-provision-users-and-groups#groups) .

## Configure SCIM in Microsoft Entra ID

Configure automatic user and group provisioning in Microsoft Entra ID by using either the gallery application with Workload Identity Federation or a non-gallery application with a SCIM bearer token:

### Workload Identity Federation

1.  Return to the **New provisioning configuration** page that you opened in the [Microsoft Entra admin center](https://entra.microsoft.com) in [Configure a SCIM tenant and token in Google Cloud](https://docs.cloud.google.com/iam/docs/configure-scim-ms-entra#configure-scim-tenant-token-gcp) .

    If you closed the page, sign in as at least a Cloud Application Administrator or Application Administrator. Go to **Entra ID** \> **Enterprise applications** , open your **Google Cloud Workforce Identity Federation (SAML)** or **Google Cloud Workforce Identity Federation (OIDC)** gallery application, and then go to **Provisioning** \> **New configuration** .

2.  In the **Admin credentials** section, in the **Select authentication method** list, verify that **Workload identity based authentication** is selected.

3.  In the **Enter the Application API URL** section, in the **Application API URL** field, replace the placeholder URL with the full SCIM `baseUri` value that you saved when you created the SCIM tenant. The URI has the following format: `https://iamscim.googleapis.com/v1alpha1/tenants/ `` SCIM_TENANT_UID` .

4.  In the **Register the workload identity app** section, verify that the workload identity app registration that you created or selected earlier is listed. If you reopened the page, click **Select workload identity** , and then select that app registration on the **Select existing** tab.

5.  In the **Enter values from your application** section, enter the remaining values from your SCIM tenant output:

    - **OAuth token endpoint:** Enter `https://sts.googleapis.com/v1/token` .
    - **Audience:** Enter the `workloadIdentityFederationConfig.audience` value, which has the following format: `//iam.googleapis.com/projects/ `` PROJECT_NUMBER `` /locations/global/workloadIdentityPools/scim-pool- `` SCIM_TENANT_UID `` /providers/scim-provider- `` SCIM_TENANT_UID` .
    - **Service account email:** Enter the `serviceAgent` email address, which has the following format: `o- `` ORGANIZATION_ID `` - `` SCIM_TENANT_UID `` @gcp-sa-iamscim.iam.gserviceaccount.com` .

6.  Click **Test connection** . When the test succeeds, click **Create** .

7.  In the **Settings** section, configure your provisioning preferences:

    - **Scope:** Choose which users and groups Microsoft Entra ID provisions:
      - **Sync all users and groups (recommended)** : provisions all users and groups in your Microsoft Entra ID directory.
      - **Sync only assigned users and groups** : provisions only the users and groups explicitly assigned to the application.
    - **Send an email notification when a failure occurs:** Optional. Enter an email address to receive provisioning failure alerts.
    - **Prevent accidental deletion:** Recommended. Turn this setting on and set a deletion threshold appropriate for your directory size.

8.  Optional: In the **Mappings** section, review the default attribute mappings. The gallery application maps `externalId` to `objectId` by default for both users ( **Provision Microsoft Entra ID Users** ) and groups ( **Provision Microsoft Entra ID Groups** ), matching `google.subject=user.externalId,google.group=group.externalId` .

9.  To test provisioning before enabling full synchronization, use **Provision on demand** with a pilot user and group to verify that they sync without errors. If you selected **Sync only assigned users and groups** , assign the pilot user and group in the **Users and groups** section first. When you're ready, click **Start provisioning** on the **Provisioning** overview page.

### SCIM bearer token

1.  Open the Azure portal and sign in as a user that has global administrator privileges.
2.  Select **Microsoft Entra ID** \> **Enterprise Apps** .
3.  Click **New application** .
4.  In **Browse Microsoft Entra App gallery** , click **Create your own application** .
5.  In the **Create your own application** panel that appears, do the following:
    1.  For **What's the name of your app** , enter the name of your app.
    2.  Select **Integrate any other application you don't find in gallery (Non-gallery)** .
    3.  To create the app, click **Create** .
6.  In your application, do the following:
    1.  In the **Manage** section, click **Provisioning** .

    2.  In the right pane that appears, click **New Configuration** .

    3.  Under the **Admin Credentials** , in the **Tenant URL** , enter the SCIM URL that you obtained when you created the SCIM tenant, appended with `?aadOptscim062020` . You must append `?aadOptscim062020` to the end of the base URI.

        This query parameter is required by Microsoft Entra ID to ensure that SCIM PATCH requests are compliant with SCIM RFC standards. For more details, see [Microsoft's documentation](https://learn.microsoft.com/en-us/entra/identity/app-provisioning/application-provisioning-config-problem-scim-compatibility#scim-20-compliance-issues-and-status) .

        The final Tenant URL in Microsoft Entra ID should be in the following format:

        ```
        https://iamscim.googleapis.com/v1alpha1/tenants/SCIM_TENANT_UID?aadOptscim062020
        ```

        Replace `SCIM_TENANT_UID` with the SCIM tenant UID.

    4.  In **Secret token** , enter the secret token that you obtained when you created the SCIM token.

    5.  To test the SCIM configuration with Workforce Identity Federation, click **Test connection** .

    6.  To save the configuration, click **Create** .
7.  In the **Manage** section, do the following:
    1.  Click **Attribute mapping** .
    2.  Click **Provision Microsoft Entra ID Users** .
    3.  On the **Attribute Mapping** page, do the following:
        1.  In the **Attribute mappings** table, find the row for `externalId` and click **Edit** in that row. On the **Edit attributes** page, do the following:
            1.  In the **Source attribute** list, select `objectId` .
            2.  Click **OK** .
        2.  To save the attribute mapping, click **Save** .

## Update the provider to enable SCIM

To enable SCIM for a provider, set the `--scim-usage` flag to one of the following modes. We recommend that you use `enabled-for-users-groups` :

- [**Enabled for users and groups ( `enabled-for-users-groups` ) (recommended)**](https://docs.cloud.google.com/iam/docs/configure-scim-ms-entra#enable-scim-users-groups) : Used for Gemini Enterprise and Looker. Uses SCIM-synced user and group data as the source of claims for IAM authorization in web sign-in and OAuth sign-in workflows. This flag is required to use [extended session length](https://docs.cloud.google.com/access-context-manager/docs/extended-session-length-for-workforce-identity-federation) with SCIM.
- [**Enabled for groups ( `enabled-for-groups` ) (not recommended)**](https://docs.cloud.google.com/iam/docs/configure-scim-ms-entra#enable-scim-groups) : Used for Gemini Enterprise. Uses SCIM-synced groups for IAM authorization and policy evaluation. Google Cloud continues to source user attributes from IdP tokens. This flag doesn't support [extended session length](https://docs.cloud.google.com/access-context-manager/docs/extended-session-length-for-workforce-identity-federation) .

### Enable SCIM for users and groups (recommended)

This mode applies to Gemini Enterprise and Looker.

#### OIDC

```
      gcloud iam workforce-pools providers update-oidc PROVIDER_ID \
          --workforce-pool=WORKFORCE_POOL_ID \
          --location=global \
          --scim-usage=enabled-for-users-groups
    
```

Replace the following:

- `PROVIDER_ID` : the ID of the workforce identity pool provider
- `WORKFORCE_POOL_ID` : the ID of the workforce identity pool

#### SAML

```
      gcloud iam workforce-pools providers update-saml PROVIDER_ID \
          --workforce-pool=WORKFORCE_POOL_ID \
          --location=global \
          --scim-usage=enabled-for-users-groups
    
```

Replace the following:

- `PROVIDER_ID` : the ID of the workforce identity pool provider
- `WORKFORCE_POOL_ID` : the ID of the workforce identity pool

### Enable SCIM for groups only (not recommended)

This mode applies only to Gemini Enterprise. We recommend that you [enable SCIM for users and groups](https://docs.cloud.google.com/iam/docs/configure-scim-ms-entra#enable-scim-users-groups) instead.

#### OIDC

```
      gcloud iam workforce-pools providers update-oidc PROVIDER_ID \
          --workforce-pool=WORKFORCE_POOL_ID \
          --location=global \
          --scim-usage=enabled-for-groups
    
```

Replace the following:

- `PROVIDER_ID` : the ID of the workforce identity pool provider
- `WORKFORCE_POOL_ID` : the ID of the workforce identity pool

#### SAML

```
      gcloud iam workforce-pools providers update-saml PROVIDER_ID \
          --workforce-pool=WORKFORCE_POOL_ID \
          --location=global \
          --scim-usage=enabled-for-groups
    
```

Replace the following:

- `PROVIDER_ID` : the ID of the workforce identity pool provider
- `WORKFORCE_POOL_ID` : the ID of the workforce identity pool

To verify SCIM synchronization, see [Verify SCIM synchronization](https://docs.cloud.google.com/iam/docs/configure-scim-ms-entra#verify-sync) .

## Claim mapping

When you configure SCIM, you define claim mappings ( `--claim-mapping` ) in the SCIM tenant to map SCIM user and group attributes to Google attributes.

### Supported Google Cloud attributes for claim mapping

The following table lists the Google Cloud attributes that you can map in your SCIM tenant ( `--claim-mapping` ) using Common Expression Language (CEL):

<table>
<colgroup>
<col style="width: 25%" />
<col style="width: 25%" />
<col style="width: 25%" />
<col style="width: 25%" />
</colgroup>
<thead>
<tr class="header">
<th>Google Cloud attribute</th>
<th>Requirement</th>
<th>Description</th>
<th>Supported expressions and limits</th>
</tr>
</thead>
<tbody>
<tr class="odd">
<td><code>google.subject</code></td>
<td>Mandatory</td>
<td><p>Unique identifier for the authenticating user.</p>
<p>The underlying IdP attribute used to populate <code>google.subject</code> must be identical across both the provider mapping ( <code>--attribute-mapping</code> ) and the SCIM tenant ( <code>--claim-mapping</code> ). If these mappings are inconsistent, users might be able to sign in but won't be recognized as members of SCIM-provisioned groups.</p></td>
<td>Restricted to the following base expressions (or with <code>.lowerAscii()</code> ):
<ul>
<li><code>user.externalId</code></li>
<li><code>user.userName</code></li>
<li><code>user.emails[0].value</code></li>
</ul>
<p>Maximum length: 127 bytes.</p>
<p><strong>Note:</strong> This mapping is immutable once the SCIM tenant is created; to update it, you must hard-delete and recreate the SCIM tenant.</p></td>
</tr>
<tr class="even">
<td><code>google.group</code></td>
<td>Mandatory for SCIM groups</td>
<td>Unique identifier for group membership synced using SCIM.</td>
<td>Restricted to the following base expressions (or with <code>.lowerAscii()</code> ):
<ul>
<li><code>group.externalId</code></li>
<li><code>group.displayName</code></li>
</ul>
<p><strong>Note:</strong> This mapping is immutable once the SCIM tenant is created; to update it, you must hard-delete and recreate the SCIM tenant.</p></td>
</tr>
<tr class="odd">
<td><code>google.display_name</code></td>
<td>Optional</td>
<td>An attribute that sets the name of the signed-in user in the Google Cloud console. It can't be used in IAM allow policies.</td>
<td>Maps to a string attribute (such as <code>user.displayName</code> or <code>user.name.formatted</code> ). Maximum length: 100 bytes.</td>
</tr>
<tr class="even">
<td><code>google.profile_photo</code></td>
<td>Optional</td>
<td>A URL of the user's thumbnail photo that is visible as their profile picture in the Google Cloud console. It can't be used in IAM allow policies.</td>
<td>Must evaluate to a valid URL string (such as <code>user.photos.filter(p, p.type == 'thumbnail')[0].value</code> or <code>user.photos[0].value</code> ).</td>
</tr>
<tr class="odd">
<td><code>google.email</code></td>
<td>Optional</td>
<td>An attribute used to map email addresses from the IdP to products integrated by using Workforce Identity Federation OAuth client integration. It can't be used in IAM allow policies.</td>
<td>Maps to an email attribute (such as <code>user.emails.filter(e, e.type == 'work')[0].value</code> or <code>user.emails[0].value</code> ).</td>
</tr>
<tr class="even">
<td><code>google.posix_username</code></td>
<td>Optional</td>
<td>A unique POSIX-compliant username string used for SSH-in-browser and OS Login with Workforce Identity Federation. This attribute can't be used in IAM allow policies.</td>
<td>The maximum length is 32 characters.</td>
</tr>
<tr class="odd">
<td><code>attribute. </code><var translate="no"> KEY</var></td>
<td>Optional</td>
<td><p>Custom attributes from your IdP that you can use to define your authorization strategy in an IAM allow policy. Replace <var translate="no"> KEY </var> with the attribute name you want to use.</p>
<p>For example, you can define a custom attribute such as <code>costcenter = "1234"</code> and refer to it by using <code>principalSet://iam.googleapis.com/ projects/ </code><var translate="no"> PROJECT_NUMBER </var><code> / locations/ global/ workforcePools/ </code><var translate="no"> WORKFORCE_POOL_ID </var><code> / attribute.costcenter/ 1234</code> . Granting access to this principal identifier gives access to all identities configured in the IdP with that cost center.</p></td>
<td>Up to 50 custom attribute mapping rules. Maximum size per rule: 256 characters.</td>
</tr>
</tbody>
</table>

### Example mappings for subject consistency

As described in [Supported attributes for claim mapping](https://docs.cloud.google.com/iam/docs/configure-scim-ms-entra#supported-google-attributes) , the underlying IdP attribute used to populate `google.subject` must be identical across both the provider mapping ( `--attribute-mapping` ) and the SCIM tenant ( `--claim-mapping` ). The following table shows reference examples for Microsoft Entra ID:

| Google attribute | Workforce identity pool provider mapping                                                                     | SCIM tenant mapping                 |
|------------------|--------------------------------------------------------------------------------------------------------------|-------------------------------------|
| `google.subject` | `assertion.oid`                                                                                              | `user.externalId`                   |
| `google.subject` | `assertion.attributes['http://schemas.microsoft.com/identity/claims/objectidentifier'][0]`                   | `user.externalId`                   |
| `google.subject` | `assertion.email`                                                                                            | `user.emails[0].value`              |
| `google.subject` | `assertion.attributes['http://schemas.xmlsoap.org/ws/2005/05/identity/claims/emailaddress'][0]`              | `user.emails[0].value`              |
| `google.subject` | `assertion.email.lowerAscii()`                                                                               | `user.emails[0].value.lowerAscii()` |
| `google.subject` | `assertion.attributes['http://schemas.xmlsoap.org/ws/2005/05/identity/claims/emailaddress'][0].lowerAscii()` | `user.emails[0].value.lowerAscii()` |
| `google.subject` | `assertion.preferred_username`                                                                               | `user.userName`                     |
| `google.subject` | `assertion.attributes['http://schemas.xmlsoap.org/ws/2005/05/identity/claims/name'][0]`                      | `user.userName`                     |
| `google.subject` | `assertion.preferred_username.lowerAscii()`                                                                  | `user.userName.lowerAscii()`        |
| `google.subject` | `assertion.attributes['http://schemas.xmlsoap.org/ws/2005/05/identity/claims/name'][0].lowerAscii()`         | `user.userName.lowerAscii()`        |

## Verify SCIM synchronization

> **Important:** Because SCIM is push-based from your IdP, Google Cloud doesn't actively pull data or check connection health. If the connection between your IdP and Google Cloud breaks silently, identity data can become stale.
>
> In extended session length (ESL) workflows lasting up to 90 days, a deactivated user might retain access until the next successful sync or session expiration. To prevent unauthorized access, continuously monitor and audit your SCIM synchronization health.

After configuring SCIM, you can use `curl` to query the IAM SCIM service endpoint ( `iamscim.googleapis.com` ) and verify that users and groups are syncing to Google Cloud. These commands require a valid SCIM token and your SCIM tenant UID. The `iamscim.googleapis.com` service implements the [SCIM 2.0 protocol (RFC 7644)](https://datatracker.ietf.org/doc/html/rfc7644) . For details about supported endpoints, query filters, and limitations, see [Supported and unsupported endpoints](https://docs.cloud.google.com/iam/docs/workforce-identity-federation-scim#endpoints) and [Protocol feature limitations](https://docs.cloud.google.com/iam/docs/workforce-identity-federation-scim#protocol-limitations) .

### Verify user sync

To verify that a user synced correctly, search for the user's `userName` by using the following filter:

```
curl -H "Authorization: Bearer SCIM_TOKEN" \
  "https://iamscim.googleapis.com/v1alpha1/tenants/SCIM_TENANT_UID/Users?filter=userName%20eq%20%22USER_NAME%22"
```

Example response:

```
{
  "schemas": ["urn:ietf:params:scim:api:messages:2.0:ListResponse"],
  "totalResults": 1,
  "Resources": [
    {
      "id": "USER_ID",
      "userName": "USER_NAME",
      ...
    }
  ]
}
```

### Verify group sync

To verify that a group synced correctly, search for the group's `displayName` by using the following filter:

```
curl -H "Authorization: Bearer SCIM_TOKEN" \
  "https://iamscim.googleapis.com/v1alpha1/tenants/SCIM_TENANT_UID/Groups?filter=displayName%20eq%20%22GROUP_NAME%22"
```

Example response:

```
{
  "schemas": ["urn:ietf:params:scim:api:messages:2.0:ListResponse"],
  "totalResults": 1,
  "Resources": [
    {
      "id": "GROUP_ID",
      "displayName": "GROUP_NAME",
      ...
    }
  ]
}
```

### Verify group membership

To verify if a specific user is a member of a group, use a filter that specifies both the group ID and the user ID.

```
curl -H "Authorization: Bearer SCIM_TOKEN" \
  "https://iamscim.googleapis.com/v1alpha1/tenants/SCIM_TENANT_UID/Groups?filter=id%20eq%20%22GROUP_ID%22%20and%20members%20eq%20%22USER_ID%22"
```

Example response if the user is a member:

```
{
  "schemas": ["urn:ietf:params:scim:api:messages:2.0:ListResponse"],
  "totalResults": 1,
  "Resources": [
    {
      "id": "GROUP_ID",
      "displayName": "GROUP_NAME",
      ...
    }
  ]
}
```

Example response if the user is not a member:

```
{
  "schemas": ["urn:ietf:params:scim:api:messages:2.0:ListResponse"],
  "totalResults": 0,
  "Resources": []
}
```

**Note:** To obtain the `GROUP_ID` and `USER_ID` , first find the group and user using the `displayName` and `userName` filters. The IDs are returned in the `id` field of the response. Replace `SCIM_TOKEN` , `SCIM_TENANT_UID` , `USER_NAME` , `GROUP_NAME` , `GROUP_ID` , and `USER_ID` with your actual values.

## Force delete a SCIM tenant

> **Caution:** Don't delete a SCIM tenant solely to pause or stop provisioning. If SCIM usage ( `--scim-usage` ) is enabled on your workforce identity pool provider, then deleting the SCIM tenant causes all user sign-ins through that provider to fail. Unless you pass `--hard-delete` , a deleted tenant remains in a soft-deleted state for 30 days, preventing you from creating a new SCIM tenant in the same workforce identity pool during that period. To stop provisioning without deleting the tenant, turn off provisioning in your IdP.

To force delete a SCIM tenant, do the following:

1.  If `--scim-usage=enabled-for-groups` or `--scim-usage=enabled-for-users-groups` is set for your provider, disable it from the provider configuration:

    ### OIDC

    ```
    gcloud iam workforce-pools providers update-oidc PROVIDER_ID \
        --workforce-pool=WORKFORCE_POOL_ID \
        --location=global \
        --scim-usage=SCIM_USAGE_UNSPECIFIED
    ```

    Replace the following:

    - `PROVIDER_ID` : the ID of the workforce identity pool provider
    - `WORKFORCE_POOL_ID` : the ID of the workforce identity pool

    ### SAML

    ```
    gcloud iam workforce-pools providers update-saml PROVIDER_ID \
        --workforce-pool=WORKFORCE_POOL_ID \
        --location=global \
        --scim-usage=SCIM_USAGE_UNSPECIFIED
    ```

    Replace the following:

    - `PROVIDER_ID` : the ID of the workforce identity pool provider
    - `WORKFORCE_POOL_ID` : the ID of the workforce identity pool

2.  Delete the SCIM tenant:

    ```
    gcloud iam workforce-pools providers scim-tenants delete SCIM_TENANT_ID \
        --workforce-pool=WORKFORCE_POOL_ID \
        --provider=PROVIDER_ID \
        --hard-delete \
        --location=global
    ```

    Replace the following:

    - `SCIM_TENANT_ID` : the ID of the SCIM tenant to delete
    - `WORKFORCE_POOL_ID` : the ID of the workforce identity pool
    - `PROVIDER_ID` : the ID of the workforce identity pool provider

    To learn more about SCIM, including deleting SCIM tenants, see [SCIM support](https://docs.cloud.google.com/iam/docs/workforce-identity-federation-scim) .

## What's next

- [Troubleshoot SCIM provisioning](https://docs.cloud.google.com/iam/docs/troubleshooting-workforce-identity-federation#scim-provisioning-errors)
- [Delete Workforce Identity Federation users and their data](https://docs.cloud.google.com/iam/docs/workforce-delete-user-data)
- [Revoke Workforce Identity Federation user sessions](https://docs.cloud.google.com/iam/docs/workforce-revoke-sessions)
- Learn which Google Cloud products [support Workforce Identity Federation](https://docs.cloud.google.com/iam/docs/federated-identity-supported-services)
- [Set up user access to console (federated)](https://docs.cloud.google.com/iam/docs/workforce-console-sso)
