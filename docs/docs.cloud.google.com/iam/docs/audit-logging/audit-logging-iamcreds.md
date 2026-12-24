---
name: documents/docs.cloud.google.com/iam/docs/audit-logging/audit-logging-iamcreds
uri: https://docs.cloud.google.com/iam/docs/audit-logging/audit-logging-iamcreds
title: Service Account Credentials audit logging
description: Fine-grained access control and visibility for centrally managing cloud resources.
data_source: docs.cloud.google.com
---

Cloud Audit Logs for Service Account Credentials let you track administrative and data-access operations on your resources to help you monitor access and configuration changes. You can query these logs in the Logs Explorer and check which Service Account Credentials API methods generate Cloud Audit Logs.

For more information about Cloud Audit Logs, see the following documents:

- [Types of audit logs](https://docs.cloud.google.com/logging/docs/audit#types)
- [Audit log entry structure](https://docs.cloud.google.com/logging/docs/audit#audit_log_entry_structure)
- [Storing and routing audit logs](https://docs.cloud.google.com/logging/docs/audit#storing_and_routing_audit_logs)
- [Cloud Logging pricing summary](https://docs.cloud.google.com/stackdriver/pricing#logs-pricing-summary)
- [Enable Data Access audit logs](https://docs.cloud.google.com/logging/docs/audit/configure-data-access)

> **Note:** Data Access audit logs for the following Service Account Credentials methods are enabled by default and can't be disabled using IAM `AuditConfig` : `GenerateAccessToken` , `GenerateIdToken` , `SignBlob` , `SignJwt` . To exclude these logs from being ingested into Cloud Logging, add an [exclusion filter](https://docs.cloud.google.com/logging/docs/routing/overview#exclusions) to your `_Default` sink.

## Notes

You can't configure opt-in Data Access audit logs for this service independently. To enable opt-in IAM permission-check Data Access audit logs for this service, enable Data Access audit logs for the IAM API ( `iam.googleapis.com` ) or for all services.

## Service name

To view the Service Account Credentials audit logs, do the following:

1.  In the Google Cloud console, go to the Logs Explorer page:

2.  Copy and paste the following query into the **Query** field of the Logs Explorer, and then click **Run query** .

    ```
    protoPayload.serviceName="iamcredentials.googleapis.com"
    ```

## Methods by permission type

Each IAM permission has a `type` property, whose value is an enum that can be one of four values: `ADMIN_READ` , `ADMIN_WRITE` , `DATA_READ` , or `DATA_WRITE` . When you call a method, Service Account Credentials generates an audit log whose category is dependent on the `type` property of the permission required to perform the method. Methods that require an IAM permission with the `type` property value of `DATA_READ` , `DATA_WRITE` , or `ADMIN_READ` generate [Data Access](https://docs.cloud.google.com/logging/docs/audit#data-access) audit logs. Methods that require an IAM permission with the `type` property value of `ADMIN_WRITE` generate [Admin Activity](https://docs.cloud.google.com/logging/docs/audit#admin-activity) audit logs.

API methods in the following list that are marked with (LRO) are long-running operations (LROs). These methods usually generate two audit log entries: one when the operation starts and another when it ends. For more information see [Audit logs for long-running operations](https://docs.cloud.google.com/logging/docs/audit/understanding-audit-logs#lro) .

API methods marked with (enabled by default) generate Data Access audit logs automatically and can't be disabled using IAM `AuditConfig` .

| Permission type | Methods                                                                                                                                          |
|-----------------|--------------------------------------------------------------------------------------------------------------------------------------------------|
| `ADMIN_READ`    | `GenerateAccessToken` (enabled by default) `GenerateIdToken` (enabled by default) `SignBlob` (enabled by default) `SignJwt` (enabled by default) |

## API interface audit logs

For information about how and which permissions are evaluated for each method, see the Identity and Access Management documentation for Service Account Credentials.

### `google.iam.credentials.v1.IAMCredentials`

The following audit logs are associated with methods belonging to `google.iam.credentials.v1.IAMCredentials` .

#### `GenerateAccessToken`

- **Method** : `GenerateAccessToken`  
- **Audit log type** : [Data access](https://docs.cloud.google.com/logging/docs/audit#data-access) (enabled by default; cannot be disabled via IAM)  
- **Permissions** :
  - `iam.serviceAccounts.getAccessToken - ADMIN_READ`
- **Method is a long-running or streaming operation** : No.  
- **Filter for this method** : `protoPayload.methodName="GenerateAccessToken"`  

#### `GenerateIdToken`

- **Method** : `GenerateIdToken`  
- **Audit log type** : [Data access](https://docs.cloud.google.com/logging/docs/audit#data-access) (enabled by default; cannot be disabled via IAM)  
- **Permissions** :
  - `iam.serviceAccounts.getOpenIdToken - ADMIN_READ`
- **Method is a long-running or streaming operation** : No.  
- **Filter for this method** : `protoPayload.methodName="GenerateIdToken"`  

#### `SignBlob`

- **Method** : `SignBlob`  
- **Audit log type** : [Data access](https://docs.cloud.google.com/logging/docs/audit#data-access) (enabled by default; cannot be disabled via IAM)  
- **Permissions** :
  - `iam.serviceAccounts.signBlob - ADMIN_READ`
- **Method is a long-running or streaming operation** : No.  
- **Filter for this method** : `protoPayload.methodName="SignBlob"`  

#### `SignJwt`

- **Method** : `SignJwt`  
- **Audit log type** : [Data access](https://docs.cloud.google.com/logging/docs/audit#data-access) (enabled by default; cannot be disabled via IAM)  
- **Permissions** :
  - `iam.serviceAccounts.signJwt - ADMIN_READ`
- **Method is a long-running or streaming operation** : No.  
- **Filter for this method** : `protoPayload.methodName="SignJwt"`
