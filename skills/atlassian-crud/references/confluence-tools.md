# Confluence tools (mcp-atlassian)

Source: https://mcp-atlassian.soomiles.com/docs/tools-reference
Tools marked **[WRITE]** are disabled when `READ_ONLY_MODE=true`.

## Pages

- `confluence_search` – Query content with CQL
- `confluence_get_page` – Retrieve page content
- `confluence_get_page_children` – List child pages
- `confluence_get_space_page_tree` – Display space hierarchy
- `confluence_create_page` – **[WRITE]** Add new page
- `confluence_update_page` – **[WRITE]** Modify page content
- `confluence_update_page_section` – **[WRITE]** Edit page section
- `confluence_delete_page` – **[WRITE]** Remove page
- `confluence_move_page` – **[WRITE]** Relocate page
- `confluence_get_page_history` – View version history
- `confluence_get_page_diff` – Compare page versions
- `confluence_get_page_restrictions` – Check access permissions
- `confluence_set_page_restrictions` – **[WRITE]** Adjust permissions
- `confluence_copy_page` – **[WRITE]** Duplicate page

## Comments & labels

- `confluence_get_comments` – Retrieve page comments
- `confluence_add_comment` – **[WRITE]** Post comment
- `confluence_reply_to_comment` – **[WRITE]** Reply to comment
- `confluence_get_inline_comments` – Fetch inline annotations
- `confluence_add_inline_comment` – **[WRITE]** Add inline note
- `confluence_get_labels` – List page labels
- `confluence_add_label` – **[WRITE]** Tag page

## Attachments

- `confluence_upload_attachment` – **[WRITE]** Add single file
- `confluence_upload_attachments` – **[WRITE]** Add multiple files
- `confluence_get_attachments` – List page attachments
- `confluence_download_attachment` – Retrieve file
- `confluence_download_content_attachments` – Batch file retrieval
- `confluence_delete_attachment` – **[WRITE]** Remove file
- `confluence_get_page_images` – Extract embedded images

## Templates, users & permissions

- `confluence_list_page_templates` – Display available templates
- `confluence_get_page_template` – Retrieve template details
- `confluence_create_page_from_template` – **[WRITE]** Page from template
- `confluence_search_user` – Find users
- `confluence_check_content_permissions` – Verify access rights
- `confluence_get_space_permissions` – Display space access

## Analytics

- `confluence_get_page_views` – Retrieve viewing statistics
