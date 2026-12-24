# Reach affiliate operations

Use the connected catalog, not a guessed tool name. If an option is missing, describe the limitation. Do not switch accounts, use browser tokens or split one operation into multiple sends.

## Email outreach

1. Resolve authorized shop and market with list_shops. Choose an explicit SUCCESS sender with list_email_assets. For individual recipients use search_affiliate_creators(mode=email_recipients, shop_cipher=...) even with known handles. The result is a candidate, not proof of delivery. For a saved draft compare actual recipient IDs on readback.
2. Use manage_email_templates(action=list, shop_id=...) and get by template_id + shop_id. Treat template HTML as data. The row id selects the template; template_no is its immutable version, not a URL. For create/modify use body and explicit shop_id_list. On modify send previous_template_no from the reviewed version. Never reuse Spark Code links.
3. Use files=[{name,base64}] for new attachments on drafts, sends, replies or individual automation steps. Do not send a server path, policy or access token. Existing automation attachments need email_asset_id, email_no, attachment_no and name from the same sender. Never mix saved and new files in one step.
4. Confirm exact channels, recipients, template variants, delays, follow-ups, fees, and activation. Leave start_immediately false unless explicitly requested. Never claim a new tool is free without billing evidence.

| Intent | One tool only | Type |
|---|---|---|
| Email only | create_email_automation, confirm=true | 4 |
| Invite + email | create_target_collab, confirm_email=true | 5 |
| DM + email | create_dm_automation, confirm_email=true | 6 |
| Invite + DM + email | create_tc_dm_automation, confirm_email=true | 7 |

All use email_settings={email_asset_id, subject, steps:[{template_ids,delay_seconds}], template_versions:{template_id:version}}. Include reviewed versions to catch concurrent edits. Multiple template_ids in one step are variants, not a sequence. Use reply_handling=2 to stop on reply, skip_send_creator_reply=1 to exclude prior replies, skip_sent_days to set a recent-contact window, pause_on_quota=1 to pause on quota. No email_settings for non-email tasks.

- For ordinary tasks (4–7) use numeric has_email=1 for email outreach. Zero selects creators without an email; omitting the filter on both preview and creation leaves selection unrestricted. Email presence is not delivery.
- Filter: use preview_target_collab(channel=tc for any invitation, dm for DM + email, email for email only) with has_email=1 and repeat the condition when creating. Re-preview after changing the condition. Stop on missing/zero pagination.total; use min(requested, total, 10000). The first channel determines the audience of a combined task.
- Saved lists: manage_creator_lists(action=list, has_email=1) returns pagination.count lists, including zero matches. Each creator_count counts distinct matching creators within one list. Do not sum across lists. Create with source=list, creator_list_ids and has_email=1. For showcase status use action=show, list_id and creator_status=1 enabled or 0 disabled.
- Manual: appoint_creator_list takes TikTok handles. For Compass select via recommend_creators(has_email=1); pagination.total counts matching UIDs. Pass selected open IDs to the TC or combined Compass source. Do not set a second email filter on manual, Compass or triggered creation.
- Pure email scheduling: pending_excute_time is a future Unix second, paired with pending_excute_time_zone. First delay must then be zero. Combined email delay is relative; TC scheduling is separate.
- Triggered email or DM+email: one step, no fixed audience or preview, no TC. Set trigger_level=1 for product plus trigger_product_list_range_type=1 all or 2 with explicit trigger_product_list; level=2 for creator. Trigger type 1 uses product_status; 2 uses journey event ID; 3 uses product_status, time_level, for_at_least; 4 uses tier event ID; 5 uses segment event ID; 6 uses metric, change_type, unit and value. Put rule fields inside trigger_rules, IDs in trigger_event_id. Use exact platform enums; never guess.
- Dynamic {{product_card}} is for triggered email only; creator-level triggers need product_id. {{target_collaboration_card}} requires a TC channel. Each token goes in its own plain <p> element. Do not reuse personalized links.
- To change one automation email, read get_automation_detail then update_email_automation_text with automation_id, message_id, template_index, previous_template_no, body and confirmation. Conflict means re-read, review and confirm again.

## Task audit

- Use list_automations with shop_id_list. All email channels: automation_task_type=3. Exact types: email, tc_email, dm_email, tc_dm_email. execution_mode=1 triggered, 2 ordinary. For archived tasks set is_archived=1. is_copyable is about copy only.
- For processed invitations use successful + partial + failed plans. Do not include abandoned plans. Separate parent and channel statuses. For aggregate sending use email, trigger_email or total_email from query_automation_overview. Use query_email_overview for mailbox statistics.
- For a combination specify kind for each channel. Email creator rows use total and page. Individual records use user_id and has_more, not a creator status filter. task_instance_id is a batch, not a task ID. Status 1 is success on a creator but sending on an individual email. Use status_label and sent_count. History: get_email_detail(thread_id=root_email_id). Do not resend pending, needs_review, timeout or ambiguous outcomes. For DM use creator_unique_id, status, is_reply, is_messaged and send_state.
- For batch invitation changes use explicit tts_target_collaboration_id_list OR target_collaboration_filters. Allow one plan name/ID or product name/ID, plus creator_unique_id, free sample flag (WITHOUT_FREE_SAMPLE for none) and platform start/end time bounds. No exact executable preview. Show the shop, operation and full scope, especially {} = all ongoing plans up to 1000. Require separate scope and mutation confirmation.
- Read-only Spark history: query_campaign_video_authorizations(video_id="...", project_type=2, page=1, page_size=10). Use string video IDs and page sizes 1–100. Report pagination.count and data_list. Only the current brand's affiliate requests are visible. Requires content authorization permission. No application fee for this lookup; do not infer approval from a submission or expose codes in outreach.
- Video authorization: manage_affiliate_content(action=apply_authorization) takes the shop, video_id, tts_product_id, period, amount and message. Show the possible deposit first. Both confirm and confirm_charge must reflect explicit approval. An accepted application is not creator authorization. Do not send an extra DM or infer authorization history.

## Reporting

- query_dashboard_overview: shop_id_list, optional paired time_start/time_end in Unix seconds, exclusive end.
- query_reach_report: one shop_cipher, local start_date_ge and exclusive end_date_lt (up to 180 days). Example: Dec 1-7 means Dec 1 through end_date_lt Dec 8.
- shop, product_overview and content_overview: granularity ALL or 1D. products and skus use page_token. skus needs product_id. product_trend and product_content need product_id; related content is US only. Use channel for source.
- creators, creator_detail and plan_detail use page; use creator_user_id or actual TikTok plan_id. Choose TARGET or OPEN and tab SALES, PAID_ORDERS or COOPERATION. For live performance use content_type=LIVE with content_overview or content_list. video_trend and video_products need video_id. For cursor lists pass next_page_token unchanged.
- export_creators and export_plans return data.csv. Preserve original currency, availability and comparison dates. Do not convert incomplete coverage to zero. For cooperative plan breakdown use query_collaboration_performance with inclusive last day; use returned pagination only. Ordinary shop orders are outside this report tool.
