---
name: documents/docs.cloud.google.com/iam/docs/roles-permissions/iap
uri: https://docs.cloud.google.com/iam/docs/roles-permissions/iap
title: Identity-Aware Proxy roles and permissions
description: Fine-grained access control and visibility for centrally managing cloud resources.
data_source: docs.cloud.google.com
---

This page lists the IAM roles and permissions for Identity-Aware Proxy. To search through all roles and permissions, see the [role and permission index](https://docs.cloud.google.com/iam/docs/roles-permissions) .

## Identity-Aware Proxy roles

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
<td>IAP Policy Admin
<p>( <code>roles/ iap.admin</code> )</p>
<p>Provides full access to Identity-Aware Proxy resources.</p></td>
<td><p><code>iap.projects.*</code></p>
<ul>
<li><code>iap.projects.getSettings</code></li>
<li><code>iap.projects.updateSettings</code></li>
</ul>
<p><code>iap.tunnel.*</code></p>
<ul>
<li><code>iap.tunnel.getIamPolicy</code></li>
<li><code>iap.tunnel.setIamPolicy</code></li>
</ul>
<p><code>iap.tunnelDestGroups.create</code></p>
<p><code>iap.tunnelDestGroups.delete</code></p>
<p><code>iap.tunnelDestGroups.get</code></p>
<p><code>iap. tunnelDestGroups. getIamPolicy</code></p>
<p><code>iap.tunnelDestGroups.list</code></p>
<p><code>iap.tunnelDestGroups.remediate</code></p>
<p><code>iap. tunnelDestGroups. setIamPolicy</code></p>
<p><code>iap.tunnelDestGroups.update</code></p>
<p><code>iap. tunnelInstances. getIamPolicy</code></p>
<p><code>iap. tunnelInstances. setIamPolicy</code></p>
<p><code>iap.tunnelLocations.*</code></p>
<ul>
<li><code>iap. tunnelLocations. getIamPolicy</code></li>
<li><code>iap. tunnelLocations. setIamPolicy</code></li>
</ul>
<p><code>iap.tunnelZones.*</code></p>
<ul>
<li><code>iap.tunnelZones.getIamPolicy</code></li>
<li><code>iap.tunnelZones.setIamPolicy</code></li>
</ul>
<p><code>iap.tunnelinstances.remediate</code></p>
<p><code>iap.web.*</code></p>
<ul>
<li><code>iap.web.getIamPolicy</code></li>
<li><code>iap.web.getSettings</code></li>
<li><code>iap.web.setIamPolicy</code></li>
<li><code>iap.web.updateSettings</code></li>
</ul>
<p><code>iap. webServiceVersions. getIamPolicy</code></p>
<p><code>iap. webServiceVersions. getSettings</code></p>
<p><code>iap. webServiceVersions. remediate</code></p>
<p><code>iap. webServiceVersions. setIamPolicy</code></p>
<p><code>iap. webServiceVersions. updateSettings</code></p>
<p><code>iap.webServices.*</code></p>
<ul>
<li><code>iap.webServices.getIamPolicy</code></li>
<li><code>iap.webServices.getSettings</code></li>
<li><code>iap.webServices.setIamPolicy</code></li>
<li><code>iap.webServices.updateSettings</code></li>
</ul>
<p><code>iap.webTypes.*</code></p>
<ul>
<li><code>iap.webTypes.getIamPolicy</code></li>
<li><code>iap.webTypes.getSettings</code></li>
<li><code>iap.webTypes.setIamPolicy</code></li>
<li><code>iap.webTypes.updateSettings</code></li>
</ul></td>
</tr>
<tr class="even">
<td>IAP Policy Editor
<p>( <code>roles/ iap.editor</code> )</p>
<p>Editor role for IAP</p></td>
<td><p><code>iap.projects.*</code></p>
<ul>
<li><code>iap.projects.getSettings</code></li>
<li><code>iap.projects.updateSettings</code></li>
</ul>
<p><code>iap.resources.egressViaIAP</code></p>
<p><code>iap.tunnelDestGroups.create</code></p>
<p><code>iap.tunnelDestGroups.delete</code></p>
<p><code>iap.tunnelDestGroups.get</code></p>
<p><code>iap.tunnelDestGroups.list</code></p>
<p><code>iap.tunnelDestGroups.update</code></p>
<p><code>iap.web.getSettings</code></p>
<p><code>iap.web.updateSettings</code></p>
<p><code>iap. webServiceVersions. getSettings</code></p>
<p><code>iap. webServiceVersions. updateSettings</code></p>
<p><code>iap.webServices.getSettings</code></p>
<p><code>iap.webServices.updateSettings</code></p>
<p><code>iap.webTypes.getSettings</code></p>
<p><code>iap.webTypes.updateSettings</code></p>
<p><code>resourcemanager.projects.get</code></p>
<p><code>resourcemanager.projects.list</code></p></td>
</tr>
<tr class="odd">
<td>IAP-secured Egressor <sup>Beta</sup>
<p>( <code>roles/ iap.egressor</code> )</p>
<p>Egress to resources via Identity-Aware Proxy</p></td>
<td><p><code>iap. webServiceVersions. egressViaIAP</code></p></td>
</tr>
<tr class="even">
<td>IAP-secured Web App User
<p>( <code>roles/ iap.httpsResourceAccessor</code> )</p>
<p>Provides permission to access HTTPS resources which use Identity-Aware Proxy.</p></td>
<td><p><code>iap. webServiceVersions. accessViaIAP</code></p></td>
</tr>
<tr class="odd">
<td>IAP-secured Tunnel User
<p>( <code>roles/ iap.tunnelResourceAccessor</code> )</p>
<p>Access Tunnel resources which use Identity-Aware Proxy</p></td>
<td><p><code>iap. tunnelDestGroups. accessViaIAP</code></p>
<p><code>iap. tunnelInstances. accessViaIAP</code></p></td>
</tr>
<tr class="even">
<td>IAP Policy Viewer
<p>( <code>roles/ iap.viewer</code> )</p>
<p>Viewer role for IAP</p></td>
<td><p><code>iap.projects.getSettings</code></p>
<p><code>iap.resources.egressViaIAP</code></p>
<p><code>iap.tunnelDestGroups.get</code></p>
<p><code>iap.tunnelDestGroups.list</code></p>
<p><code>iap.web.getSettings</code></p>
<p><code>iap. webServiceVersions. getSettings</code></p>
<p><code>iap.webServices.getSettings</code></p>
<p><code>iap.webTypes.getSettings</code></p>
<p><code>resourcemanager.projects.get</code></p>
<p><code>resourcemanager.projects.list</code></p></td>
</tr>
<tr class="odd">
<td>IAP-secured Resource Remediator User <sup>Beta</sup>
<p>( <code>roles/ iap.remediatorUser</code> )</p>
<p>Remediate IAP resource</p></td>
<td><p><code>iap.tunnelDestGroups.remediate</code></p>
<p><code>iap.tunnelinstances.remediate</code></p>
<p><code>iap. webServiceVersions. remediate</code></p></td>
</tr>
<tr class="even">
<td>IAP Settings Admin
<p>( <code>roles/ iap.settingsAdmin</code> )</p>
<p>Administrator of IAP Settings.</p></td>
<td><p><code>iap.projects.*</code></p>
<ul>
<li><code>iap.projects.getSettings</code></li>
<li><code>iap.projects.updateSettings</code></li>
</ul>
<p><code>iap.web.getSettings</code></p>
<p><code>iap.web.updateSettings</code></p>
<p><code>iap. webServiceVersions. getSettings</code></p>
<p><code>iap. webServiceVersions. updateSettings</code></p>
<p><code>iap.webServices.getSettings</code></p>
<p><code>iap.webServices.updateSettings</code></p>
<p><code>iap.webTypes.getSettings</code></p>
<p><code>iap.webTypes.updateSettings</code></p></td>
</tr>
<tr class="odd">
<td>IAP-secured Tunnel Destination Group Editor
<p>( <code>roles/ iap.tunnelDestGroupEditor</code> )</p>
<p>Edit Tunnel Destination Group resources which use Identity-Aware Proxy</p></td>
<td><p><code>iap.tunnelDestGroups.create</code></p>
<p><code>iap.tunnelDestGroups.delete</code></p>
<p><code>iap.tunnelDestGroups.get</code></p>
<p><code>iap.tunnelDestGroups.list</code></p>
<p><code>iap.tunnelDestGroups.update</code></p></td>
</tr>
<tr class="even">
<td>IAP-secured Tunnel Destination Group Viewer
<p>( <code>roles/ iap.tunnelDestGroupViewer</code> )</p>
<p>View Tunnel Destination Group resources which use Identity-Aware Proxy</p></td>
<td><p><code>iap.tunnelDestGroups.get</code></p>
<p><code>iap.tunnelDestGroups.list</code></p></td>
</tr>
</tbody>
</table>

## Identity-Aware Proxy permissions

<table>
<colgroup>
<col style="width: 50%" />
<col style="width: 50%" />
</colgroup>
<thead>
<tr class="header">
<th>Permission</th>
<th>Included in roles</th>
</tr>
</thead>
<tbody>
<tr class="odd">
<td><code>iap.projects.getSettings</code></td>
<td><p><a href="https://docs.cloud.google.com/iam/docs/roles-overview#basic">Admin</a> ( <code>roles/ admin</code> )</p>
<p><a href="https://docs.cloud.google.com/iam/docs/roles-overview#basic">Owner (Legacy)</a> ( <code>roles/ owner</code> )</p>
<p><a href="https://docs.cloud.google.com/iam/docs/roles-overview#basic">Writer</a> ( <code>roles/ writer</code> )</p>
<p><a href="https://docs.cloud.google.com/iam/docs/roles-overview#basic">Editor (Legacy)</a> ( <code>roles/ editor</code> )</p>
<p><a href="https://docs.cloud.google.com/iam/docs/roles-overview#basic">Reader</a> ( <code>roles/ reader</code> )</p>
<p><a href="https://docs.cloud.google.com/iam/docs/roles-overview#basic">Viewer (Legacy)</a> ( <code>roles/ viewer</code> )</p>
<p><a href="https://docs.cloud.google.com/iam/docs/roles-permissions/iap#iap.admin">IAP Policy Admin</a> ( <code>roles/ iap.admin</code> )</p>
<p><a href="https://docs.cloud.google.com/iam/docs/roles-permissions/iap#iap.editor">IAP Policy Editor</a> ( <code>roles/ iap.editor</code> )</p>
<p><a href="https://docs.cloud.google.com/iam/docs/roles-permissions/iap#iap.viewer">IAP Policy Viewer</a> ( <code>roles/ iap.viewer</code> )</p>
<p><a href="https://docs.cloud.google.com/iam/docs/roles-permissions/jobfunctions#iam.supportUser">Support User</a> ( <code>roles/ iam.supportUser</code> )</p>
<p><a href="https://docs.cloud.google.com/iam/docs/roles-permissions/iap#iap.settingsAdmin">IAP Settings Admin</a> ( <code>roles/ iap.settingsAdmin</code> )</p></td>
</tr>
<tr class="even">
<td><code>iap.projects.updateSettings</code></td>
<td><p><a href="https://docs.cloud.google.com/iam/docs/roles-overview#basic">Admin</a> ( <code>roles/ admin</code> )</p>
<p><a href="https://docs.cloud.google.com/iam/docs/roles-overview#basic">Owner (Legacy)</a> ( <code>roles/ owner</code> )</p>
<p><a href="https://docs.cloud.google.com/iam/docs/roles-overview#basic">Writer</a> ( <code>roles/ writer</code> )</p>
<p><a href="https://docs.cloud.google.com/iam/docs/roles-overview#basic">Editor (Legacy)</a> ( <code>roles/ editor</code> )</p>
<p><a href="https://docs.cloud.google.com/iam/docs/roles-permissions/iap#iap.admin">IAP Policy Admin</a> ( <code>roles/ iap.admin</code> )</p>
<p><a href="https://docs.cloud.google.com/iam/docs/roles-permissions/iap#iap.editor">IAP Policy Editor</a> ( <code>roles/ iap.editor</code> )</p>
<p><a href="https://docs.cloud.google.com/iam/docs/roles-permissions/iap#iap.settingsAdmin">IAP Settings Admin</a> ( <code>roles/ iap.settingsAdmin</code> )</p></td>
</tr>
<tr class="odd">
<td><code>iap.resources.egressViaIAP</code></td>
<td><p><a href="https://docs.cloud.google.com/iam/docs/roles-overview#basic">Admin</a> ( <code>roles/ admin</code> )</p>
<p><a href="https://docs.cloud.google.com/iam/docs/roles-overview#basic">Owner (Legacy)</a> ( <code>roles/ owner</code> )</p>
<p><a href="https://docs.cloud.google.com/iam/docs/roles-overview#basic">Writer</a> ( <code>roles/ writer</code> )</p>
<p><a href="https://docs.cloud.google.com/iam/docs/roles-overview#basic">Editor (Legacy)</a> ( <code>roles/ editor</code> )</p>
<p><a href="https://docs.cloud.google.com/iam/docs/roles-overview#basic">Reader</a> ( <code>roles/ reader</code> )</p>
<p><a href="https://docs.cloud.google.com/iam/docs/roles-overview#basic">Viewer (Legacy)</a> ( <code>roles/ viewer</code> )</p>
<p><a href="https://docs.cloud.google.com/iam/docs/roles-permissions/iap#iap.editor">IAP Policy Editor</a> ( <code>roles/ iap.editor</code> )</p>
<p><a href="https://docs.cloud.google.com/iam/docs/roles-permissions/iap#iap.viewer">IAP Policy Viewer</a> ( <code>roles/ iap.viewer</code> )</p>
<p><a href="https://docs.cloud.google.com/iam/docs/roles-permissions/jobfunctions#iam.supportUser">Support User</a> ( <code>roles/ iam.supportUser</code> )</p></td>
</tr>
<tr class="even">
<td><code>iap.tunnel.getIamPolicy</code></td>
<td><p><a href="https://docs.cloud.google.com/iam/docs/roles-overview#basic">Admin</a> ( <code>roles/ admin</code> )</p>
<p><a href="https://docs.cloud.google.com/iam/docs/roles-overview#basic">Owner (Legacy)</a> ( <code>roles/ owner</code> )</p>
<p><a href="https://docs.cloud.google.com/iam/docs/roles-permissions/iam#iam.securityAdmin">Security Admin</a> ( <code>roles/ iam.securityAdmin</code> )</p>
<p><a href="https://docs.cloud.google.com/iam/docs/roles-permissions/iam#iam.securityReviewer">Security Reviewer</a> ( <code>roles/ iam.securityReviewer</code> )</p>
<p><a href="https://docs.cloud.google.com/iam/docs/roles-permissions/iap#iap.admin">IAP Policy Admin</a> ( <code>roles/ iap.admin</code> )</p>
<p><a href="https://docs.cloud.google.com/iam/docs/roles-permissions/jobfunctions#iam.securityAuditor">Security Auditor</a> ( <code>roles/ iam.securityAuditor</code> )</p></td>
</tr>
<tr class="odd">
<td><code>iap.tunnel.setIamPolicy</code></td>
<td><p><a href="https://docs.cloud.google.com/iam/docs/roles-overview#basic">Admin</a> ( <code>roles/ admin</code> )</p>
<p><a href="https://docs.cloud.google.com/iam/docs/roles-overview#basic">Owner (Legacy)</a> ( <code>roles/ owner</code> )</p>
<p><a href="https://docs.cloud.google.com/iam/docs/roles-permissions/iam#iam.securityAdmin">Security Admin</a> ( <code>roles/ iam.securityAdmin</code> )</p>
<p><a href="https://docs.cloud.google.com/iam/docs/roles-permissions/iap#iap.admin">IAP Policy Admin</a> ( <code>roles/ iap.admin</code> )</p></td>
</tr>
<tr class="even">
<td><code>iap. tunnelDestGroups. accessViaIAP</code></td>
<td><p><a href="https://docs.cloud.google.com/iam/docs/roles-overview#basic">Admin</a> ( <code>roles/ admin</code> )</p>
<p><a href="https://docs.cloud.google.com/iam/docs/roles-overview#basic">Owner (Legacy)</a> ( <code>roles/ owner</code> )</p>
<p><a href="https://docs.cloud.google.com/iam/docs/roles-permissions/iap#iap.tunnelResourceAccessor">IAP-secured Tunnel User</a> ( <code>roles/ iap.tunnelResourceAccessor</code> )</p></td>
</tr>
<tr class="odd">
<td><code>iap.tunnelDestGroups.create</code></td>
<td><p><a href="https://docs.cloud.google.com/iam/docs/roles-overview#basic">Admin</a> ( <code>roles/ admin</code> )</p>
<p><a href="https://docs.cloud.google.com/iam/docs/roles-overview#basic">Owner (Legacy)</a> ( <code>roles/ owner</code> )</p>
<p><a href="https://docs.cloud.google.com/iam/docs/roles-overview#basic">Writer</a> ( <code>roles/ writer</code> )</p>
<p><a href="https://docs.cloud.google.com/iam/docs/roles-overview#basic">Editor (Legacy)</a> ( <code>roles/ editor</code> )</p>
<p><a href="https://docs.cloud.google.com/iam/docs/roles-permissions/iap#iap.admin">IAP Policy Admin</a> ( <code>roles/ iap.admin</code> )</p>
<p><a href="https://docs.cloud.google.com/iam/docs/roles-permissions/iap#iap.editor">IAP Policy Editor</a> ( <code>roles/ iap.editor</code> )</p>
<p><a href="https://docs.cloud.google.com/iam/docs/roles-permissions/iap#iap.tunnelDestGroupEditor">IAP-secured Tunnel Destination Group Editor</a> ( <code>roles/ iap.tunnelDestGroupEditor</code> )</p></td>
</tr>
<tr class="even">
<td><code>iap.tunnelDestGroups.delete</code></td>
<td><p><a href="https://docs.cloud.google.com/iam/docs/roles-overview#basic">Admin</a> ( <code>roles/ admin</code> )</p>
<p><a href="https://docs.cloud.google.com/iam/docs/roles-overview#basic">Owner (Legacy)</a> ( <code>roles/ owner</code> )</p>
<p><a href="https://docs.cloud.google.com/iam/docs/roles-overview#basic">Writer</a> ( <code>roles/ writer</code> )</p>
<p><a href="https://docs.cloud.google.com/iam/docs/roles-overview#basic">Editor (Legacy)</a> ( <code>roles/ editor</code> )</p>
<p><a href="https://docs.cloud.google.com/iam/docs/roles-permissions/iap#iap.admin">IAP Policy Admin</a> ( <code>roles/ iap.admin</code> )</p>
<p><a href="https://docs.cloud.google.com/iam/docs/roles-permissions/iap#iap.editor">IAP Policy Editor</a> ( <code>roles/ iap.editor</code> )</p>
<p><a href="https://docs.cloud.google.com/iam/docs/roles-permissions/iap#iap.tunnelDestGroupEditor">IAP-secured Tunnel Destination Group Editor</a> ( <code>roles/ iap.tunnelDestGroupEditor</code> )</p></td>
</tr>
<tr class="odd">
<td><code>iap.tunnelDestGroups.get</code></td>
<td><p><a href="https://docs.cloud.google.com/iam/docs/roles-overview#basic">Admin</a> ( <code>roles/ admin</code> )</p>
<p><a href="https://docs.cloud.google.com/iam/docs/roles-overview#basic">Owner (Legacy)</a> ( <code>roles/ owner</code> )</p>
<p><a href="https://docs.cloud.google.com/iam/docs/roles-overview#basic">Writer</a> ( <code>roles/ writer</code> )</p>
<p><a href="https://docs.cloud.google.com/iam/docs/roles-overview#basic">Editor (Legacy)</a> ( <code>roles/ editor</code> )</p>
<p><a href="https://docs.cloud.google.com/iam/docs/roles-overview#basic">Reader</a> ( <code>roles/ reader</code> )</p>
<p><a href="https://docs.cloud.google.com/iam/docs/roles-overview#basic">Viewer (Legacy)</a> ( <code>roles/ viewer</code> )</p>
<p><a href="https://docs.cloud.google.com/iam/docs/roles-permissions/iap#iap.admin">IAP Policy Admin</a> ( <code>roles/ iap.admin</code> )</p>
<p><a href="https://docs.cloud.google.com/iam/docs/roles-permissions/iap#iap.editor">IAP Policy Editor</a> ( <code>roles/ iap.editor</code> )</p>
<p><a href="https://docs.cloud.google.com/iam/docs/roles-permissions/iap#iap.viewer">IAP Policy Viewer</a> ( <code>roles/ iap.viewer</code> )</p>
<p><a href="https://docs.cloud.google.com/iam/docs/roles-permissions/jobfunctions#iam.supportUser">Support User</a> ( <code>roles/ iam.supportUser</code> )</p>
<p><a href="https://docs.cloud.google.com/iam/docs/roles-permissions/iap#iap.tunnelDestGroupEditor">IAP-secured Tunnel Destination Group Editor</a> ( <code>roles/ iap.tunnelDestGroupEditor</code> )</p>
<p><a href="https://docs.cloud.google.com/iam/docs/roles-permissions/iap#iap.tunnelDestGroupViewer">IAP-secured Tunnel Destination Group Viewer</a> ( <code>roles/ iap.tunnelDestGroupViewer</code> )</p></td>
</tr>
<tr class="even">
<td><code>iap. tunnelDestGroups. getIamPolicy</code></td>
<td><p><a href="https://docs.cloud.google.com/iam/docs/roles-overview#basic">Admin</a> ( <code>roles/ admin</code> )</p>
<p><a href="https://docs.cloud.google.com/iam/docs/roles-overview#basic">Owner (Legacy)</a> ( <code>roles/ owner</code> )</p>
<p><a href="https://docs.cloud.google.com/iam/docs/roles-permissions/iam#iam.securityAdmin">Security Admin</a> ( <code>roles/ iam.securityAdmin</code> )</p>
<p><a href="https://docs.cloud.google.com/iam/docs/roles-permissions/iam#iam.securityReviewer">Security Reviewer</a> ( <code>roles/ iam.securityReviewer</code> )</p>
<p><a href="https://docs.cloud.google.com/iam/docs/roles-permissions/iap#iap.admin">IAP Policy Admin</a> ( <code>roles/ iap.admin</code> )</p>
<p><a href="https://docs.cloud.google.com/iam/docs/roles-permissions/jobfunctions#iam.securityAuditor">Security Auditor</a> ( <code>roles/ iam.securityAuditor</code> )</p></td>
</tr>
<tr class="odd">
<td><code>iap.tunnelDestGroups.list</code></td>
<td><p><a href="https://docs.cloud.google.com/iam/docs/roles-overview#basic">Admin</a> ( <code>roles/ admin</code> )</p>
<p><a href="https://docs.cloud.google.com/iam/docs/roles-overview#basic">Owner (Legacy)</a> ( <code>roles/ owner</code> )</p>
<p><a href="https://docs.cloud.google.com/iam/docs/roles-overview#basic">Writer</a> ( <code>roles/ writer</code> )</p>
<p><a href="https://docs.cloud.google.com/iam/docs/roles-overview#basic">Editor (Legacy)</a> ( <code>roles/ editor</code> )</p>
<p><a href="https://docs.cloud.google.com/iam/docs/roles-overview#basic">Reader</a> ( <code>roles/ reader</code> )</p>
<p><a href="https://docs.cloud.google.com/iam/docs/roles-overview#basic">Viewer (Legacy)</a> ( <code>roles/ viewer</code> )</p>
<p><a href="https://docs.cloud.google.com/iam/docs/roles-permissions/iam#iam.securityAdmin">Security Admin</a> ( <code>roles/ iam.securityAdmin</code> )</p>
<p><a href="https://docs.cloud.google.com/iam/docs/roles-permissions/iam#iam.securityReviewer">Security Reviewer</a> ( <code>roles/ iam.securityReviewer</code> )</p>
<p><a href="https://docs.cloud.google.com/iam/docs/roles-permissions/iap#iap.admin">IAP Policy Admin</a> ( <code>roles/ iap.admin</code> )</p>
<p><a href="https://docs.cloud.google.com/iam/docs/roles-permissions/iap#iap.editor">IAP Policy Editor</a> ( <code>roles/ iap.editor</code> )</p>
<p><a href="https://docs.cloud.google.com/iam/docs/roles-permissions/iap#iap.viewer">IAP Policy Viewer</a> ( <code>roles/ iap.viewer</code> )</p>
<p><a href="https://docs.cloud.google.com/iam/docs/roles-permissions/jobfunctions#iam.securityAuditor">Security Auditor</a> ( <code>roles/ iam.securityAuditor</code> )</p>
<p><a href="https://docs.cloud.google.com/iam/docs/roles-permissions/jobfunctions#iam.supportUser">Support User</a> ( <code>roles/ iam.supportUser</code> )</p>
<p><a href="https://docs.cloud.google.com/iam/docs/roles-permissions/iap#iap.tunnelDestGroupEditor">IAP-secured Tunnel Destination Group Editor</a> ( <code>roles/ iap.tunnelDestGroupEditor</code> )</p>
<p><a href="https://docs.cloud.google.com/iam/docs/roles-permissions/iap#iap.tunnelDestGroupViewer">IAP-secured Tunnel Destination Group Viewer</a> ( <code>roles/ iap.tunnelDestGroupViewer</code> )</p>
<p><a href="https://docs.cloud.google.com/iam/docs/roles-permissions/wiz#wiz.cloudInventoryViewer">Wiz Cloud Inventory Viewer</a> ( <code>roles/ wiz.cloudInventoryViewer</code> )</p></td>
</tr>
<tr class="even">
<td><code>iap.tunnelDestGroups.remediate</code></td>
<td><p><a href="https://docs.cloud.google.com/iam/docs/roles-overview#basic">Admin</a> ( <code>roles/ admin</code> )</p>
<p><a href="https://docs.cloud.google.com/iam/docs/roles-overview#basic">Owner (Legacy)</a> ( <code>roles/ owner</code> )</p>
<p><a href="https://docs.cloud.google.com/iam/docs/roles-permissions/iap#iap.admin">IAP Policy Admin</a> ( <code>roles/ iap.admin</code> )</p>
<p><a href="https://docs.cloud.google.com/iam/docs/roles-permissions/iap#iap.remediatorUser">IAP-secured Resource Remediator User</a> ( <code>roles/ iap.remediatorUser</code> )</p></td>
</tr>
<tr class="odd">
<td><code>iap. tunnelDestGroups. setIamPolicy</code></td>
<td><p><a href="https://docs.cloud.google.com/iam/docs/roles-overview#basic">Admin</a> ( <code>roles/ admin</code> )</p>
<p><a href="https://docs.cloud.google.com/iam/docs/roles-overview#basic">Owner (Legacy)</a> ( <code>roles/ owner</code> )</p>
<p><a href="https://docs.cloud.google.com/iam/docs/roles-permissions/iam#iam.securityAdmin">Security Admin</a> ( <code>roles/ iam.securityAdmin</code> )</p>
<p><a href="https://docs.cloud.google.com/iam/docs/roles-permissions/iap#iap.admin">IAP Policy Admin</a> ( <code>roles/ iap.admin</code> )</p></td>
</tr>
<tr class="even">
<td><code>iap.tunnelDestGroups.update</code></td>
<td><p><a href="https://docs.cloud.google.com/iam/docs/roles-overview#basic">Admin</a> ( <code>roles/ admin</code> )</p>
<p><a href="https://docs.cloud.google.com/iam/docs/roles-overview#basic">Owner (Legacy)</a> ( <code>roles/ owner</code> )</p>
<p><a href="https://docs.cloud.google.com/iam/docs/roles-overview#basic">Writer</a> ( <code>roles/ writer</code> )</p>
<p><a href="https://docs.cloud.google.com/iam/docs/roles-overview#basic">Editor (Legacy)</a> ( <code>roles/ editor</code> )</p>
<p><a href="https://docs.cloud.google.com/iam/docs/roles-permissions/iap#iap.admin">IAP Policy Admin</a> ( <code>roles/ iap.admin</code> )</p>
<p><a href="https://docs.cloud.google.com/iam/docs/roles-permissions/iap#iap.editor">IAP Policy Editor</a> ( <code>roles/ iap.editor</code> )</p>
<p><a href="https://docs.cloud.google.com/iam/docs/roles-permissions/iap#iap.tunnelDestGroupEditor">IAP-secured Tunnel Destination Group Editor</a> ( <code>roles/ iap.tunnelDestGroupEditor</code> )</p></td>
</tr>
<tr class="odd">
<td><code>iap. tunnelInstances. accessViaIAP</code></td>
<td><p><a href="https://docs.cloud.google.com/iam/docs/roles-overview#basic">Admin</a> ( <code>roles/ admin</code> )</p>
<p><a href="https://docs.cloud.google.com/iam/docs/roles-overview#basic">Owner (Legacy)</a> ( <code>roles/ owner</code> )</p>
<p><a href="https://docs.cloud.google.com/iam/docs/roles-permissions/iap#iap.tunnelResourceAccessor">IAP-secured Tunnel User</a> ( <code>roles/ iap.tunnelResourceAccessor</code> )</p></td>
</tr>
<tr class="even">
<td><code>iap. tunnelInstances. getIamPolicy</code></td>
<td><p><a href="https://docs.cloud.google.com/iam/docs/roles-overview#basic">Admin</a> ( <code>roles/ admin</code> )</p>
<p><a href="https://docs.cloud.google.com/iam/docs/roles-overview#basic">Owner (Legacy)</a> ( <code>roles/ owner</code> )</p>
<p><a href="https://docs.cloud.google.com/iam/docs/roles-permissions/iam#iam.securityAdmin">Security Admin</a> ( <code>roles/ iam.securityAdmin</code> )</p>
<p><a href="https://docs.cloud.google.com/iam/docs/roles-permissions/iam#iam.securityReviewer">Security Reviewer</a> ( <code>roles/ iam.securityReviewer</code> )</p>
<p><a href="https://docs.cloud.google.com/iam/docs/roles-permissions/iap#iap.admin">IAP Policy Admin</a> ( <code>roles/ iap.admin</code> )</p>
<p><a href="https://docs.cloud.google.com/iam/docs/roles-permissions/jobfunctions#iam.securityAuditor">Security Auditor</a> ( <code>roles/ iam.securityAuditor</code> )</p></td>
</tr>
<tr class="odd">
<td><code>iap. tunnelInstances. setIamPolicy</code></td>
<td><p><a href="https://docs.cloud.google.com/iam/docs/roles-overview#basic">Admin</a> ( <code>roles/ admin</code> )</p>
<p><a href="https://docs.cloud.google.com/iam/docs/roles-overview#basic">Owner (Legacy)</a> ( <code>roles/ owner</code> )</p>
<p><a href="https://docs.cloud.google.com/iam/docs/roles-permissions/iam#iam.securityAdmin">Security Admin</a> ( <code>roles/ iam.securityAdmin</code> )</p>
<p><a href="https://docs.cloud.google.com/iam/docs/roles-permissions/iap#iap.admin">IAP Policy Admin</a> ( <code>roles/ iap.admin</code> )</p></td>
</tr>
<tr class="even">
<td><code>iap. tunnelLocations. getIamPolicy</code></td>
<td><p><a href="https://docs.cloud.google.com/iam/docs/roles-overview#basic">Admin</a> ( <code>roles/ admin</code> )</p>
<p><a href="https://docs.cloud.google.com/iam/docs/roles-overview#basic">Owner (Legacy)</a> ( <code>roles/ owner</code> )</p>
<p><a href="https://docs.cloud.google.com/iam/docs/roles-permissions/iam#iam.securityAdmin">Security Admin</a> ( <code>roles/ iam.securityAdmin</code> )</p>
<p><a href="https://docs.cloud.google.com/iam/docs/roles-permissions/iam#iam.securityReviewer">Security Reviewer</a> ( <code>roles/ iam.securityReviewer</code> )</p>
<p><a href="https://docs.cloud.google.com/iam/docs/roles-permissions/iap#iap.admin">IAP Policy Admin</a> ( <code>roles/ iap.admin</code> )</p>
<p><a href="https://docs.cloud.google.com/iam/docs/roles-permissions/jobfunctions#iam.securityAuditor">Security Auditor</a> ( <code>roles/ iam.securityAuditor</code> )</p></td>
</tr>
<tr class="odd">
<td><code>iap. tunnelLocations. setIamPolicy</code></td>
<td><p><a href="https://docs.cloud.google.com/iam/docs/roles-overview#basic">Admin</a> ( <code>roles/ admin</code> )</p>
<p><a href="https://docs.cloud.google.com/iam/docs/roles-overview#basic">Owner (Legacy)</a> ( <code>roles/ owner</code> )</p>
<p><a href="https://docs.cloud.google.com/iam/docs/roles-permissions/iam#iam.securityAdmin">Security Admin</a> ( <code>roles/ iam.securityAdmin</code> )</p>
<p><a href="https://docs.cloud.google.com/iam/docs/roles-permissions/iap#iap.admin">IAP Policy Admin</a> ( <code>roles/ iap.admin</code> )</p></td>
</tr>
<tr class="even">
<td><code>iap.tunnelZones.getIamPolicy</code></td>
<td><p><a href="https://docs.cloud.google.com/iam/docs/roles-overview#basic">Admin</a> ( <code>roles/ admin</code> )</p>
<p><a href="https://docs.cloud.google.com/iam/docs/roles-overview#basic">Owner (Legacy)</a> ( <code>roles/ owner</code> )</p>
<p><a href="https://docs.cloud.google.com/iam/docs/roles-permissions/iam#iam.securityAdmin">Security Admin</a> ( <code>roles/ iam.securityAdmin</code> )</p>
<p><a href="https://docs.cloud.google.com/iam/docs/roles-permissions/iam#iam.securityReviewer">Security Reviewer</a> ( <code>roles/ iam.securityReviewer</code> )</p>
<p><a href="https://docs.cloud.google.com/iam/docs/roles-permissions/iap#iap.admin">IAP Policy Admin</a> ( <code>roles/ iap.admin</code> )</p>
<p><a href="https://docs.cloud.google.com/iam/docs/roles-permissions/jobfunctions#iam.securityAuditor">Security Auditor</a> ( <code>roles/ iam.securityAuditor</code> )</p></td>
</tr>
<tr class="odd">
<td><code>iap.tunnelZones.setIamPolicy</code></td>
<td><p><a href="https://docs.cloud.google.com/iam/docs/roles-overview#basic">Admin</a> ( <code>roles/ admin</code> )</p>
<p><a href="https://docs.cloud.google.com/iam/docs/roles-overview#basic">Owner (Legacy)</a> ( <code>roles/ owner</code> )</p>
<p><a href="https://docs.cloud.google.com/iam/docs/roles-permissions/iam#iam.securityAdmin">Security Admin</a> ( <code>roles/ iam.securityAdmin</code> )</p>
<p><a href="https://docs.cloud.google.com/iam/docs/roles-permissions/iap#iap.admin">IAP Policy Admin</a> ( <code>roles/ iap.admin</code> )</p></td>
</tr>
<tr class="even">
<td><code>iap.tunnelinstances.remediate</code></td>
<td><p><a href="https://docs.cloud.google.com/iam/docs/roles-overview#basic">Admin</a> ( <code>roles/ admin</code> )</p>
<p><a href="https://docs.cloud.google.com/iam/docs/roles-overview#basic">Owner (Legacy)</a> ( <code>roles/ owner</code> )</p>
<p><a href="https://docs.cloud.google.com/iam/docs/roles-permissions/iap#iap.admin">IAP Policy Admin</a> ( <code>roles/ iap.admin</code> )</p>
<p><a href="https://docs.cloud.google.com/iam/docs/roles-permissions/iap#iap.remediatorUser">IAP-secured Resource Remediator User</a> ( <code>roles/ iap.remediatorUser</code> )</p></td>
</tr>
<tr class="odd">
<td><code>iap.web.getIamPolicy</code></td>
<td><p><a href="https://docs.cloud.google.com/iam/docs/roles-overview#basic">Admin</a> ( <code>roles/ admin</code> )</p>
<p><a href="https://docs.cloud.google.com/iam/docs/roles-overview#basic">Owner (Legacy)</a> ( <code>roles/ owner</code> )</p>
<p><a href="https://docs.cloud.google.com/iam/docs/roles-permissions/iam#iam.securityAdmin">Security Admin</a> ( <code>roles/ iam.securityAdmin</code> )</p>
<p><a href="https://docs.cloud.google.com/iam/docs/roles-permissions/iam#iam.securityReviewer">Security Reviewer</a> ( <code>roles/ iam.securityReviewer</code> )</p>
<p><a href="https://docs.cloud.google.com/iam/docs/roles-permissions/iap#iap.admin">IAP Policy Admin</a> ( <code>roles/ iap.admin</code> )</p>
<p><a href="https://docs.cloud.google.com/iam/docs/roles-permissions/jobfunctions#iam.securityAuditor">Security Auditor</a> ( <code>roles/ iam.securityAuditor</code> )</p>
<p><a href="https://docs.cloud.google.com/iam/docs/roles-permissions/wiz#wiz.cloudInventoryViewer">Wiz Cloud Inventory Viewer</a> ( <code>roles/ wiz.cloudInventoryViewer</code> )</p></td>
</tr>
<tr class="even">
<td><code>iap.web.getSettings</code></td>
<td><p><a href="https://docs.cloud.google.com/iam/docs/roles-overview#basic">Admin</a> ( <code>roles/ admin</code> )</p>
<p><a href="https://docs.cloud.google.com/iam/docs/roles-overview#basic">Owner (Legacy)</a> ( <code>roles/ owner</code> )</p>
<p><a href="https://docs.cloud.google.com/iam/docs/roles-overview#basic">Writer</a> ( <code>roles/ writer</code> )</p>
<p><a href="https://docs.cloud.google.com/iam/docs/roles-overview#basic">Editor (Legacy)</a> ( <code>roles/ editor</code> )</p>
<p><a href="https://docs.cloud.google.com/iam/docs/roles-overview#basic">Reader</a> ( <code>roles/ reader</code> )</p>
<p><a href="https://docs.cloud.google.com/iam/docs/roles-overview#basic">Viewer (Legacy)</a> ( <code>roles/ viewer</code> )</p>
<p><a href="https://docs.cloud.google.com/iam/docs/roles-permissions/iap#iap.admin">IAP Policy Admin</a> ( <code>roles/ iap.admin</code> )</p>
<p><a href="https://docs.cloud.google.com/iam/docs/roles-permissions/iap#iap.editor">IAP Policy Editor</a> ( <code>roles/ iap.editor</code> )</p>
<p><a href="https://docs.cloud.google.com/iam/docs/roles-permissions/iap#iap.viewer">IAP Policy Viewer</a> ( <code>roles/ iap.viewer</code> )</p>
<p><a href="https://docs.cloud.google.com/iam/docs/roles-permissions/jobfunctions#iam.supportUser">Support User</a> ( <code>roles/ iam.supportUser</code> )</p>
<p><a href="https://docs.cloud.google.com/iam/docs/roles-permissions/iap#iap.settingsAdmin">IAP Settings Admin</a> ( <code>roles/ iap.settingsAdmin</code> )</p>
<p>Service agent roles</p>
<blockquote>
<strong>Warning:</strong> Don't grant service agent roles to any principals except <a href="https://docs.cloud.google.com/iam/docs/service-agents">service agents</a> .
</blockquote>
<ul>
<li><a href="https://docs.cloud.google.com/iam/docs/roles-permissions/firebase#firebase.managementServiceAgent">Firebase Service Management Service Agent</a> ( <code>roles/ firebase.managementServiceAgent</code> )</li>
</ul></td>
</tr>
<tr class="odd">
<td><code>iap.web.setIamPolicy</code></td>
<td><p><a href="https://docs.cloud.google.com/iam/docs/roles-overview#basic">Admin</a> ( <code>roles/ admin</code> )</p>
<p><a href="https://docs.cloud.google.com/iam/docs/roles-overview#basic">Owner (Legacy)</a> ( <code>roles/ owner</code> )</p>
<p><a href="https://docs.cloud.google.com/iam/docs/roles-permissions/iam#iam.securityAdmin">Security Admin</a> ( <code>roles/ iam.securityAdmin</code> )</p>
<p><a href="https://docs.cloud.google.com/iam/docs/roles-permissions/iap#iap.admin">IAP Policy Admin</a> ( <code>roles/ iap.admin</code> )</p></td>
</tr>
<tr class="even">
<td><code>iap.web.updateSettings</code></td>
<td><p><a href="https://docs.cloud.google.com/iam/docs/roles-overview#basic">Admin</a> ( <code>roles/ admin</code> )</p>
<p><a href="https://docs.cloud.google.com/iam/docs/roles-overview#basic">Owner (Legacy)</a> ( <code>roles/ owner</code> )</p>
<p><a href="https://docs.cloud.google.com/iam/docs/roles-overview#basic">Writer</a> ( <code>roles/ writer</code> )</p>
<p><a href="https://docs.cloud.google.com/iam/docs/roles-overview#basic">Editor (Legacy)</a> ( <code>roles/ editor</code> )</p>
<p><a href="https://docs.cloud.google.com/iam/docs/roles-permissions/iap#iap.admin">IAP Policy Admin</a> ( <code>roles/ iap.admin</code> )</p>
<p><a href="https://docs.cloud.google.com/iam/docs/roles-permissions/iap#iap.editor">IAP Policy Editor</a> ( <code>roles/ iap.editor</code> )</p>
<p><a href="https://docs.cloud.google.com/iam/docs/roles-permissions/iap#iap.settingsAdmin">IAP Settings Admin</a> ( <code>roles/ iap.settingsAdmin</code> )</p>
<p>Service agent roles</p>
<blockquote>
<strong>Warning:</strong> Don't grant service agent roles to any principals except <a href="https://docs.cloud.google.com/iam/docs/service-agents">service agents</a> .
</blockquote>
<ul>
<li><a href="https://docs.cloud.google.com/iam/docs/roles-permissions/firebase#firebase.managementServiceAgent">Firebase Service Management Service Agent</a> ( <code>roles/ firebase.managementServiceAgent</code> )</li>
</ul></td>
</tr>
<tr class="odd">
<td><code>iap. webServiceVersions. accessViaIAP</code></td>
<td><p><a href="https://docs.cloud.google.com/iam/docs/roles-permissions/iap#iap.httpsResourceAccessor">IAP-secured Web App User</a> ( <code>roles/ iap.httpsResourceAccessor</code> )</p></td>
</tr>
<tr class="even">
<td><code>iap. webServiceVersions. egressViaIAP</code></td>
<td><p><a href="https://docs.cloud.google.com/iam/docs/roles-permissions/iap#iap.egressor">IAP-secured Egressor</a> ( <code>roles/ iap.egressor</code> )</p></td>
</tr>
<tr class="odd">
<td><code>iap. webServiceVersions. getIamPolicy</code></td>
<td><p><a href="https://docs.cloud.google.com/iam/docs/roles-overview#basic">Admin</a> ( <code>roles/ admin</code> )</p>
<p><a href="https://docs.cloud.google.com/iam/docs/roles-overview#basic">Owner (Legacy)</a> ( <code>roles/ owner</code> )</p>
<p><a href="https://docs.cloud.google.com/iam/docs/roles-permissions/iam#iam.securityAdmin">Security Admin</a> ( <code>roles/ iam.securityAdmin</code> )</p>
<p><a href="https://docs.cloud.google.com/iam/docs/roles-permissions/iam#iam.securityReviewer">Security Reviewer</a> ( <code>roles/ iam.securityReviewer</code> )</p>
<p><a href="https://docs.cloud.google.com/iam/docs/roles-permissions/iap#iap.admin">IAP Policy Admin</a> ( <code>roles/ iap.admin</code> )</p>
<p><a href="https://docs.cloud.google.com/iam/docs/roles-permissions/jobfunctions#iam.securityAuditor">Security Auditor</a> ( <code>roles/ iam.securityAuditor</code> )</p></td>
</tr>
<tr class="even">
<td><code>iap. webServiceVersions. getSettings</code></td>
<td><p><a href="https://docs.cloud.google.com/iam/docs/roles-overview#basic">Admin</a> ( <code>roles/ admin</code> )</p>
<p><a href="https://docs.cloud.google.com/iam/docs/roles-overview#basic">Owner (Legacy)</a> ( <code>roles/ owner</code> )</p>
<p><a href="https://docs.cloud.google.com/iam/docs/roles-overview#basic">Writer</a> ( <code>roles/ writer</code> )</p>
<p><a href="https://docs.cloud.google.com/iam/docs/roles-overview#basic">Editor (Legacy)</a> ( <code>roles/ editor</code> )</p>
<p><a href="https://docs.cloud.google.com/iam/docs/roles-overview#basic">Reader</a> ( <code>roles/ reader</code> )</p>
<p><a href="https://docs.cloud.google.com/iam/docs/roles-overview#basic">Viewer (Legacy)</a> ( <code>roles/ viewer</code> )</p>
<p><a href="https://docs.cloud.google.com/iam/docs/roles-permissions/iap#iap.admin">IAP Policy Admin</a> ( <code>roles/ iap.admin</code> )</p>
<p><a href="https://docs.cloud.google.com/iam/docs/roles-permissions/iap#iap.editor">IAP Policy Editor</a> ( <code>roles/ iap.editor</code> )</p>
<p><a href="https://docs.cloud.google.com/iam/docs/roles-permissions/iap#iap.viewer">IAP Policy Viewer</a> ( <code>roles/ iap.viewer</code> )</p>
<p><a href="https://docs.cloud.google.com/iam/docs/roles-permissions/jobfunctions#iam.supportUser">Support User</a> ( <code>roles/ iam.supportUser</code> )</p>
<p><a href="https://docs.cloud.google.com/iam/docs/roles-permissions/iap#iap.settingsAdmin">IAP Settings Admin</a> ( <code>roles/ iap.settingsAdmin</code> )</p></td>
</tr>
<tr class="odd">
<td><code>iap. webServiceVersions. remediate</code></td>
<td><p><a href="https://docs.cloud.google.com/iam/docs/roles-overview#basic">Admin</a> ( <code>roles/ admin</code> )</p>
<p><a href="https://docs.cloud.google.com/iam/docs/roles-overview#basic">Owner (Legacy)</a> ( <code>roles/ owner</code> )</p>
<p><a href="https://docs.cloud.google.com/iam/docs/roles-permissions/iap#iap.admin">IAP Policy Admin</a> ( <code>roles/ iap.admin</code> )</p>
<p><a href="https://docs.cloud.google.com/iam/docs/roles-permissions/iap#iap.remediatorUser">IAP-secured Resource Remediator User</a> ( <code>roles/ iap.remediatorUser</code> )</p></td>
</tr>
<tr class="even">
<td><code>iap. webServiceVersions. setIamPolicy</code></td>
<td><p><a href="https://docs.cloud.google.com/iam/docs/roles-overview#basic">Admin</a> ( <code>roles/ admin</code> )</p>
<p><a href="https://docs.cloud.google.com/iam/docs/roles-overview#basic">Owner (Legacy)</a> ( <code>roles/ owner</code> )</p>
<p><a href="https://docs.cloud.google.com/iam/docs/roles-permissions/iam#iam.securityAdmin">Security Admin</a> ( <code>roles/ iam.securityAdmin</code> )</p>
<p><a href="https://docs.cloud.google.com/iam/docs/roles-permissions/iap#iap.admin">IAP Policy Admin</a> ( <code>roles/ iap.admin</code> )</p></td>
</tr>
<tr class="odd">
<td><code>iap. webServiceVersions. updateSettings</code></td>
<td><p><a href="https://docs.cloud.google.com/iam/docs/roles-overview#basic">Admin</a> ( <code>roles/ admin</code> )</p>
<p><a href="https://docs.cloud.google.com/iam/docs/roles-overview#basic">Owner (Legacy)</a> ( <code>roles/ owner</code> )</p>
<p><a href="https://docs.cloud.google.com/iam/docs/roles-overview#basic">Writer</a> ( <code>roles/ writer</code> )</p>
<p><a href="https://docs.cloud.google.com/iam/docs/roles-overview#basic">Editor (Legacy)</a> ( <code>roles/ editor</code> )</p>
<p><a href="https://docs.cloud.google.com/iam/docs/roles-permissions/iap#iap.admin">IAP Policy Admin</a> ( <code>roles/ iap.admin</code> )</p>
<p><a href="https://docs.cloud.google.com/iam/docs/roles-permissions/iap#iap.editor">IAP Policy Editor</a> ( <code>roles/ iap.editor</code> )</p>
<p><a href="https://docs.cloud.google.com/iam/docs/roles-permissions/iap#iap.settingsAdmin">IAP Settings Admin</a> ( <code>roles/ iap.settingsAdmin</code> )</p></td>
</tr>
<tr class="even">
<td><code>iap.webServices.getIamPolicy</code></td>
<td><p><a href="https://docs.cloud.google.com/iam/docs/roles-overview#basic">Admin</a> ( <code>roles/ admin</code> )</p>
<p><a href="https://docs.cloud.google.com/iam/docs/roles-overview#basic">Owner (Legacy)</a> ( <code>roles/ owner</code> )</p>
<p><a href="https://docs.cloud.google.com/iam/docs/roles-permissions/iam#iam.securityAdmin">Security Admin</a> ( <code>roles/ iam.securityAdmin</code> )</p>
<p><a href="https://docs.cloud.google.com/iam/docs/roles-permissions/iam#iam.securityReviewer">Security Reviewer</a> ( <code>roles/ iam.securityReviewer</code> )</p>
<p><a href="https://docs.cloud.google.com/iam/docs/roles-permissions/iap#iap.admin">IAP Policy Admin</a> ( <code>roles/ iap.admin</code> )</p>
<p><a href="https://docs.cloud.google.com/iam/docs/roles-permissions/jobfunctions#iam.securityAuditor">Security Auditor</a> ( <code>roles/ iam.securityAuditor</code> )</p></td>
</tr>
<tr class="odd">
<td><code>iap.webServices.getSettings</code></td>
<td><p><a href="https://docs.cloud.google.com/iam/docs/roles-overview#basic">Admin</a> ( <code>roles/ admin</code> )</p>
<p><a href="https://docs.cloud.google.com/iam/docs/roles-overview#basic">Owner (Legacy)</a> ( <code>roles/ owner</code> )</p>
<p><a href="https://docs.cloud.google.com/iam/docs/roles-overview#basic">Writer</a> ( <code>roles/ writer</code> )</p>
<p><a href="https://docs.cloud.google.com/iam/docs/roles-overview#basic">Editor (Legacy)</a> ( <code>roles/ editor</code> )</p>
<p><a href="https://docs.cloud.google.com/iam/docs/roles-overview#basic">Reader</a> ( <code>roles/ reader</code> )</p>
<p><a href="https://docs.cloud.google.com/iam/docs/roles-overview#basic">Viewer (Legacy)</a> ( <code>roles/ viewer</code> )</p>
<p><a href="https://docs.cloud.google.com/iam/docs/roles-permissions/iap#iap.admin">IAP Policy Admin</a> ( <code>roles/ iap.admin</code> )</p>
<p><a href="https://docs.cloud.google.com/iam/docs/roles-permissions/iap#iap.editor">IAP Policy Editor</a> ( <code>roles/ iap.editor</code> )</p>
<p><a href="https://docs.cloud.google.com/iam/docs/roles-permissions/iap#iap.viewer">IAP Policy Viewer</a> ( <code>roles/ iap.viewer</code> )</p>
<p><a href="https://docs.cloud.google.com/iam/docs/roles-permissions/jobfunctions#iam.supportUser">Support User</a> ( <code>roles/ iam.supportUser</code> )</p>
<p><a href="https://docs.cloud.google.com/iam/docs/roles-permissions/iap#iap.settingsAdmin">IAP Settings Admin</a> ( <code>roles/ iap.settingsAdmin</code> )</p></td>
</tr>
<tr class="even">
<td><code>iap.webServices.setIamPolicy</code></td>
<td><p><a href="https://docs.cloud.google.com/iam/docs/roles-overview#basic">Admin</a> ( <code>roles/ admin</code> )</p>
<p><a href="https://docs.cloud.google.com/iam/docs/roles-overview#basic">Owner (Legacy)</a> ( <code>roles/ owner</code> )</p>
<p><a href="https://docs.cloud.google.com/iam/docs/roles-permissions/iam#iam.securityAdmin">Security Admin</a> ( <code>roles/ iam.securityAdmin</code> )</p>
<p><a href="https://docs.cloud.google.com/iam/docs/roles-permissions/iap#iap.admin">IAP Policy Admin</a> ( <code>roles/ iap.admin</code> )</p></td>
</tr>
<tr class="odd">
<td><code>iap.webServices.updateSettings</code></td>
<td><p><a href="https://docs.cloud.google.com/iam/docs/roles-overview#basic">Admin</a> ( <code>roles/ admin</code> )</p>
<p><a href="https://docs.cloud.google.com/iam/docs/roles-overview#basic">Owner (Legacy)</a> ( <code>roles/ owner</code> )</p>
<p><a href="https://docs.cloud.google.com/iam/docs/roles-overview#basic">Writer</a> ( <code>roles/ writer</code> )</p>
<p><a href="https://docs.cloud.google.com/iam/docs/roles-overview#basic">Editor (Legacy)</a> ( <code>roles/ editor</code> )</p>
<p><a href="https://docs.cloud.google.com/iam/docs/roles-permissions/iap#iap.admin">IAP Policy Admin</a> ( <code>roles/ iap.admin</code> )</p>
<p><a href="https://docs.cloud.google.com/iam/docs/roles-permissions/iap#iap.editor">IAP Policy Editor</a> ( <code>roles/ iap.editor</code> )</p>
<p><a href="https://docs.cloud.google.com/iam/docs/roles-permissions/iap#iap.settingsAdmin">IAP Settings Admin</a> ( <code>roles/ iap.settingsAdmin</code> )</p></td>
</tr>
<tr class="even">
<td><code>iap.webTypes.getIamPolicy</code></td>
<td><p><a href="https://docs.cloud.google.com/iam/docs/roles-overview#basic">Admin</a> ( <code>roles/ admin</code> )</p>
<p><a href="https://docs.cloud.google.com/iam/docs/roles-overview#basic">Owner (Legacy)</a> ( <code>roles/ owner</code> )</p>
<p><a href="https://docs.cloud.google.com/iam/docs/roles-permissions/iam#iam.securityAdmin">Security Admin</a> ( <code>roles/ iam.securityAdmin</code> )</p>
<p><a href="https://docs.cloud.google.com/iam/docs/roles-permissions/iam#iam.securityReviewer">Security Reviewer</a> ( <code>roles/ iam.securityReviewer</code> )</p>
<p><a href="https://docs.cloud.google.com/iam/docs/roles-permissions/iap#iap.admin">IAP Policy Admin</a> ( <code>roles/ iap.admin</code> )</p>
<p><a href="https://docs.cloud.google.com/iam/docs/roles-permissions/jobfunctions#iam.securityAuditor">Security Auditor</a> ( <code>roles/ iam.securityAuditor</code> )</p></td>
</tr>
<tr class="odd">
<td><code>iap.webTypes.getSettings</code></td>
<td><p><a href="https://docs.cloud.google.com/iam/docs/roles-overview#basic">Admin</a> ( <code>roles/ admin</code> )</p>
<p><a href="https://docs.cloud.google.com/iam/docs/roles-overview#basic">Owner (Legacy)</a> ( <code>roles/ owner</code> )</p>
<p><a href="https://docs.cloud.google.com/iam/docs/roles-overview#basic">Writer</a> ( <code>roles/ writer</code> )</p>
<p><a href="https://docs.cloud.google.com/iam/docs/roles-overview#basic">Editor (Legacy)</a> ( <code>roles/ editor</code> )</p>
<p><a href="https://docs.cloud.google.com/iam/docs/roles-overview#basic">Reader</a> ( <code>roles/ reader</code> )</p>
<p><a href="https://docs.cloud.google.com/iam/docs/roles-overview#basic">Viewer (Legacy)</a> ( <code>roles/ viewer</code> )</p>
<p><a href="https://docs.cloud.google.com/iam/docs/roles-permissions/iap#iap.admin">IAP Policy Admin</a> ( <code>roles/ iap.admin</code> )</p>
<p><a href="https://docs.cloud.google.com/iam/docs/roles-permissions/iap#iap.editor">IAP Policy Editor</a> ( <code>roles/ iap.editor</code> )</p>
<p><a href="https://docs.cloud.google.com/iam/docs/roles-permissions/iap#iap.viewer">IAP Policy Viewer</a> ( <code>roles/ iap.viewer</code> )</p>
<p><a href="https://docs.cloud.google.com/iam/docs/roles-permissions/jobfunctions#iam.supportUser">Support User</a> ( <code>roles/ iam.supportUser</code> )</p>
<p><a href="https://docs.cloud.google.com/iam/docs/roles-permissions/iap#iap.settingsAdmin">IAP Settings Admin</a> ( <code>roles/ iap.settingsAdmin</code> )</p></td>
</tr>
<tr class="even">
<td><code>iap.webTypes.setIamPolicy</code></td>
<td><p><a href="https://docs.cloud.google.com/iam/docs/roles-overview#basic">Admin</a> ( <code>roles/ admin</code> )</p>
<p><a href="https://docs.cloud.google.com/iam/docs/roles-overview#basic">Owner (Legacy)</a> ( <code>roles/ owner</code> )</p>
<p><a href="https://docs.cloud.google.com/iam/docs/roles-permissions/iam#iam.securityAdmin">Security Admin</a> ( <code>roles/ iam.securityAdmin</code> )</p>
<p><a href="https://docs.cloud.google.com/iam/docs/roles-permissions/iap#iap.admin">IAP Policy Admin</a> ( <code>roles/ iap.admin</code> )</p></td>
</tr>
<tr class="odd">
<td><code>iap.webTypes.updateSettings</code></td>
<td><p><a href="https://docs.cloud.google.com/iam/docs/roles-overview#basic">Admin</a> ( <code>roles/ admin</code> )</p>
<p><a href="https://docs.cloud.google.com/iam/docs/roles-overview#basic">Owner (Legacy)</a> ( <code>roles/ owner</code> )</p>
<p><a href="https://docs.cloud.google.com/iam/docs/roles-overview#basic">Writer</a> ( <code>roles/ writer</code> )</p>
<p><a href="https://docs.cloud.google.com/iam/docs/roles-overview#basic">Editor (Legacy)</a> ( <code>roles/ editor</code> )</p>
<p><a href="https://docs.cloud.google.com/iam/docs/roles-permissions/iap#iap.admin">IAP Policy Admin</a> ( <code>roles/ iap.admin</code> )</p>
<p><a href="https://docs.cloud.google.com/iam/docs/roles-permissions/iap#iap.editor">IAP Policy Editor</a> ( <code>roles/ iap.editor</code> )</p>
<p><a href="https://docs.cloud.google.com/iam/docs/roles-permissions/iap#iap.settingsAdmin">IAP Settings Admin</a> ( <code>roles/ iap.settingsAdmin</code> )</p></td>
</tr>
</tbody>
</table>
