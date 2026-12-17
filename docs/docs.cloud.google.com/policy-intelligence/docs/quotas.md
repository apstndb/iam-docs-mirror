---
name: documents/docs.cloud.google.com/policy-intelligence/docs/quotas
uri: https://docs.cloud.google.com/policy-intelligence/docs/quotas
title: Quotas and limits
description: Review quotas and limits for Policy Intelligence.
data_source: docs.cloud.google.com
---

Policy Intelligence uses quotas and system limits to help maintain fairness and reduce spikes in resource use. Quotas and system limits restrict how much of a resource your Google Cloud projects, folders, and organizations can use.

*Quotas* have default values, but you can typically request adjustments. *System limits* are fixed values that can't be changed.

In most cases, if you try to use more of a resource than its quota or system limit allows, the system blocks access, and your task fails.

For more information about quotas and system limits, see the [Cloud Quotas overview](https://docs.cloud.google.com/docs/quotas/overview) .

## Policy Analyzer quotas

Cloud Asset Inventory enforces the rate of incoming requests based on the consumer project. Default quotas are listed below:

| Quota                         | Value                                                                  |
|-------------------------------|------------------------------------------------------------------------|
| `AnalyzeIamPolicy`            | 100 per minute per consumer project 1,000 per day per consumer project |
| `AnalyzeIamPolicyLongrunning` | 100 per minute per consumer project 1,000 per day per consumer project |

You can use the [APIs and services quotas dashboard](https://console.cloud.google.com/projectselector/apis/api/cloudasset.googleapis.com/quotas) to view current quotas and usage for your project.

Policy Analyzer also limits the number of queries that you can make if you don't have an [organization-level activation of the Premium or Enterprise tier of Security Command Center](https://docs.cloud.google.com/security-command-center/pricing#security-command-center-pricing) .

| Quota                                                  | Value |
|--------------------------------------------------------|-------|
| Analysis queries per organization per day <sup>1</sup> | 20    |

<sup>1</sup> This quota only applies for organizations that don't have an organization-level activation of the Premium or Enterprise tier of Security Command Center.

For more details, see [Billing questions](https://docs.cloud.google.com/policy-intelligence/docs/billing-questions) .

## Policy Analyzer limits

Policy Analyzer limits group expansion within the group memberships and resource expansion within the resource hierarchy to the following values.

| Limit                         | Value                |
|-------------------------------|----------------------|
| `AnalyzeIamPolicy`            | 1,000 per group      |
| `AnalyzeIamPolicy`            | 1,000 per resource   |
| `AnalyzeIamPolicyLongrunning` | 100,000 per resource |

## Recommendations limits

The following limits apply to IAM recommendations:

| Limit                                                                                                                                    | Value |
|------------------------------------------------------------------------------------------------------------------------------------------|-------|
| Number of [recommendations](https://docs.cloud.google.com/iam/docs/recommender-overview) per day to add a custom role to an organization | 15    |
| Number of [recommendations](https://docs.cloud.google.com/iam/docs/recommender-overview) per day to add a custom role to a project       | 5     |
| Number of custom roles in an organization that prevents recommendations to create new custom roles <sup>1</sup>                          | 100   |
| Number of custom roles in a project that prevents recommendations to create new custom roles <sup>2</sup>                                | 25    |

<sup>1</sup> If your organization contains more than 100 custom roles, you will continue to receive role recommendations from Recommender. However, none of the recommendations will suggest that you [create a new custom role](https://docs.cloud.google.com/policy-intelligence/docs/role-recommendations-overview#custom-roles) .

<sup>2</sup> If your project contains more than 25 custom roles, you will continue to receive role recommendations from Recommender. However, none of the recommendations for that project will suggest that you [create a new custom role](https://docs.cloud.google.com/policy-intelligence/docs/role-recommendations-overview#custom-roles) .

## Policy Simulator limits

Policy Simulator limits the number of queries you can run at one time.

| Limit                                                                                                                                            | Value |
|--------------------------------------------------------------------------------------------------------------------------------------------------|-------|
| Maximum concurrent [allow policy](https://docs.cloud.google.com/policy-intelligence/docs/iam-simulator-overview) simulations                     | 50    |
| Maximum concurrent [deny policy](https://docs.cloud.google.com/policy-intelligence/docs/deny-simulator-overview) simulations                     | 50    |
| Maximum concurrent [Principal Access Boundary policy](https://docs.cloud.google.com/policy-intelligence/docs/pab-simulator-overview) simulations | 50    |
| Maximum concurrent [organization policy](https://docs.cloud.google.com/policy-intelligence/docs/pab-simulator-overview) simulations              | 50    |

## Policy Simulator quotas

Policy Simulator enforces the rate of incoming requests based on the consumer project. Default quotas are listed below:

| Quota                                                                     | Value |
|---------------------------------------------------------------------------|-------|
| Policy Simulator for deny policies queries per project per minute         | 1     |
| Policy Simulator for organization policies queries per project per minute | 60    |

## Request a quota adjustment

To adjust most quotas, use the Google Cloud console. For more information, see [Request a quota adjustment](https://docs.cloud.google.com/docs/quotas/help/request_increase) .
