---
name: documents/docs.cloud.google.com/iam/docs/agent-identity-locations
uri: https://docs.cloud.google.com/iam/docs/agent-identity-locations
title: Agent Identity locations
description: Review the regions, multi-regions, and regional endpoints where Agent Identity and the auth manager are available.
data_source: docs.cloud.google.com
---

Agent Identity and its auth manager let you deploy resources in specific regions and multi-regions to help meet your latency, availability, and data residency requirements. You can also route traffic to [regional and multi-regional endpoints](https://docs.cloud.google.com/iam/docs/configure-regional-endpoints) for the `agentidentity.googleapis.com` and `agentidentitycredentials.googleapis.com` services.

For more information about regions and zones, see [Geography and regions](https://docs.cloud.google.com/docs/geography-and-regions) .

## Supported regions

Agent Identity and its auth providers are available in the following regions.

### Americas

| Region name               | Location          | Launch stage             | [Regional endpoint support](https://docs.cloud.google.com/iam/docs/configure-regional-endpoints) |
|---------------------------|-------------------|--------------------------|--------------------------------------------------------------------------------------------------|
| `us-central1`             | Iowa              | Generally Available (GA) | Yes                                                                                              |
| `us-east1`                | South Carolina    | Generally Available (GA) | Yes                                                                                              |
| `us-east4`                | Northern Virginia | Generally Available (GA) | Yes                                                                                              |
| `us-east7`                | Alabama           | Preview                  | Yes                                                                                              |
| `us-west1`                | Oregon            | Generally Available (GA) | Yes                                                                                              |
| `us-west8`                | Nevada            | Preview                  | Yes                                                                                              |
| `northamerica-northeast1` | Montréal          | Generally Available (GA) | No                                                                                               |
| `northamerica-northeast2` | Toronto           | Generally Available (GA) | No                                                                                               |
| `southamerica-east1`      | São Paulo         | Generally Available (GA) | No                                                                                               |

### Europe and the Middle East

| Region name         | Location    | Launch stage             | [Regional endpoint support](https://docs.cloud.google.com/iam/docs/configure-regional-endpoints) |
|---------------------|-------------|--------------------------|--------------------------------------------------------------------------------------------------|
| `europe-west1`      | Belgium     | Generally Available (GA) | No                                                                                               |
| `europe-west2`      | London      | Generally Available (GA) | No                                                                                               |
| `europe-west3`      | Frankfurt   | Generally Available (GA) | No                                                                                               |
| `europe-west4`      | Netherlands | Generally Available (GA) | No                                                                                               |
| `europe-west6`      | Zurich      | Preview                  | No                                                                                               |
| `europe-west8`      | Milan       | Preview                  | No                                                                                               |
| `europe-southwest1` | Madrid      | Generally Available (GA) | No                                                                                               |
| `me-west1`          | Tel Aviv    | Generally Available (GA) | No                                                                                               |

### Asia Pacific

| Region name            | Location  | Launch stage             | [Regional endpoint support](https://docs.cloud.google.com/iam/docs/configure-regional-endpoints) |
|------------------------|-----------|--------------------------|--------------------------------------------------------------------------------------------------|
| `asia-east1`           | Taiwan    | Generally Available (GA) | No                                                                                               |
| `asia-east2`           | Hong Kong | Generally Available (GA) | No                                                                                               |
| `asia-northeast1`      | Tokyo     | Generally Available (GA) | No                                                                                               |
| `asia-northeast3`      | Seoul     | Generally Available (GA) | No                                                                                               |
| `asia-south1`          | Mumbai    | Generally Available (GA) | No                                                                                               |
| `asia-south2`          | Delhi     | Generally Available (GA) | No                                                                                               |
| `asia-southeast1`      | Singapore | Generally Available (GA) | No                                                                                               |
| `asia-southeast2`      | Jakarta   | Generally Available (GA) | No                                                                                               |
| `australia-southeast2` | Melbourne | Generally Available (GA) | No                                                                                               |

## Supported multi-regions

Agent Identity and its auth providers are available in the following multi-regions.

| Multi-region name | Location                           | Launch stage             | [Multi-regional endpoint support](https://docs.cloud.google.com/iam/docs/configure-regional-endpoints) |
|-------------------|------------------------------------|--------------------------|--------------------------------------------------------------------------------------------------------|
| `eu`              | Data centers in the European Union | Generally Available (GA) | Yes                                                                                                    |
| `us`              | Data centers in the United States  | Generally Available (GA) | Yes                                                                                                    |

## What's next

- [Configure regional and multi-regional endpoints for Agent Identity](https://docs.cloud.google.com/iam/docs/configure-regional-endpoints)
- [Agent Identity overview](https://docs.cloud.google.com/iam/docs/agent-identity-overview)
- [Agent Identity auth manager overview](https://docs.cloud.google.com/iam/docs/auth-manager-overview)
- [Authenticate using 3-legged OAuth with auth manager](https://docs.cloud.google.com/iam/docs/auth-with-3lo-v2)
- [Authenticate using 2-legged OAuth with auth manager](https://docs.cloud.google.com/iam/docs/auth-with-2lo-v2)
- [Authenticate using API key with auth manager](https://docs.cloud.google.com/iam/docs/auth-with-api-key-v2)
- [Manage Agent Identity auth providers](https://docs.cloud.google.com/iam/docs/manage-auth-providers-v2)
