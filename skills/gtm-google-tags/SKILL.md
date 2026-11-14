---
name: gtm-google-tags
description: Check through AdCopilot that the Google tags in a Google Tag Manager container match the customer's own accounts - the Google tag against their GA4 measurement ID, GA4 event tags, Google Ads conversion tags against their conversion actions, the Conversion Linker and Google Ads remarketing - and stage a missing or wrong one on the customer's yes. Use when the user asks whether their Google tag, gtag, GA4 tag, Google Ads conversion tag, conversion ID or label, or Conversion Linker is set up right in Tag Manager, or why Google Ads or Analytics receives nothing from their site.
---

# The Google tags in Tag Manager

The customer wants to know whether the tags that send their site's visits and
actions to Google Analytics 4 and Google Ads are in place and point at the right
accounts. This skill reads their Tag Manager container, and the ids on the
Analytics and Google Ads side, through the AdCopilot connector at
`https://mcp.adcopilot.cloud/mcp`, and on their yes stages tags in a workspace
named AdCopilot. It never publishes.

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

Tag Manager must be connected for this skill. Google Analytics 4 and Google Ads
are needed only for the check against each: for a product the server reports as
not connected, say what connecting it unlocks in the server's own words (its
`unlocks`), give its `connect_url`, and check the rest. Never give a link from
memory.

## Read both sides

1. The container: `gtm_list_accounts`, `gtm_list_containers` (ask by display
   name if there is more than one), `gtm_list_workspaces`, then `gtm_list_tags`
   and `gtm_list_triggers` for the Default Workspace, any workspace the customer
   names, and the AdCopilot workspace if there is one.
2. Analytics, when connected: `ga4_list_account_summaries`, then
   `ga4_list_data_streams` for the property on the customer's site. A web data
   stream's measurement ID starts with `G-`. Ask by display name if there is more
   than one property.
3. Google Ads, when connected: the account the customer names, or the only one
   `get_org_context` reports that is not a manager account (ask by name if there
   are several). `get_resource_metadata` for `conversion_action`, then `search`
   on `conversion_action` with `conversion_action.name`,
   `conversion_action.status`, `conversion_action.type`,
   `conversion_action.primary_for_goal` and `conversion_action.tag_snippets`, with
   the condition `conversion_action.status = 'ENABLED'`. A website action's tag
   snippet holds a `send_to` value of the form `AW-<conversion id>/<label>`.

## What to check

Tag types as Tag Manager's API names them, at the time of writing. Report each
finding with its evidence, as the server returned it, and never an id you did not
read.

- **The Google tag** (type `googtag`, its id in the parameter `tagId`). There
  should be one for the property's measurement ID, firing on every page: the
  built-in Initialization - All Pages trigger (id 2147479573) or All Pages (id
  2147479553). A Google tag for an id that is not one of the property's streams
  sends to somewhere else: say which id and ask whose it is. None at all means
  Analytics hears nothing from this container.
- **GA4 event tags** (type `gaawe`, the event in `eventName` and the id in
  `measurementIdOverride`, at the time of writing). Each should send to the same
  measurement ID, with Google's recommended event name where one fits
  (`generate_lead`, `sign_up`, `purchase`). An event tag whose trigger is All
  Pages counts every page view as that event: say so.
- **Google Ads conversion tags** (type `awct`). Compare each tag's conversion id
  and label with the `send_to` of the enabled website conversion actions. A tag
  whose id and label match no enabled action counts nothing in Google Ads. A
  Primary website action with no tag in the container, and no other source the
  customer names, counts nothing either. Say which is which, by the action's
  name.
- **The Conversion Linker** (type `gclidw`). Google's Tag Manager help asks for
  it on every page wherever Google Ads conversion tags run in Tag Manager, so
  that they can read the ad click. Missing, it is the first fix.
- **Google Ads remarketing** (type `sp`). Report it if present, with its id. It
  is optional.
- **Old Universal Analytics tags** (type `ua`): standard Universal Analytics
  stopped processing data on 1 July 2023, so they count nothing.

## Stage what is missing

Each is a change, so it follows the rule at the end of this skill. Propose in
plain words first: the tag, its type, the id it carries, its trigger, that it is
staged in the AdCopilot workspace, that nothing fires until the customer
publishes it (Submit, then Publish, at the time of writing), and that to undo it
they leave it unpublished or delete it there.

- **Ids come only from what you read**: the measurement ID from
  `ga4_list_data_streams`, the conversion id and label from the action's
  `send_to`, or what the customer pastes from their own account. Never type one
  from memory.
- **Parameter keys**: if the container already has a tag of the same type,
  `gtm_list_tags` shows the keys it uses; copy them. Otherwise use the keys named
  above (`tagId`; `eventName` and `measurementIdOverride`; for `awct`,
  `conversionId` and `conversionLabel`), and if Tag Manager refuses one, report
  its words and stop.
- **One at a time, in order**: the Conversion Linker on All Pages first when
  Google Ads tags exist, then the Google tag, then event and conversion tags on
  the trigger for the action. For a new action's trigger, use the
  `gtm-track-event` skill.
- On the customer's yes, `gtm_create_tag` with the type, the parameters and the
  firing trigger's id. A fix to an existing tag (a wrong id, a missing trigger) is
  `gtm_update_tag` on that tag, which overwrites its settings in the AdCopilot
  workspace.
- Read every change back with `gtm_list_tags` for the AdCopilot workspace
  (`gtm_list_workspaces` finds it) and report what you read. Do not say it
  works: the proof is Tag Manager's Preview, then a test of the action on the
  live site and `ga4_run_realtime_report` for an Analytics event. Google Ads'
  own conversion counts fill later, hours or a day at the time of writing.

## What this cannot do

Publish, delete or pause a tag; see the site's own pages or a tag written into
them outside Tag Manager; see the site's cookie banner or a visitor's consent
choice; or change a conversion action in Google Ads. Say which of these mattered.

## End

Close with one next step: `gtm-track-event` when the action the customer wants to
count has no trigger yet, or Preview and publish when everything is staged.

Every change is proposed first, with what it changes and how to undo it, and is applied only after the customer's explicit yes in this conversation. A change to Tag Manager is staged in the AdCopilot workspace and never published. This skill deletes nothing.
