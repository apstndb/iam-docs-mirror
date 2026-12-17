---
name: documents/docs.cloud.google.com/iam/docs/roles-permissions/automotivecustomdata
uri: https://docs.cloud.google.com/iam/docs/roles-permissions/automotivecustomdata
title: Automotive Custom Data roles and permissions
description: Fine-grained access control and visibility for centrally managing cloud resources.
data_source: docs.cloud.google.com
---

This page lists the IAM roles and permissions for Automotive Custom Data. To search through all roles and permissions, see the [role and permission index](https://docs.cloud.google.com/iam/docs/roles-permissions) .

## Automotive Custom Data roles

Automotive Custom Data offers the following service agent roles. Service agent roles should only be granted to [service agents](https://docs.cloud.google.com/iam/docs/service-agents) .

<table>
<colgroup>
<col style="width: 50%" />
<col style="width: 50%" />
</colgroup>
<thead>
<tr class="header">
<th>Role</th>
<th>Permissions</th>
</tr>
</thead>
<tbody>
<tr class="odd">
<td>Automotive Custom Data Service Agent
<p>( <code>roles/ automotivecustomdata.serviceAgent</code> )</p>
<p>Grants the Automotive Custom Data service access to read customer-provided Cloud Storage objects and publish notifications to customer-owned Pub/Sub topics.</p>
<blockquote>
<strong>Warning:</strong> Do not grant service agent roles to any principals except <a href="https://docs.cloud.google.com/iam/docs/service-agents">service agents</a> .
</blockquote></td>
<td><p><code>pubsub.topics.publish</code></p>
<p><code>storage.objects.get</code></p>
<p><code>storage.objects.list</code></p></td>
</tr>
</tbody>
</table>

## Automotive Custom Data permissions

There are no IAM permissions for this service.
