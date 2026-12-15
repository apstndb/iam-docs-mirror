---
name: documents/docs.cloud.google.com/iam/docs/audit-logging/examples-workforce-identity
uri: https://docs.cloud.google.com/iam/docs/audit-logging/examples-workforce-identity
title: Example logs for Workforce Identity Federation
description: Fine-grained access control and visibility for centrally managing cloud resources.
data_source: docs.cloud.google.com
---

[Workforce Identity Federation](https://docs.cloud.google.com/iam/docs/configuring-workforce-identity-federation) lets you grant third-party identities access to Google Cloud resources without using a service account key. When you use Workforce Identity Federation, you can review the generated audit logs to monitor workforce pool management, token exchanges, federated sign-in events, and Google Cloud API calls. Each example shows only the most relevant fields in the log entries.

For more information about enabling and viewing audit logs, see [IAM audit logging](https://docs.cloud.google.com/iam/docs/audit-logging) .

## Audit log configuration

IAM can generate audit logs when you create and manage workforce pools. To enable audit logs when managing workforce pools, you must [enable audit logs for Data Access activity](https://docs.cloud.google.com/iam/docs/audit-logging#enabling_audit_logging) for the following API:

- Identity and Access Management (IAM) API (enable log type "Admin Read")

To configure audit logs for the token exchange process or Google Cloud console (federated) sign-in, you must also [enable audit logs for Data Access activity](https://docs.cloud.google.com/iam/docs/audit-logging#enabling_audit_logging) for the following APIs:

- Security Token Service (enable log type "Admin Read")
- Cloud OAuth API (enable log type "Admin Read")

> **Note:** The audit logs are generated at the organization level.

## Logs for creating a workforce pool

The following example shows a log entry for creating a workforce pool. In this example, the user `sam@example.com` created a workforce pool with the ID `my-pool` under the organization with the ID `123456789012` .

```json
{
  "logName": "organizations/123456789012/logs/cloudaudit.googleapis.com%2Factivity",
  "protoPayload": {
    "@type": "type.googleapis.com/google.cloud.audit.AuditLog",
    "authenticationInfo": {
      "principalEmail": "sam@example.com",
    },
    "methodName": "google.iam.admin.v1.WorkforcePools.CreateWorkforcePool",
    "resourceName": "locations/global/workforcePools/my-pool",
    "serviceName": "iam.googleapis.com",
    "request": {
      "@type": "type.googleapis.com/google.iam.admin.v1.CreateWorkforcePoolRequest",
      "workforcePool": {
        "parent": "organizations/123456789012"
      },
      "workforcePoolId": "my-pool"
    }
  },
  "resource": {
    "type": "audited_resource"
  }
}
```

## Logs for exchanging an IdP token for a federated token

After you set up your workforce identity pool and workforce identity pool provider, you can create a token for your identity provider (IdP) and exchange it for a federated token.

After you enable Cloud Audit Logs for Data Access activity, IAM generates an audit log entry each time a principal exchanges a token. The log entry includes the following fields:

- `protoPayload.authenticationInfo.principalSubject` : The subject of the IdP token.
  - For OIDC IdPs, this field contains the value of the `sub` , or subject, claim from the OIDC token.
  - For SAML IdPs, this field contains the value of the `NameID` sub-attribute of the `Subject` attribute in the SAML assertion.

- `protoPayload.metadata.mapped_principal` : The subject of the token, using IAM syntax to identify the principal:

  ```
  principal://iam.googleapis.com/locations/global/workforcePools/POOL_ID/subject/IDENTIFIER
  ```

- `protoPayload.resourceName` : The workforce pool provider that the token is associated with.

### Successful token exchange with Security Token Service

The following example shows an audit log entry for a request to exchange a token using Security Token Service ( `sts.googleapis.com` ). In this example, an OIDC token is exchanged for a federated token:

```json
{
  "logName": "organizations/123456789012/logs/cloudaudit.googleapis.com%2Fdata_access",
  "protoPayload": {
    "@type": "type.googleapis.com/google.cloud.audit.AuditLog",
    "authenticationInfo": {
      "principalSubject": "b6112abb-5791-4507-adb5-7e8cc306eb2e"
    },
    "metadata": {
      "mapped_principal": "principal://iam.googleapis.com/locations/global/workforcePools/oidc-pool/subject/a1234bcd-5678-9012-efa3-4b5cd678ef9a"
    },
    "methodName": "google.identity.sts.v1.SecurityTokenService.ExchangeToken",
    "resourceName": "locations/global/workforcePools/oidc-pool/providers/oidc-provider",
    "serviceName": "sts.googleapis.com",
    "request": {
      "@type": "type.googleapis.com/google.identity.sts.v1.SecurityTokenService.ExchangeTokenRequest",
      "audience": "//iam.googleapis.com/locations/global/workforcePools/oidc-pool/providers/oidc-provider",
      "grantType": "urn:ietf:params:oauth:grant-type:token-exchange",
      "requestedTokenType": "urn:ietf:params:oauth:token-type:access_token",
      "subjectTokenType": "urn:ietf:params:oauth:token-type:id_token"
    }
  },
  "resource": {
    "type": "audited_resource"
  }
}
```

### Failed token exchange: Too many groups

The following example log describes a token exchange that failed because the number of groups exceeded the maximum of 400.

To log attributes that are received by Workforce Identity Federation, you must enable detailed audit logging when you create your workforce identity pool provider.

To learn how to troubleshoot attribute mapping errors with detailed audit logging, see [General attribute mapping errors](https://docs.cloud.google.com/iam/docs/troubleshooting-workforce-identity-federation#general-attribute-mapping-errors) .

In the following example, `mappedAttributes` contains attributes that were received from the IdP, including a list of groups. In this case, the number of groups exceeded the Workforce Identity Federation limit.

```
{
  "protoPayload": {
    "@type": "type.googleapis.com/google.cloud.audit.AuditLog",
    "status": {
      "code": 3,
      "message": "The current count of 800 mapped attribute google.groups exceeds the 400 count limit. Either modify your attribute mapping or the incoming assertion to produce a mapped attribute that is less than 400."
    },
    "authenticationInfo": {
      "principalSubject": "3Kn-kJQal4N-WXVjxMqcOF1tQcCdBliu97lV-2P-Khc"
    },
    "requestMetadata": {
      "callerIp": "2601:647:4680:9140:9d68:88c9:cab9:a908",
      "callerSuppliedUserAgent": "Mozilla/5.0 (Macintosh; Intel Mac OS X 10_15_7) AppleWebKit/537.36 (KHTML, like Gecko) Chrome/135.0.0.0 Safari/537.36",
      "requestAttributes": {
        "time": "2025-04-09T18:32:34.979311Z",
        "auth": {}
      },
      "destinationAttributes": {}
    },
    "serviceName": "sts.googleapis.com",
    "methodName": "google.identity.sts.SecurityTokenService.WebSignIn",
    "authorizationInfo": [
      {
        "permission": "sts.identityProviders.checkLogging",
        "granted": false,
        "permissionType": "ADMIN_READ"
      }
    ],
    "resourceName": "locations/global/workforcePools/my-pool/providers/my-provider",
    "request": {
      "@type": "type.googleapis.com/google.identity.sts.SecurityTokenService.WebSignInRequest",
      "provider": "//iam.googleapis.com/locations/global/workforcePools/my-pool/providers/my-provider",
      "host": "auth-staging.corp.cloud.google"
    },
    "metadata": {
      "mappedAttributes": {
        "google.subject": "3Nk-kJQal4N-WXVjxMqcOF1tQcCdBliu97lV-2P-Khc",
        "google.providerId": "my-provider-id",
        "google.groups": "[group-claim-1, group-claim-2, ..., group-claim-800]"
      }
    }
  },
  "insertId": "-llnhbmck3a",
  "resource": {
    "type": "audited_resource",
    "labels": {
      "service": "sts.googleapis.com",
      "method": "google.identity.sts.SecurityTokenService.WebSignIn"
    }
  },
  "timestamp": "2025-04-09T18:32:34.208412Z",
  "severity": "ERROR",
  "logName": "organizations/123456789012/logs/cloudaudit.googleapis.com%2Fdata_access",
  "receiveTimestamp": "2025-04-09T18:32:35.059811619Z"
}
```

## Logs for signed and encrypted SAML assertions

This section describes the Cloud Audit Logs log entries that Security Token Service creates when it attempts to verify signed SAML assertions or decrypt encrypted assertions that are sent from your IdP.

For Workforce Identity Federation, the pertinent log entry looks similar to the following:

```
"keyInfo": [
  {
    "use": "verify"
    "fingerprint": "3C:B2:47:F8:A5:9A:8A:52:BD:1C:BC:96:B5:45:C1:8D:A7:F1:73:2D"
  },
  {
    "use": "decrypt"
    "resourceName": "//iam.googleapis.com/locations/global/workforcePools/WORKFORCE_POOL_NAME/providers/PROVIDER_NAME/keys/KEY_NAME"
  }
]
```

This output includes the following values:

- `fingerprint` : the hexadecimal representation of the SHA-256 hash of the X.509 certificate that was used to verify the signature on the SAML credential. The X.509 certificate is extracted from the SAML XML metadata that is attached to the workforce identity pool provider.
- `resourceName` : the resource name of the workforce identity pool provider key that was used to decrypt the encrypted SAML assertion. This field is present only if identity federation receives an encrypted SAML response from your IdP.

## Logs for calling Google Cloud APIs with the federated token

After you exchange the IdP's token for a federated token, you can use the federated token to call Google Cloud APIs. Some of the methods you call might generate audit logs.

The following example shows an audit log entry for a request to list the Cloud Storage buckets in a project using a federated token.

```json
{
  "logName": "projects/my-project/logs/cloudaudit.googleapis.com%2Fdata_access",
  "protoPayload": {
    "@type": "type.googleapis.com/google.cloud.audit.AuditLog",
    "authenticationInfo": {
      "principalSubject": "principal://iam.googleapis.com/locations/global/workforcePools/oidc-pool/subject/kalani@altostrat.com"
    },
    "methodName": "storage.buckets.list",
    "serviceName": "storage.googleapis.com",
  },
  "resource": {
    "type": "gcs_bucket"
  }
}
```

## Logs for Google Cloud console (federated) sign-in

After you [set up your workforce identity pools](https://docs.cloud.google.com/iam/docs/manage-workforce-identity-pools-providers) and their IdPs, users can sign in to Google Cloud using [console (federated)](https://docs.cloud.google.com/iam/docs/workforce-console-sso) .

### Logs for successful sign-in

This section provides an example Cloud Audit Logs entry that is logged as a result of a successful sign-in. In this example, the user, `user@example.com` , signs in using a provider `locations/global/workforcePools/my-pool/providers/my-provider` . In this case, the following Cloud Audit Logs entry is generated:

```json
{
  "logName": "organizations/my-organization-id/logs/cloudaudit.googleapis.com%2Fdata_access",
  "protoPayload": {
    "@type": "type.googleapis.com/google.cloud.audit.AuditLog",
    "authenticationInfo": {
      "principalSubject": "user@example.com",
    },
    "serviceName": "sts.googleapis.com",
    "methodName": "google.identity.sts.SecurityTokenService.WebSignIn",
    "resourceName": "locations/global/workforcePools/my-pool/providers/my-provider",
    "request": {
      "@type": "type.googleapis.com/google.identity.sts.SecurityTokenService.WebSignInRequest",
      "provider": "//iam.googleapis.com/locations/global/workforcePools/my-pool/providers/my-provider",
      "continueUrl": "https://console.cloud.google",
      "host": "http://auth.cloud.google",
    },
    "metadata": {
       "mappedPrincipal": "principal://iam.googleapis.com/locations/global/workforcePools/my-pool/subject/user@example.com",
    }
  },
  "resource": {
    "type": "audited_resource",
    "labels": {
      "service": "sts.googleapis.com",
      "method": "google.identity.sts.SecurityTokenService.WebSignIn",
    }
  },
}
```

The Cloud Audit Logs entry for SAML providers can additionally contain signing key information in the metadata field.

```json
{
  "metadata": {
    "mappedPrincipal": "principal://iam.googleapis.com/locations/global/workforcePools/my-pool/subject/user@example.com",
    "keyInfo": [
      {
        "use": "verify",
        "fingerprint": "AE:CK:LM:EF:LK:OG:EH:IJ:KN:AL:OM:AD:NO",
      }
    ],
  }
}
```

### Logs for failed sign-in

This section provides an example Cloud Audit Logs entry that is logged as a result of a failed sign-in. In this example, the user, `user@example.com` attempts to sign in using a provider `locations/global/workforcePools/my-pool/providers/my-provider` but is denied access due to an attribute condition not being satisfied. In this case, the following Cloud Audit Logs entry is generated:

```json
{
  "logName": "organizations/my-organization-id/logs/cloudaudit.googleapis.com%2Fdata_access",
  "protoPayload": {
    "@type": "type.googleapis.com/google.cloud.audit.AuditLog",
    "authenticationInfo": {
      "principalSubject": "user@example.com",
    },
    "status": {
      "code": 3,
      "message": "The given credential is rejected by the attribute condition.",
    },
    "serviceName": "sts.googleapis.com",
    "methodName": "google.identity.sts.SecurityTokenService.WebSignIn",
    "resourceName": "locations/global/workforcePools/my-pool/subject/user@example.com",
    "request": {
      "@type": "type.googleapis.com/google.identity.sts.SecurityTokenService.WebSignInRequest",
      "provider": "//iam.googleapis.com/locations/global/workforcePools/my-pool/providers/my-provider",
      "host": "http://auth.cloud.google",
    },
    "metadata": {
      "mappedPrincipal": "principal://iam.googleapis.com/locations/global/workforcePools/my-pool/subject/user@example.com",
    }
  },
  "resource": {
    "type": "audited_resource",
    "labels": {
      "service": "sts.googleapis.com",
      "method": "google.identity.sts.SecurityTokenService.WebSignIn",
    }
  },
}
```

> **Note:** Failed sign-in attempts are logged only for the cases where we were able to parse your Identity provider's response.

### Logs for sign-out

This section provides an example Cloud Audit Logs entry that is logged as a result of a sign-out event. In this example, the user, `user@example.com` , who is signed in using a provider `locations/global/workforcePools/my-pool/providers/my-provider` initiates a sign-out. In this case, the following Cloud Audit Logs entry is generated:

> **Note:** The Cloud Audit Logs entry is written only for the initiator of the sign-out action.

```json
{
  "logName": "organizations/my-organization-id/logs/cloudaudit.googleapis.com%2Fdata_access",
  "protoPayload": {
    "@type": "type.googleapis.com/google.cloud.audit.AuditLog",
    "authenticationInfo": {
      "principalSubject": "user@example.com",
    },
    "serviceName": "sts.googleapis.com",
    "methodName": "google.identity.sts.SecurityTokenService.WebSignOut",
    "resourceName": "locations/global/workforcePools/my-pool/providers/my-provider",
    "request": {
      "@type": "type.googleapis.com/google.identity.sts.SecurityTokenService.WebSignOutRequest",
      "provider": "//iam.googleapis.com/locations/global/workforcePools/my-pool/providers/my-provider",
      "host": "http://auth.cloud.google"
    },
    "metadata": {
      "mappedPrincipal": "principal://iam.googleapis.com/locations/global/workforcePools/my-pool/subject/user@example.com",
    }
  },
  "resource": {
    "type": "audited_resource",
    "labels": {
      "service": "sts.googleapis.com",
      "method": "google.identity.sts.SecurityTokenService.WebSignOut"
    }
  },
}
```

## Logs for signing in with OAuth flow

After you set up your workforce identity pool and workforce identity pool provider, you can access Google Cloud resources by using the OAuth flow.

After you enable Cloud Audit Logs for Data Access audit logs activity, IAM generates an audit log entry each time a principal uses the OAuth flow to sign in. The log entry includes the following fields:

- `protoPayload.authenticationInfo.principalSubject` : The subject of the IdP token.
  - For OIDC IdPs, this field contains the value of the `sub` , or subject, claim from the OIDC token.
  - For SAML IdPs, this field contains the value of the `NameID` sub-attribute of the `Subject` attribute in the SAML assertion.

- `protoPayload.metadata.mapped_principal` : The subject of the token, using IAM syntax to identify the principal:

  ```
  principal://iam.googleapis.com/locations/global/workforcePools/POOL_ID/subject/IDENTIFIER
  ```

- `protoPayload.resourceName` : The workforce pool provider that the token is associated with.

The following example shows an audit log entry for a request to exchange a token. In this example, the principal is federated by using an OIDC provider:

```json
{
  "logName": "organizations/123456789012/logs/cloudaudit.googleapis.com%2Fdata_access",
  "protoPayload": {
    "@type": "type.googleapis.com/google.cloud.audit.AuditLog",
    "authenticationInfo": {
      "principalSubject": "b6112abb-5791-4507-adb5-7e8cc306eb2e"
    },
    "metadata": {
      "mapped_principal": "principal://iam.googleapis.com/locations/global/workforcePools/POOL_ID/subject/IDENTIFIER"
    },
    "methodName": "google.identity.sts.v1.SecurityTokenService.ExchangeOauthToken",
    "resourceName": "locations/global/workforcePools/POOL_ID/providers/WORKFORCE_PROVIDER_ID",
    "serviceName": "sts.googleapis.com",
    "request": {
      "@type": "type.googleapis.com/google.identity.sts.v1.SecurityTokenService.ExchangeOauthTokenRequest",
      "grantType": "authorization_code",
    }
  },
  "resource": {
    "type": "audited_resource"
  }
}
```

## Logs for extended session length and background attribute refresh

When you configure [extended session length](https://docs.cloud.google.com/access-context-manager/docs/extended-session-length-for-workforce-identity-federation) for Workforce Identity Federation, Google Cloud writes the following logs:

- Cloud Audit Logs Data Access audit logs during OAuth sign-in and token exchange.
- Platform logs in Cloud Logging when refreshing user attributes in the background.

For troubleshooting guidance, see [Extended session length and background attribute refresh errors](https://docs.cloud.google.com/iam/docs/troubleshooting-workforce-identity-federation#extended-session-length-errors) .

The following sections describe these logs in more detail and provide example log entries.

### Logs for OAuth sign-in when Google Cloud doesn't extend the session

Even when a session length policy in an Access Context Manager `GcpUserAccessBinding` resource matches an OAuth sign-in request, Google Cloud might not grant an extended session. When Google Cloud can't grant the extended session, Security Token Service ( `sts.googleapis.com` ) logs the reason in the `protoPayload.metadata.extendedSessionNotProvidedReason` field of the Data Access audit log entry for `OauthSignIn` . The reason is typically either the configuration of the workforce identity pool provider or a missing IdP refresh token. For example, the following audit log entry reports that Google Cloud didn't grant an extended session because a refresh token is missing:

```json
{
  "protoPayload": {
    "@type": "type.googleapis.com/google.cloud.audit.AuditLog",
    "status": {},
    "authenticationInfo": {
      "principalSubject": "eb532265-7206-4479-a6f6-44f08d6b2f0b"
    },
    "requestMetadata": {
      "callerIp": "203.0.113.10",
      "callerSuppliedUserAgent": "Mozilla/5.0"
    },
    "serviceName": "sts.googleapis.com",
    "methodName": "google.identity.sts.SecurityTokenService.OauthSignIn",
    "authorizationInfo": [
      {
        "resource": "locations/global/workforcePools/my-pool/providers/my-oidc-provider",
        "permission": "sts.identityProviders.checkLogging",
        "granted": true
      }
    ],
    "resourceName": "locations/global/workforcePools/my-pool/providers/my-oidc-provider",
    "request": {
      "@type": "type.googleapis.com/google.identity.sts.SecurityTokenService.OauthSignInRequest",
      "provider": "//iam.googleapis.com/locations/global/workforcePools/my-pool/providers/my-oidc-provider"
    },
    "metadata": {
      "@type": "type.googleapis.com/google.protobuf.Struct",
      "clientDisplayName": "Gemini Enterprise mobile Android",
      "clientId": "1234567890-example.apps.googleusercontent.com",
      "extendedSessionNotProvidedReason": "Google Cloud didn't apply the extended session length policy because the external identity provider didn't return an OAuth refresh token. Add the 'offline_access' scope to the workforce identity pool provider's 'additionalScopes' field and enable offline access in the external identity provider. For more information, see https://cloud.google.com/access-context-manager/docs/extended-session-length-for-workforce-identity-federation.",
      "mappedPrincipal": "principal://iam.googleapis.com/locations/global/workforcePools/my-pool/subject/alex@example.com",
      "requestedScopes": [
        "openid",
        "offline_access",
        "https://www.googleapis.com/auth/cloud-platform"
      ]
    }
  },
  "insertId": "7c6b5a4d3e",
  "resource": {
    "type": "audited_resource",
    "labels": {
      "method": "google.identity.sts.SecurityTokenService.OauthSignIn",
      "service": "sts.googleapis.com"
    }
  },
  "timestamp": "2026-10-23T08:00:00.000000000Z",
  "severity": "INFO",
  "logName": "organizations/123456789012/logs/cloudaudit.googleapis.com%2Fdata_access",
  "receiveTimestamp": "2026-10-23T08:00:00.500000000Z"
}
```

### Logs for OAuth token exchange with extended session length

When an authorization code or refresh token is exchanged and a refresh token is issued for an extended session, the Data Access audit log entry for `ExchangeOauthToken` includes the `protoPayload.metadata.refresh_token_expire_time` field. This field indicates when the extended session expires, as shown in the following example:

```json
{
  "protoPayload": {
    "@type": "type.googleapis.com/google.cloud.audit.AuditLog",
    "status": {},
    "authenticationInfo": {
      "principalSubject": "alex@example.com"
    },
    "requestMetadata": {
      "callerIp": "203.0.113.10",
      "callerSuppliedUserAgent": "Mozilla/5.0"
    },
    "serviceName": "sts.googleapis.com",
    "methodName": "google.identity.sts.v1.SecurityTokenService.ExchangeOauthToken",
    "authorizationInfo": [
      {
        "resource": "locations/global/workforcePools/my-pool/providers/my-oidc-provider",
        "permission": "sts.identityProviders.checkLogging",
        "granted": true
      }
    ],
    "resourceName": "locations/global/workforcePools/my-pool/providers/my-oidc-provider",
    "metadata": {
      "@type": "type.googleapis.com/google.protobuf.Struct",
      "client_id": "1234567890-example.apps.googleusercontent.com",
      "client_display_name": "Gemini Enterprise mobile Android",
      "mapped_principal": "principal://iam.googleapis.com/locations/global/workforcePools/my-pool/subject/alex@example.com",
      "refresh_token_expire_time": "2027-01-21T08:00:00Z",
      "requested_scopes": [
        "openid",
        "offline_access",
        "https://www.googleapis.com/auth/cloud-platform"
      ]
    }
  },
  "insertId": "1a2b3c4d5e",
  "resource": {
    "type": "audited_resource",
    "labels": {
      "method": "google.identity.sts.v1.SecurityTokenService.ExchangeOauthToken",
      "service": "sts.googleapis.com"
    }
  },
  "timestamp": "2026-10-23T08:00:01.000000000Z",
  "severity": "INFO",
  "logName": "organizations/123456789012/logs/cloudaudit.googleapis.com%2Fdata_access",
  "receiveTimestamp": "2026-10-23T08:00:01.500000000Z"
}
```

### Platform logs for background attribute refresh

For OIDC workforce identity pool providers that use background attribute refresh, Workforce Identity Federation writes `WorkforcePoolAttributeSyncEventLog` platform log entries to the `iam.googleapis.com/workforce_pool_attribute_sync` log on the `iam.googleapis.com/WorkforcePoolProvider` monitored resource.

#### Failed background attribute refresh

Workforce Identity Federation writes a `severity=ERROR` platform log entry whenever a background attribute refresh fails for one of the following reasons:

- An expired IdP refresh token
- An unreachable IdP endpoint
- A provider misconfiguration
- An attribute mapping error

The following example shows a platform log entry for a failed background attribute refresh:

```json
{
  "insertId": "9f8e7d6c5b",
  "jsonPayload": {
    "@type": "type.googleapis.com/google.iam.admin.v1.WorkforcePoolAttributeSyncEventLog",
    "failureReason": "IDP_REFRESH_TOKEN_EXHAUSTED_OR_EXPIRED",
    "message": "Workforce Identity Federation couldn't refresh user attributes because the OAuth refresh token from the external identity provider expired or was revoked. Ask the user to sign in again to establish a new session. For more information, see https://cloud.google.com/iam/docs/configuring-workforce-identity-federation.",
    "subject": "alex@example.com"
  },
  "resource": {
    "type": "iam.googleapis.com/WorkforcePoolProvider",
    "labels": {
      "location": "global",
      "pool_id": "my-pool",
      "provider_id": "my-oidc-provider",
      "resource_container": "organizations/123456789012"
    }
  },
  "timestamp": "2026-10-23T20:00:00.000000000Z",
  "severity": "ERROR",
  "logName": "organizations/123456789012/logs/iam.googleapis.com%2Fworkforce_pool_attribute_sync",
  "receiveTimestamp": "2026-10-23T20:00:00.250000000Z"
}
```

#### Successful background attribute refresh

When you enable detailed audit logging ( `--detailed-audit-logging` ) on the workforce identity pool provider, Workforce Identity Federation writes a `severity=INFO` platform log entry that contains the updated attributes each time a background attribute refresh succeeds:

```json
{
  "insertId": "4b3a2c1d0e",
  "jsonPayload": {
    "@type": "type.googleapis.com/google.iam.admin.v1.WorkforcePoolAttributeSyncEventLog",
    "message": "Workforce Identity Federation refreshed the user attributes from the external identity provider. Updated attributes: {\"google\":{\"display_name\":\"Alex Rivera\",\"groups\":[\"analysts\",\"eng\"],\"subject\":\"alex@example.com\"}}",
    "subject": "alex@example.com"
  },
  "resource": {
    "type": "iam.googleapis.com/WorkforcePoolProvider",
    "labels": {
      "location": "global",
      "pool_id": "my-pool",
      "provider_id": "my-oidc-provider",
      "resource_container": "organizations/123456789012"
    }
  },
  "timestamp": "2026-10-23T20:00:00.000000000Z",
  "severity": "INFO",
  "logName": "organizations/123456789012/logs/iam.googleapis.com%2Fworkforce_pool_attribute_sync",
  "receiveTimestamp": "2026-10-23T20:00:00.250000000Z"
}
```

## What's next

- [Configure and view the audit logs](https://docs.cloud.google.com/iam/docs/audit-logging) for IAM.
- Get more information about [Cloud Audit Logs](https://docs.cloud.google.com/logging/docs/audit) .
- Set up [Workforce Identity Federation](https://docs.cloud.google.com/iam/docs/configuring-workforce-identity-federation) using workforce identity pools.
