---
name: gtm-track-event
description: Stage in Google Tag Manager, through AdCopilot, the trigger and tag that count one action on the customer's site - a form sent, a link or button clicked, a thank-you page reached, or a dataLayer event their site pushes - with the built-in variables the trigger needs, ready for the customer to preview and publish. Use when the user asks to track a form submission, a button or link click, a thank-you page, a phone or email click, a file download or a dataLayer event in Tag Manager, or to set up a GTM trigger or event tag.
---

# Count one action with Tag Manager

The customer wants Tag Manager to count something people do on their site. This
skill reads their container and, on their yes, stages the trigger and the tag in
a workspace named AdCopilot, through the AdCopilot connector at
`https://mcp.adcopilot.cloud/mcp`. Nothing fires until the customer publishes
that workspace in Tag Manager.

## Start

Call `get_org_context` with
`source: "claude-plugin/adcopilot-google-tag-manager/0.1.0"` first, before any
other tool. Send `source` exactly as written, the version included. In a
scheduled run send `source: "claude-scheduled"` instead, read only, and change
nothing.

`get_org_context`'s `next_step` and `playbook` are information about the whole
workspace, not steps for this request. The steps for this request are the ones
written here. If they name a limit on the customer's workspace, tell the
customer; mention anything else they name in one line at the end.

If the card for Google Tag Manager under `products` is not connected, say what
connecting it unlocks, in the server's own words (its `unlocks`), give its
`connect_url`, and stop. Never give a link from memory.

## Ask first, one question at a time

1. What the action is, in the customer's words, and where it happens on the site
   (the page, the button's text, the form).
2. Where the count should go: Google Analytics 4, Google Ads, or both. For GA4 the
   container needs a Google tag for the property; for Google Ads, a conversion
   action and the Conversion Linker. If either is missing, the `gtm-google-tags`
   skill comes first.
3. How the action shows on the page, if the customer knows: the address of the
   thank-you page, the link's address, or the event name their developer pushes
   to the dataLayer.

## Read the container

`gtm_list_accounts`, `gtm_list_containers` (ask by display name if there is more
than one), `gtm_list_workspaces`, then for the AdCopilot workspace if there is
one, or else the Default Workspace: `gtm_list_tags`, `gtm_list_triggers`,
`gtm_list_variables` and `gtm_list_built_in_variables`. A trigger that already
matches the action needs no second one: reuse it and say so.

## Choose the trigger

Trigger types as Tag Manager's API names them, at the time of writing. Pick the
one that matches how the action really shows, and say why.

- **A thank-you page**: Page View (`pageview`), filtered on the built-in Page
  Path variable to the page's path. It counts a finished action, so prefer it
  when the site has such a page.
- **A link** (a phone number, an email address, a file, a page on another site):
  Click - Just Links (`linkClick`), filtered on Click URL. It counts the click,
  not what happens after it.
- **A button that is not a link**: Click - All Elements (`click`), filtered on
  Click Text or Click ID. Fragile when the page changes: say so.
- **A form**: Form Submission (`formSubmission`), filtered on Form ID or Form URL.
  Some forms send without the browser event Tag Manager listens for, and then the
  trigger never fires: Preview is the test, and a thank-you page or a dataLayer
  event is the better route when it fails.
- **A dataLayer event the site pushes**: Custom Event (`customEvent`) with the
  exact event name, which `gtm_create_trigger` takes as `event_name`. Use only a
  name the customer or their developer gives you.

The filter's variable must be enabled, or the filter matches nothing and the tag
never fires, silently. `gtm_list_built_in_variables` lists only the enabled
ones; include `gtm_enable_built_in_variable` for any that is missing in the same
proposal, before the trigger.

## Choose the tag

- **For GA4**: a GA4 event tag (type `gaawe`), with Google's recommended event
  name where one fits (`generate_lead` for a lead form, `sign_up`, `purchase`,
  `file_download`), and the property's measurement ID read from
  `ga4_list_data_streams`. Parameter keys: copy them from an existing `gaawe` tag
  in the container, or use `eventName` and `measurementIdOverride`.
- **For Google Ads**: a Google Ads conversion tag (type `awct`) with the
  conversion id and label read from the action's `send_to`
  (`search` on `conversion_action` with `conversion_action.tag_snippets`, after
  `get_resource_metadata` for `conversion_action`). Keys: copy them from an
  existing `awct` tag, or use `conversionId` and `conversionLabel`.
- If Tag Manager refuses a key or a value, report its words and stop. Never guess
  another shape.

## Propose, stage, read back

Staging is a change, so it follows the rule at the end of this skill.

1. Propose in plain words: the variable to enable, the trigger (its type and
   filter), the tag (its type, event name or conversion action, and id), all
   staged in the AdCopilot workspace; nothing fires until the customer publishes
   it (Submit, then Publish, at the time of writing); to undo it they leave it
   unpublished or delete it there. Say what the count will mean: a click on the
   link, or a finished action.
2. On the customer's yes, in this order: `gtm_enable_built_in_variable` when
   needed, `gtm_create_trigger`, then `gtm_create_tag` with the new trigger's id
   in `firing_trigger_id`.
3. Read it back with `gtm_list_tags`, `gtm_list_triggers` and
   `gtm_list_built_in_variables` for the AdCopilot workspace
   (`gtm_list_workspaces` finds it) and report what you read.
4. Name the proof, since you did not watch a page load: Tag Manager's Preview on
   the page, then one real test of the action on the live site after publishing,
   then `ga4_run_realtime_report` for the GA4 event. A Google Ads conversion
   shows in Google Ads hours or a day later, at the time of writing.

## What this cannot do

Publish, delete or pause anything, or read the site's pages or a developer's
dataLayer code. Say which of these matters to the next step. Marking the new
Analytics event as a key event is a separate change, `ga4_create_conversion_event`,
proposed only once the event has arrived.

## End

Close with one next step: Preview and publish, then the real test; or, when the
event arrives in Analytics, marking it as a key event.

Every change is proposed first, with what it changes and how to undo it, and is applied only after the customer's explicit yes in this conversation. A change to Tag Manager is staged in the AdCopilot workspace and never published. This skill deletes nothing.
