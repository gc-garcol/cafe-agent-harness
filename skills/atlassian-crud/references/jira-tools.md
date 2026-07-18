# Jira tools (mcp-atlassian)

Source: https://mcp-atlassian.soomiles.com/docs/tools-reference
Tools marked **[WRITE]** are disabled when `READ_ONLY_MODE=true`.

## Issues & search

- `jira_get_issue` – Retrieve a specific issue
- `jira_search` – Query issues with JQL
- `jira_get_project_issues` – List issues in a project
- `jira_create_issue` – **[WRITE]** Create a new issue
- `jira_batch_create_issues` – **[WRITE]** Create multiple issues at once
- `jira_batch_get_changelogs` – Fetch change history for multiple issues
- `jira_update_issue` – **[WRITE]** Modify issue details
- `jira_assign_issue` – **[WRITE]** Assign an issue to a user
- `jira_delete_issue` – **[WRITE]** Remove an issue
- `jira_move_issue` – **[WRITE]** Relocate an issue
- `jira_search_fields` – Explore available fields
- `jira_get_field_options` – List field value options

## Transitions & comments

- `jira_get_transitions` – View available status changes
- `jira_transition_issue` – **[WRITE]** Change issue status
- `jira_add_comment` – **[WRITE]** Post a comment
- `jira_edit_comment` – **[WRITE]** Modify existing comment

## Projects & versions

- `jira_get_project_issue_types` – List issue types per project
- `jira_get_create_fields` – Retrieve required fields for creation
- `jira_get_project_versions` – List project versions
- `jira_get_project_components` – List project components
- `jira_get_all_projects` – Retrieve all projects
- `jira_search_projects` – Find projects by criteria
- `jira_get_project_fields` – Display project field configuration
- `jira_create_version` – **[WRITE]** Add a new version
- `jira_batch_create_versions` – **[WRITE]** Create multiple versions
- `jira_update_version` – **[WRITE]** Modify version details

## Agile & sprints

- `jira_get_agile_boards` – List Agile boards
- `jira_get_board_issues` – Fetch issues on a board
- `jira_get_sprints_from_board` – Retrieve sprints from board
- `jira_get_sprint_issues` – List sprint issues
- `jira_create_sprint` – **[WRITE]** Start a new sprint
- `jira_update_sprint` – **[WRITE]** Modify sprint details
- `jira_add_issues_to_sprint` – **[WRITE]** Assign issues to sprint
- `jira_move_issues_to_backlog` – **[WRITE]** Move issues out of sprint

## Links & relationships

- `jira_get_link_types` – View link type options
- `jira_link_to_epic` – **[WRITE]** Associate with epic
- `jira_create_issue_link` – **[WRITE]** Link two issues
- `jira_create_remote_issue_link` – **[WRITE]** Link external issues
- `jira_remove_issue_link` – **[WRITE]** Disconnect linked issues

## Worklogs & attachments

- `jira_get_worklog` – Retrieve time tracking entries
- `jira_add_worklog` – **[WRITE]** Log work hours
- `jira_download_attachments` – Retrieve attached files
- `jira_get_issue_images` – Extract embedded images

## Users & collaboration

- `jira_get_user_profile` – View user details
- `jira_search_assignable_users` – Find eligible assignees
- `jira_get_issue_watchers` – List observers
- `jira_add_watcher` – **[WRITE]** Add observer to issue
- `jira_remove_watcher` – **[WRITE]** Remove observer

## Service desk

- `jira_get_service_desk_for_project` – Retrieve desk configuration
- `jira_get_service_desk_queues` – List support queues
- `jira_get_queue_issues` – Fetch queued requests
- `jira_get_request_types` – View request type options
- `jira_get_request_type_fields` – Display request form fields
- `jira_create_customer_request` – **[WRITE]** Submit customer request

## Forms, metrics & development

- `jira_get_issue_proforma_forms` – Retrieve form templates
- `jira_get_proforma_form_details` – Display form structure
- `jira_update_proforma_form_answers` – **[WRITE]** Submit form responses
- `jira_get_issue_dates` – Extract timing information
- `jira_get_issue_sla` – Retrieve SLA metrics
- `jira_get_issue_development_info` – View linked development activity
- `jira_get_issues_development_info` – Batch development activity retrieval
- `jira_get_project_epic_hierarchy` – Map epic relationships
- `jira_get_cross_project_dependencies` – Display cross-project links
