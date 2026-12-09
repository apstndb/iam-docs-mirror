---
name: documents/docs.cloud.google.com/iam/docs/workforce-identity-federation-scim
uri: https://docs.cloud.google.com/iam/docs/workforce-identity-federation-scim
title: SCIM provisioning for Workforce Identity Federation
description: Learn about SCIM support for Workforce Identity Federation. Provision and manage users and groups in {{dynamic_data.site_values.cloud_name_short}} from your IdP.
data_source: docs.cloud.google.com
---

If your identity provider (IdP) supports [System for Cross-domain Identity Management (SCIM)](https://en.wikipedia.org/wiki/System_for_Cross-domain_Identity_Management) , you can configure it to provision and manage users and groups in Google Cloud.

> **Important:** SCIM provisioning applies only to Gemini Enterprise and Looker.

## Capabilities

Workforce Identity Federation SCIM support provides the following capabilities:

- **Identity synchronization:** Syncs users and groups from your external IdP to Google Cloud to maintain a holistic view of workforce identities.
- **Primary source for claims:** When SCIM is enabled for a workforce identity pool provider, Google Cloud uses the synchronized SCIM users and groups as the source of truth for both user attributes and group memberships for Identity and Access Management (IAM) policy evaluation.
- **Identity autocomplete:** Enables user and group autocomplete when granting access and sharing resources (such as Notebooks and Agents) in Gemini Enterprise.

## Authentication methods

Workforce Identity Federation SCIM tenants support two authentication methods for incoming SCIM provisioning requests from your IdP:

- **Workload Identity Federation (Microsoft Entra ID only):** Microsoft Entra ID authenticates to Google Cloud using short-lived OAuth 2.0 access tokens from a token exchange with the Security Token Service ( `https://sts.googleapis.com/v1/token` ). Because tokens are short-lived, you don't need to store or rotate a static secret.

  When you set `issuerUri` and `clientId` in `workloadIdentityFederationConfig` on a SCIM tenant, Google Cloud automatically provisions a managed workload identity pool and OIDC provider and outputs the provider `audience` URI. Google Cloud also grants the managed pool the [Workload Identity User](https://docs.cloud.google.com/iam/docs/roles-permissions/iam#iam.workloadIdentityUser) role on the SCIM tenant service agent ( `o- `` ORGANIZATION_ID `` - `` SCIM_TENANT_UID `` @gcp-sa-iamscim.iam.gserviceaccount.com` ).

- **SCIM bearer tokens:** You generate a long-lived secret token on the SCIM tenant and configure it as a static bearer token in your IdP. This method is supported for all SCIM-compatible IdPs, including Okta and non-gallery Microsoft Entra ID applications, and requires periodic manual token rotation.

> **Note:** Workload Identity Federation with short-lived credentials for SCIM is supported only for Microsoft Entra ID through the Microsoft Entra gallery applications.

The following table compares the two authentication methods:

| Feature                              | Workload Identity Federation                                                                                                                                | SCIM bearer token                                                                   |
|--------------------------------------|-------------------------------------------------------------------------------------------------------------------------------------------------------------|-------------------------------------------------------------------------------------|
| **Credential type**                  | Short-lived OAuth 2.0 access token obtained through a token exchange with the Security Token Service ( `https://sts.googleapis.com/v1/token` )              | Long-lived bearer token ( `Authorization: Bearer `` SCIM_TOKEN` )                   |
| **Secret rotation**                  | Not required (tokens are short-lived and managed automatically)                                                                                             | Manual rotation required                                                            |
| **Supported IdP integrations**       | Microsoft Entra ID gallery applications ( **Google Cloud Workforce Identity Federation (SAML)** and **Google Cloud Workforce Identity Federation (OIDC)** ) | All supported IdPs (including Okta and non-gallery Microsoft Entra ID applications) |
| **Credential limit per SCIM tenant** | One workload identity configuration ( `issuerUri` and `clientId` ) per SCIM tenant                                                                          | Up to two active SCIM tokens per SCIM tenant                                        |
| **How to revoke or disable**         | Clear `workloadIdentityFederationConfig` on the SCIM tenant or turn off provisioning in the IdP                                                             | Delete the SCIM token on the SCIM tenant or turn off provisioning in the IdP        |

## Considerations

> **Important:** Because SCIM is push-based from your IdP, Google Cloud doesn't actively pull data or check connection health. If the connection between your IdP and Google Cloud breaks silently, identity data can become stale.
>
> In extended session length (ESL) workflows lasting up to 90 days, a deactivated user might retain access until the next successful sync or session expiration. To prevent unauthorized access, continuously monitor and audit your SCIM synchronization health.

When you use Workforce Identity Federation SCIM support, the following considerations apply:

- You must set up a workforce identity pool and provider before configuring a SCIM tenant.
- Each workforce identity pool supports only one SCIM tenant, linked to a single provider. You cannot enable SCIM usage ( `--scim-usage` ) on any other provider in the same pool. To configure a new SCIM tenant in the same workforce identity pool, you must first delete the existing one. To delete a SCIM tenant, use one of the following methods:
  - **Soft delete (default):** Deleting a SCIM tenant initiates a 30-day soft-delete period. During this time, the tenant is hidden and cannot be used, and you cannot create a new SCIM tenant in the same workforce identity pool.
  - **Hard delete:** To permanently and immediately delete a SCIM tenant, use the `--hard-delete` flag with the delete command. This action is irreversible and lets you create a new SCIM tenant in the same workforce identity pool immediately without waiting for the 30-day retention period. Alternatively, you can create a new workforce identity pool and a new SCIM tenant or use a workforce identity pool that hasn't previously been configured with a SCIM tenant.
- **Disabling provisioning without deleting the SCIM tenant:** Don't delete a SCIM tenant solely to pause or stop provisioning. If SCIM usage ( `--scim-usage` ) is enabled on the workforce identity pool provider, then deleting the SCIM tenant causes all user sign-in attempts through that provider to fail. Instead, turn off provisioning in your IdP, or disable SCIM usage on the provider (by setting `--scim-usage=scim-usage-unspecified` or passing `--clear-scim-usage` ) before deleting the SCIM tenant.
- **Workload Identity Federation configuration requirements:** When you first enable Workload Identity Federation on a new or existing SCIM tenant, you must specify both the OIDC issuer URI ( `issuerUri` ) and the client ID ( `clientId` ). The issuer URI must use the `https://` scheme, and the client ID can be up to 256 characters. Omitting either field fails with an HTTP `400 Bad Request` and `INVALID_ARGUMENT` error. Enabling or disabling Workload Identity Federation on a SCIM tenant doesn't affect existing SCIM bearer tokens on the same tenant.
- **SCIM usage modes ( `--scim-usage` ):** We recommend that you use `enabled-for-users-groups` .
  - **`enabled-for-users-groups` (Gemini Enterprise and Looker) (recommended):** Uses SCIM-synced user and group data as the source of claims for IAM authorization in web sign-in and OAuth sign-in workflows. Evaluates `google.subject` , `google.group` , and all configured user claims (such as `google.display_name` , `google.profile_photo` , `google.email` , `google.posix_username` , and custom `attribute. `` KEY` ). This flag is required to use [extended session length](https://docs.cloud.google.com/access-context-manager/docs/extended-session-length-for-workforce-identity-federation) with SCIM.
  - **`enabled-for-groups` (Gemini Enterprise) (not recommended):** Uses SCIM-synced groups for IAM authorization and policy evaluation. Google Cloud continues to source user attributes from IdP tokens and evaluates only `google.subject` and `google.group` mappings. This flag doesn't support [extended session length](https://docs.cloud.google.com/access-context-manager/docs/extended-session-length-for-workforce-identity-federation) .
  - **`scim-usage-unspecified` (default):** Disables SCIM usage on the provider so that Google Cloud sources user attributes and group memberships from IdP tokens instead of SCIM. When updating a provider, you can set `--scim-usage=scim-usage-unspecified` or pass `--clear-scim-usage` to disable SCIM usage (reported as `SCIM_USAGE_UNSPECIFIED` in API responses).
- **Mutual exclusivity:** Setting `--scim-usage=enabled-for-users-groups` is mutually exclusive with Extra Attributes ( `extra_attributes_oauth2_client` ) and Extended Attributes ( `extended_attributes_oauth2_client` ).
- **Extended session length:** To use [extended session length](https://docs.cloud.google.com/access-context-manager/docs/extended-session-length-for-workforce-identity-federation) with SCIM, you must provision all users and groups and then set `--scim-usage=enabled-for-users-groups` . If `--scim-usage` is set to `enabled-for-groups` , users can still sign in, but their sessions aren't extended.
- When you use SCIM, you map attributes in both the workforce identity pool provider and the SCIM tenant. The `google.subject` attribute must uniquely refer to the same identities. You specify `google.subject` in the workforce identity pool provider by using the `--attribute-mapping` flag and in the SCIM tenant by using the `--claim-mapping` flag. Mapping non-unique identity values can cause Google Cloud to treat different IdP identities as the same identity. As a result, access that's granted to one user or group identity can extend to others, but revoking access from one might not remove it from all.
- If you enable SCIM usage on a provider without an attached SCIM tenant, sign-in attempts fail because Google Cloud can't find a SCIM tenant for that provider.
- **Uniqueness enforcement:** Google Cloud validates and enforces uniqueness on attributes mapped to `google.subject` (users) and `google.group` (groups) in a SCIM tenant. If the mapped attributes provisioned by your IdP result in duplicate values for `google.subject` or `google.group` during synchronization, then provisioning fails with an HTTP `409 Conflict` error. If a mapped attribute evaluates to null or empty, provisioning fails with an HTTP `400 Bad Request` error.
- **Attribute size limits:** The maximum size for serialized mapped user attributes (excluding `google.group` ) is 16 kB. If mapped attributes exceed this limit, sign-in attempts fail.
- **SCIM token limit:** Each SCIM tenant supports a maximum of two SCIM tokens (for example, to support zero-downtime token rotation). If you have two tokens, delete an existing token before creating a new one.
- The SCIM API ( `iamscim.googleapis.com` ) is subject to rate quotas that differ from standard IAM resource API quotas. By default, write and read requests are limited to 3,000 requests per SCIM tenant per organization per minute. For more information, see [Quotas and limits](https://docs.cloud.google.com/iam/quotas#quotas) .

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

### Behavior based on provider SCIM usage ( `--scim-usage` )

The evaluation of SCIM claim mappings depends on the `--scim-usage` mode configured on the workforce identity pool provider:

- **`enabled-for-users-groups` (Gemini Enterprise and Looker) (recommended):** Evaluates `google.subject` , `google.group` , and all configured user claims (such as `google.display_name` , `google.profile_photo` , `google.email` , `google.posix_username` , and custom `attribute. `` KEY` ). Google Cloud uses SCIM claims in the following sign-in workflows:
  - **Web sign-in:** When users sign in to Gemini Enterprise, Google Cloud uses the SCIM-synced user and group claims. When users sign in to other products, such as the Google Cloud console, Google Cloud uses the attributes mapped from the IdP token by the provider's `--attribute-mapping` flag.
  - **OAuth sign-in:** When users sign in to Gemini Enterprise and Looker applications that use the Workforce Identity Federation OAuth flow, Google Cloud uses the SCIM-synced user and group claims. When users sign in to other applications, Google Cloud uses the attributes mapped from the IdP token by the provider's `--attribute-mapping` flag.
- **`enabled-for-groups` (Gemini Enterprise) (not recommended):** Evaluates only `google.subject` and `google.group` mappings and ignores any additional user claim mappings in `--claim-mapping` .
- **`scim-usage-unspecified` (default):** Disables SCIM usage on the provider. Google Cloud ignores SCIM claim mappings and uses only the attributes mapped from the IdP token by the provider's `--attribute-mapping` flag. When updating a provider, you can set `--scim-usage=scim-usage-unspecified` or pass `--clear-scim-usage` to disable SCIM usage (reported as `SCIM_USAGE_UNSPECIFIED` in API responses).

### Example mappings for subject consistency

As described in [Supported attributes for claim mapping](https://docs.cloud.google.com/iam/docs/workforce-identity-federation-scim#supported-google-attributes) , the underlying IdP attribute used to populate `google.subject` must be identical across both the provider mapping ( `--attribute-mapping` ) and the SCIM tenant ( `--claim-mapping` ). The following table shows reference examples:

| Google attribute | Workforce identity pool provider mapping    | SCIM tenant mapping (SCIM)          |
|------------------|---------------------------------------------|-------------------------------------|
| `google.subject` | `assertion.oid` (Entra ID)                  | `user.externalId`                   |
| `google.subject` | `assertion.sub` (Okta)                      | `user.externalId`                   |
| `google.subject` | `assertion.preferred_username`              | `user.userName`                     |
| `google.subject` | `assertion.preferred_username.lowerAscii()` | `user.userName.lowerAscii()`        |
| `google.subject` | `assertion.email`                           | `user.emails[0].value`              |
| `google.subject` | `assertion.email.lowerAscii()`              | `user.emails[0].value.lowerAscii()` |

## Supported and unsupported endpoints

The IAM SCIM service ( `iamscim.googleapis.com` ) implements the [SCIM 2.0 protocol (RFC 7644)](https://datatracker.ietf.org/doc/html/rfc7644) and serves requests at your SCIM tenant's `baseUri` :

```
https://iamscim.googleapis.com/v1alpha1/tenants/SCIM_TENANT_UID
```

In this URI, `SCIM_TENANT_UID` is the unique identifier of your SCIM tenant.

The IAM SCIM service supports the following standard SCIM protocol endpoints relative to the tenant `baseUri` :

- `/Users` : manage user resources. Supported operations: `Create` , `Get` , `Update` , `Delete` , `Patch` , and `Put` .

- `/Groups` : manage group resources. Supported operations: `Create` , `Get` , `Update` , `Delete` , and `Patch` . The `PUT` method isn't supported for groups.

- `/Schemas` : retrieve schema information.

- `/ServiceProviderConfig` : retrieve the service provider configuration.

> **Note:** SCIM integration with Okta does not support the **Import Users** and **Import Groups** features from Google Cloud to Okta.

The following SCIM protocol endpoints aren't supported:

- `/Me`

- `/Bulk`

- `/Search`

- `/ResourceTypes`

## Limitations

The following sections describe the limitations and deviations of the Workforce Identity Federation SCIM implementation from the SCIM specifications (RFC 7643 and 7644).

### Protocol feature limitations

- **Filter support:** When you list users or groups using the `/Users` or `/Groups` endpoints, filter expressions only support the `eq` (equals) operator. You can combine multiple `eq` filters with `and` . Other SCIM filter operators, such as `co` (contains) or `sw` (starts with), aren't supported.

- **Pagination:** The IAM SCIM API does not support standard pagination for listing users or groups.

  - `startIndex` : this parameter is always `1` . The API returns up to 100 results regardless of the value that you provide for `startIndex` .

  - `itemsPerPage` : the maximum number of resources that are returned in a single response is 100.

  - `totalResults` : the API does not return the actual total count of matching resources. The `totalResults` field in the response is always equal to the number of items that are returned in that response, with a maximum of 100.

- **Get Group and list Groups without filter:** The `GetGroup` and `ListGroups` APIs return an empty member list. To retrieve members for a specific group, use the `ListGroups` API with a member filter.

- **Non-compliant JSON response with invalid tokens:** Requests that contain an invalid API token return an `HTTP 401` status code from Google Cloud. The response is not valid JSON as required by the SCIM specification.

### SCIM behavior limitations

- **Immutable identifiers:** The values of SCIM attributes that are mapped to `google.subject` or `google.group` are treated as immutable identifiers within Google Cloud. If you need to change these values, you must permanently delete the user or group from your IdP and then recreate it with the new value.

- **Unique and non-empty identifiers:** Google Cloud enforces uniqueness on values mapped to `google.subject` and `google.group` in a SCIM tenant. Syncing mapped attributes that result in duplicate values for `google.subject` or `google.group` fails with an HTTP `409 Conflict` error. Mapped attributes that evaluate to null or empty fail with an HTTP `400 Bad Request` error.

- **Single email requirement:** For successful SCIM synchronization, each user must have exactly one email address of type `work` . Provisioning or updates will fail if your IdP sends multiple emails or if the single email provided is not of type `work` .

- **Case-insensitive transformations:** Limited Common Expression Language (CEL) transformations are supported for SCIM claim mappings. Only `.lowerAscii()` is supported for case-insensitive comparisons for `user.userName` and `user.emails[0].value` .

### Attribute limitations

The following sections describe the attribute support for users, groups, and the enterprise user schema extension.

#### User attributes

The following table lists user attributes and their availability in Workforce Identity Federation claims:

| Attribute           | Sub-attributes                                                                                  | Supported in SCIM Provisioning | Limitations                              | Supported in `--claim-mapping` |
|---------------------|-------------------------------------------------------------------------------------------------|--------------------------------|------------------------------------------|--------------------------------|
| `userName`          | N/A                                                                                             | Yes                            | N/A                                      | Yes                            |
| `name`              | `formatted` , `familyName` , `givenName` , `middleName` , `honorificPrefix` , `honorificSuffix` | Yes                            | N/A                                      | Yes                            |
| `displayName`       | N/A                                                                                             | Yes                            | N/A                                      | Yes                            |
| `nickName`          | N/A                                                                                             | Yes                            | N/A                                      | Yes                            |
| `profileUrl`        | N/A                                                                                             | Yes                            | N/A                                      | Yes                            |
| `title`             | N/A                                                                                             | Yes                            | N/A                                      | Yes                            |
| `userType`          | N/A                                                                                             | Yes                            | N/A                                      | Yes                            |
| `preferredLanguage` | N/A                                                                                             | Yes                            | N/A                                      | Yes                            |
| `locale`            | N/A                                                                                             | Yes                            | N/A                                      | Yes                            |
| `timezone`          | N/A                                                                                             | Yes                            | N/A                                      | Yes                            |
| `active`            | N/A                                                                                             | Yes                            | N/A                                      | Yes                            |
| `password`          | N/A                                                                                             | No                             | N/A                                      | No                             |
| `emails`            | `display` , `type` , `value` , `primary`                                                        | Yes                            | Only the `work` email type is supported. | Yes                            |
| `phoneNumbers`      | `display` , `type` , `value` , `primary`                                                        | Yes                            | N/A                                      | Yes                            |
| `ims`               | `display` , `type` , `value`                                                                    | Yes                            | N/A                                      | Yes                            |
| `photos`            | `display` , `type` , `value`                                                                    | Yes                            | N/A                                      | Yes                            |
| `addresses`         | `formatted` , `streetAddress` , `locality` , `region` , `postalCode` , `country`                | Yes                            | N/A                                      | Yes                            |
| `groups`            | N/A                                                                                             | No                             | N/A                                      | No                             |
| `entitlements`      | `display` , `type` , `value`                                                                    | Yes                            | N/A                                      | Yes                            |
| `roles`             | `type` , `value`                                                                                | Yes                            | `display` isn't supported.               | Yes                            |
| `x509Certificates`  | `type` , `value`                                                                                | Yes                            | `display` isn't supported.               | No                             |

#### Group attributes

The following table lists group attributes and their availability in Workforce Identity Federation claims:

| Attribute     | Supported sub-attributes              | Supported in `--claim-mapping` |
|---------------|---------------------------------------|--------------------------------|
| `displayName` | N/A                                   | Yes                            |
| `externalId`  | N/A                                   | Yes                            |
| `members`     | `value` , `type` , `$ref` , `display` | No                             |

#### Enterprise user schema extension attributes

The following table details the support for the enterprise user schema extension:

| Attribute        | Supported sub-attributes         | Supported in `--claim-mapping`                                                  |
|------------------|----------------------------------|---------------------------------------------------------------------------------|
| `employeeNumber` | N/A                              | Yes                                                                             |
| `costCenter`     | N/A                              | Yes                                                                             |
| `organization`   | N/A                              | Yes                                                                             |
| `division`       | N/A                              | Yes                                                                             |
| `department`     | N/A                              | Yes                                                                             |
| `manager`        | `value` , `$ref` , `displayName` | Yes ( `$ref` is supported in SCIM provisioning only, not in `--claim-mapping` ) |

## What's next

- [Configure SCIM in Microsoft Entra ID](https://docs.cloud.google.com/iam/docs/configure-scim-ms-entra)
- [Configure SCIM in Okta](https://docs.cloud.google.com/iam/docs/configure-scim-okta)
- [Troubleshoot SCIM provisioning](https://docs.cloud.google.com/iam/docs/troubleshooting-workforce-identity-federation#scim-provisioning-errors)
- [IAM SCIM audit logging](https://docs.cloud.google.com/iam/docs/audit-logging/audit-logging-iamscim)
