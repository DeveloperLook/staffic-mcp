# Staffic MCP server

Staffic is time tracking and workforce management for remote and hybrid teams. This MCP server lets an AI assistant
read and, with your permission, update your Staffic organization: timesheets, attendance, leave, projects, tasks,
teams, clients, invoices and payroll records.

- **Server URL:** `https://app.staffic.io/backend/api/v1/mcp` (Streamable HTTP, stateless)
- **Sign in:** OAuth with your Staffic account (email, Google or Microsoft), or an API key
- **Website:** https://staffic.io · **Docs:** https://staffic.io/docs · **Support:** info@staffic.io

This repository holds only the public description of the server (`server.json`, `mcp.json` and this README). The
server runs inside Staffic; there is nothing to install.

## Who can use it

The MCP server works for Staffic organizations on the Standard or Elite plan. Payroll, clients, invoices and screen
recordings are Elite features. When a feature isn't part of an organization's plan, the tool answers that it is not
available on this organization's plan.

Every connection belongs to one organization and one person. Tools see what that person may see in Staffic: admins see
the whole organization, members see their own data and the modules an admin gave them.

## What the tools do

| Area | Tools |
| --- | --- |
| Team reports | `getWorkSummary` (worked time, activity, clock in and out, late, early and absent days per member), `getDashboardSummary`, `getMemberPerformance` |
| Timesheets | `getTimesheet`, `getDailyTimesheet`, `getTimeAndActivityReport`, `getManualTimeReport`, `getMemberWorkingTime`, `listTimesheetApprovals` |
| Attendance | `listClockInOut`, `getMemberAttendence` |
| Leave | `getLeaveBalance`, `listLeaveRequests` |
| People and work | `listMembers`, `getUserPersonalDetails`, `getMemberAdditionalInfo`, `getTeams`, `getProjectDetails`, `getTaskDetails`, `getOrganizationDetails`, `getActivitySettings`, `listNotifications`, `listWorkNotes` |
| Clients and money | `getClients`, `getInvoices`, `getPayrollPayables`, `listSalaryPayments`, `listFixedPayments` |
| Screens and apps | `listScreenshots`, `getScreenshotImages`, `listInstantScreenshots`, `getInstantScreenshotImages`, `listScreenRecordings`, `getScreenRecordingDownloads`, `getMemberAppsAndUrls` |
| Changes (read and write keys only) | `addWorkNote`, `applyLeave`, `approveLeave`, `approveTimesheet`, `rejectTimesheet`, `addManualTime`, `createTask`, `updateTask`, `deleteTask`, `manageTaskMembers`, `createProject`, `updateProject`, `deleteProject`, `manageProjectMember`, `createClient`, `updateClient`, `deleteClient`, `createTeam`, `updateTeam`, `deleteTeam`, `manageTeamMember`, `inviteMemberToOrganization`, `sendMemberSalaryPayment`, `sendFixedPayment` |

Every tool has a title and says whether it only reads, changes data or deletes data (`readOnlyHint`,
`destructiveHint`). Read tools never change anything. The payroll tools record a payment in Staffic payroll and email
the member; they move no money.

## Read only or read and write

- **OAuth sign-in** shows the access before you allow it. An app that asks for the `staffic.write` scope gets read and
  write when an organization admin signs in; every other sign-in is read only.
- **API keys** are made in Staffic under Settings, API & MCP, by an organization admin. A read only key lists only the
  read tools; a read and write key lists all of them.

Start with read only. Give write access only when you want the assistant to make changes, and check each change it
proposes before you approve it.

## Set up

### Claude (claude.ai, Claude Desktop, Claude Code)

1. Settings, Connectors, Add custom connector.
2. URL: `https://app.staffic.io/backend/api/v1/mcp`. Leave Client ID and Client Secret empty.
3. Sign in to Staffic and allow access.

Claude Code: `claude mcp add --transport http staffic https://app.staffic.io/backend/api/v1/mcp`, then `/mcp` to sign in.

### Cursor

Settings, MCP, Add server, or `~/.cursor/mcp.json`:

```json
{
  "mcpServers": {
    "staffic": {
      "url": "https://app.staffic.io/backend/api/v1/mcp"
    }
  }
}
```

Cursor opens the Staffic sign-in. To use an API key instead, add
`"headers": { "Authorization": "Bearer stf_mcp_..." }`.

### OpenAI Codex

`~/.codex/config.toml`:

```toml
[mcp_servers.staffic]
url = "https://app.staffic.io/backend/api/v1/mcp"
```

Then run `codex mcp login staffic` to sign in. To use an API key instead, add:

```toml
[mcp_servers.staffic.http_headers]
Authorization = "Bearer stf_mcp_..."
```

### VS Code

Command palette, MCP: Add Server, HTTP, then the URL above; or `.vscode/mcp.json`:

```json
{
  "servers": {
    "staffic": {
      "type": "http",
      "url": "https://app.staffic.io/backend/api/v1/mcp"
    }
  }
}
```

### Other clients

Any client that speaks Streamable HTTP works with the URL and either OAuth or an `Authorization: Bearer stf_mcp_...`
header. A client that only speaks stdio can use a proxy:

```bash
npx -y mcp-remote https://app.staffic.io/backend/api/v1/mcp --header "Authorization: Bearer stf_mcp_..."
```

## OAuth details

- Discovery: `https://app.staffic.io/backend/api/v1/mcp/.well-known/oauth-protected-resource` (also announced in the
  `WWW-Authenticate` header of every 401) and `https://app.staffic.io/.well-known/oauth-authorization-server/backend`
- Dynamic client registration, authorization code with PKCE (S256 only), refresh tokens, `iss` in authorization
  responses (RFC 9207)
- Scopes: `staffic.read`, `staffic.write`, `offline_access`

## Security and privacy

- A key or sign-in is bound to one organization. Tool arguments can't switch organizations.
- API keys are stored hashed. Admins can revoke keys and connected apps at any time in Settings, API & MCP.
- Screenshot and recording files are served only after the server checks they belong to the organization.
- Privacy policy: https://staffic.io/privacy-policy · Terms: https://staffic.io/terms-of-service

## Files here

- `server.json`: the entry for the official MCP Registry (`io.staffic/staffic`)
- `mcp.json`: a client entry to copy
