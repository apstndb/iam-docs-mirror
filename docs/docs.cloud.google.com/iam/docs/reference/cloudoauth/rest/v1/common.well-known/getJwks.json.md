---
name: documents/docs.cloud.google.com/iam/docs/reference/cloudoauth/rest/v1/common.well-known/getJwks.json
uri: https://docs.cloud.google.com/iam/docs/reference/cloudoauth/rest/v1/common.well-known/getJwks.json
title: 'Method: common.well-known.getJwks.json'
description: Fine-grained access control and visibility for centrally managing cloud resources.
data_source: docs.cloud.google.com
---

- [HTTP request](https://docs.cloud.google.com/iam/docs/reference/cloudoauth/rest/v1/common.well-known/getJwks.json#body.HTTP_TEMPLATE)
- [Query parameters](https://docs.cloud.google.com/iam/docs/reference/cloudoauth/rest/v1/common.well-known/getJwks.json#body.QUERY_PARAMETERS)
- [Request body](https://docs.cloud.google.com/iam/docs/reference/cloudoauth/rest/v1/common.well-known/getJwks.json#body.request_body)
- [Response body](https://docs.cloud.google.com/iam/docs/reference/cloudoauth/rest/v1/common.well-known/getJwks.json#body.response_body)
- [Try it!](https://docs.cloud.google.com/iam/docs/reference/cloudoauth/rest/v1/common.well-known/getJwks.json#try-it)

Returns the JSON Web Key Set (JWKS) containing public keys for token validation.

### HTTP request

`GET https://cloudoauth.googleapis.com/v1/common/.well-known/jwks.json`

The URL uses [gRPC Transcoding](https://google.aip.dev/127) syntax.

### Query parameters

| Parameters |                                                                                                                                  |
|------------|----------------------------------------------------------------------------------------------------------------------------------|
| `parent`   | `string` Optional. The parent organization resource for which JWKS is being fetched. Format: `organizations/{organization_id}` . |

### Request body

The request body must be empty.

### Response body

If successful, the response body contains an instance of [`Jwks`](https://docs.cloud.google.com/iam/docs/reference/cloudoauth/rest/v1/Jwks) .
