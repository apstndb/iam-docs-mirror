---
name: documents/docs.cloud.google.com/iam/docs/roles-permissions/mcptoolbox
uri: https://docs.cloud.google.com/iam/docs/roles-permissions/mcptoolbox
title: MCP Toolbox roles and permissions
description: Fine-grained access control and visibility for centrally managing cloud resources.
data_source: docs.cloud.google.com
---

This page lists the IAM roles and permissions for MCP Toolbox. To search through all roles and permissions, see the [role and permission index](https://docs.cloud.google.com/iam/docs/roles-permissions) .

## MCP Toolbox roles

MCP Toolbox offers the following service agent roles. Service agent roles should only be granted to [service agents](https://docs.cloud.google.com/iam/docs/service-agents) .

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
<td>MCP Toolbox Service Agent
<p>( <code>roles/ mcptoolbox.serviceAgent</code> )</p>
<p>Grants MCP Toolbox Service Agent permissions required to manage resources in the consumer project.</p>
<blockquote>
<strong>Warning:</strong> Do not grant service agent roles to any principals except <a href="https://docs.cloud.google.com/iam/docs/service-agents">service agents</a> .
</blockquote></td>
<td><p><code>agentregistry.mcpServers.get</code></p>
<p><code>agentregistry.mcpServers.list</code></p>
<p><code>agentregistry.operations.get</code></p>
<p><code>agentregistry.services.create</code></p>
<p><code>agentregistry.services.delete</code></p>
<p><code>agentregistry.services.get</code></p>
<p><code>agentregistry.services.update</code></p>
<p><code>iam.serviceAccounts.get</code></p>
<p><code>modelarmor. floorSettings. computeEffectiveFloorSetting</code></p>
<p><code>modelarmor.floorSettings.get</code></p>
<p><code>resourcemanager.projects.get</code></p>
<p><code>serviceusage.services.get</code></p>
<p><code>serviceusage.services.use</code></p></td>
</tr>
</tbody>
</table>

## MCP Toolbox permissions

There are no IAM permissions for this service.
