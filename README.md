# Jira Integration for Flows

Comprehensive Jira integration for DevOps teams. Automate issue management, track deployments, manage releases, and integrate Jira workflows with your CI/CD pipelines.

## Features

### Issue Management

- **Create & Update Issues**: Full issue lifecycle with custom fields, labels, and assignees
- **Transition Issues**: Move issues through workflows with proper state management
- **Search & Filter**: Powerful JQL-based searching with pagination
- **Link Issues**: Create relationships between issues for dependency tracking
- **Comments & Collaboration**: Add comments, watchers, and external links

### Release Management

- **Version Control**: Create and manage project versions/releases
- **Deployment Tracking**: Track releases from development to production
- **Release Notes**: Automate changelog generation from issues

### Real-time Integration

- **Webhook Events**: Live updates for issue changes, comments, and releases
- **Event Processing**: React to Jira events in your Flows workflows
- **Secure Verification**: HMAC signature verification for webhook security

### User Management

- **User Lookup**: Find users by email or account ID
- **Team Coordination**: Send notifications and manage assignments

## Quick Start

### 1. Configure Jira Connection

Pick the authentication method that matches your Jira deployment.

#### Atlassian Cloud – classic API token

1. Go to [Atlassian API tokens](https://id.atlassian.com/manage-profile/security/api-tokens)
2. Click **Create API token** and copy it
3. Configure the app:
   - **Jira URL**: `https://your-domain.atlassian.net`
   - **Email**: your Atlassian account email
   - **API Token**: the token from step 2

#### Atlassian Cloud – scoped API token

Scoped tokens can't call your site URL directly; requests must go through the Atlassian API gateway.

1. Find your Cloud ID by opening `https://your-domain.atlassian.net/_edge/tenant_info` (returns `{"cloudId": "..."}`)
2. Go to [Atlassian API tokens](https://id.atlassian.com/manage-profile/security/api-tokens), click **Create API token with scopes**, select **Jira** and grant the scopes below
3. Configure the app:
   - **Jira URL**: `https://api.atlassian.com/ex/jira/{cloudId}`
   - **Email**: your Atlassian account email
   - **API Token**: the scoped token

**Minimum scopes required for the app to connect** (choose either set):

| Classic scopes                     | Granular scopes                                                                                                                                                                              |
| ---------------------------------- | -------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------- |
| `read:jira-user`, `read:jira-work` | `read:user:jira`, `read:group:jira`, `read:application-role:jira`, `read:avatar:jira`, `read:field:jira`, `read:field-configuration:jira`, `read:project:jira`, `read:project-category:jira` |

**Additional scopes for write blocks.** Blocks that create or modify data (Create/Update/Transition Issue, Add Comment, Assign Issue, Link Issues, Create/Update Version, etc.) also need write access, e.g. the classic `write:jira-work` scope. Service Desk blocks additionally need `read:servicedesk-request` and `write:servicedesk-request`.

#### Self-hosted Jira (Server / Data Center)

- **Jira URL**: your instance URL, e.g. `https://jira.yourcompany.com`
- **Email**: your Jira username
- **API Token**: your password or a Personal Access Token

### 2. Set up Webhooks (Optional)

For real-time event processing:

1. In Jira, go to **Settings > System > Webhooks**
2. Click "Create a Webhook"
3. Set webhook URL to the app endpoint URL shown in settings
4. Select events: Issue Created, Issue Updated, Comment Created, Version Released
5. Generate a webhook secret and add it to the app configuration

### 3. Start Automating

Add Jira blocks to your flows and connect them to your DevOps pipelines.

## Available Blocks

### Issue Operations (11 blocks)

- **Create Issue**: Create tickets with full configuration
- **Get Issue**: Retrieve issue details with custom fields
- **Update Issue**: Modify summaries, descriptions, labels, and assignments
- **Search Issues**: JQL-powered search with pagination
- **Transition Issue**: Move issues through workflow states
- **Add Comment**: Rich text comments with ADF formatting
- **Assign Issue**: Set issue assignees
- **Add Watchers**: Subscribe users to issue notifications
- **Link Issues**: Create dependencies and relationships
- **Add External Link**: Connect issues to external resources
- **Send Notification**: Send issue notifications to users and groups

### Project Management (2 blocks)

- **Create Version**: Define new release versions
- **Update Version**: Manage release dates and status

### User Management (1 block)

- **Get User Details**: Find users by email or account ID

### Service Desk (7 blocks)

- **Create Service Desk Request**: Raise customer requests in Jira Service Management
- **Get SLA Information**: Retrieve SLA status for a request
- **Add Request Participants**: Add participants to a request
- **Add Internal Note**: Add an agent-only comment
- **Add Customer Response**: Add a customer-visible comment
- **Get Approvals**: List pending and completed approvals
- **Respond to Approval**: Approve or decline a request

### Webhook Events (4 blocks)

- **Issue Created**: Triggered on new issue creation
- **Issue Updated**: Triggered on issue changes with changelog
- **Comment Created**: Triggered on new comments
- **Version Released**: Triggered on version/release events

## DevOps Integration Patterns

### CI/CD Pipeline Integration

```text
Deployment Success → Update Issue → Transition to Done → Create Release
```

### Incident Management

```text
Alert Triggered → Create Issue → Assign Team → Add Watchers → Track Resolution
```

### Release Automation

```text
Version Created → Search Related Issues → Generate Release Notes → Notify Team
```

### Code Review Integration

```text
PR Merged → Link to Issue → Add Comment → Update Story Points
```

## Authentication & Security

- **API Token Authentication**: Supports classic and scoped Atlassian API tokens (see [Configure Jira Connection](#1-configure-jira-connection))
- **Least Privilege**: Use a scoped token to limit the app to only the Jira operations your flows need
- **Webhook Security**: HMAC-SHA256 signature verification for webhook requests
- **Permission Scoping**: Uses your Jira permissions - only access what you can access
- **Encrypted Storage**: API tokens stored securely with encryption

## Common Use Cases

- **Deployment Tracking**: Automatically update issues when deployments succeed/fail
- **Release Management**: Create versions, track issues, and generate release notes
- **Incident Response**: Auto-create issues from monitoring alerts with proper assignment
- **Sprint Automation**: Update issue status based on CI/CD pipeline results
- **Team Notifications**: Alert teams when critical issues are created or updated
- **Dependency Management**: Link issues to track feature dependencies and blockers

## Technical Details

- **Jira REST API v3**: Uses the latest Jira Cloud API
- **ADF Support**: Rich text formatting using Atlassian Document Format
- **TypeScript**: Full type safety with comprehensive error handling
- **Webhook Processing**: Real-time event handling with proper signature verification
- **JQL Integration**: Full support for Jira Query Language for powerful searching

## Best Practices

- Use JQL search blocks for complex issue queries rather than iterating through lists
- Set up webhook events for real-time automation instead of polling
- Use version management blocks to track releases and deployments
- Link issues to create clear dependency chains for feature development
- Leverage custom fields for DevOps-specific metadata (deployment info, environment details)
