# AdCopilot for Google Tag Manager

Google Tag Manager, GTM audits, tags, triggers and variables from your AI client. AdCopilot reads your Tag Manager containers to find tags that never fire, paused or duplicate tags, old Universal Analytics tags and unpublished drafts, checks that the Google tag, GA4 event tags, Google Ads conversion tags and the Conversion Linker match your Analytics and Google Ads accounts, and stages new tags and triggers for an action you want to count. AdCopilot proposes each change first; for a hard stop, set AdCopilot's write tools to Needs approval in Claude. A Tag Manager change is staged in a workspace named AdCopilot, publishing stays your click, and nothing in Tag Manager is ever deleted.

What it does today, through the AdCopilot connector:

- **Audits a container.** Tags with no firing trigger, paused tags, triggers whose filter reads a variable that is off, duplicate Google tags, old Universal Analytics tags, Custom HTML tags and the scripts they load, consent settings, triggers and variables nothing uses, unpublished workspaces and the latest version's date (`gtm_list_accounts`, `gtm_list_containers`, `gtm_list_workspaces`, `gtm_list_tags`, `gtm_list_triggers`, `gtm_list_variables`, `gtm_list_built_in_variables`, `gtm_list_folders`, `gtm_list_version_headers`). Each finding comes with its evidence and its fix.
- **Checks the Google tags against your accounts.** The Google tag against your GA4 measurement ID (`ga4_list_account_summaries`, `ga4_list_data_streams`), Google Ads conversion tags against your enabled conversion actions (`get_resource_metadata`, `search`), the Conversion Linker and remarketing.
- **Counts a new action.** A form sent, a link or button clicked, a thank-you page reached or a dataLayer event: it picks the trigger, enables the built-in variable the filter reads, and stages the trigger and a GA4 event or Google Ads conversion tag (`gtm_enable_built_in_variable`, `gtm_create_trigger`, `gtm_create_tag`), then names the proof: Preview, a real test, and `ga4_run_realtime_report`.
- **Stages fixes.** A tag's missing trigger, a filter, a variable or a folder name (`gtm_update_tag`, `gtm_update_trigger`, `gtm_update_variable`, `gtm_create_folder`, `gtm_update_folder`), in the AdCopilot workspace only.

In short: Works today, through the current AdCopilot connector: reading every part of a container and staging tags, triggers, variables and folders and enabling built-in variables in a workspace named AdCopilot, each change proposed first; checking your Google tags against Analytics and Google Ads when those are connected. Not possible through AdCopilot: publishing a workspace, and deleting or pausing anything in Tag Manager. Nothing here waits for a later connector.

Made by Atromx Intelligence (https://adcopilot.cloud). Not affiliated with or endorsed by Google. Google, Google Tag Manager, Google Analytics and Google Ads are trademarks of Google LLC. AdCopilot is not related to other products named AdCopilot.

The plugin is MIT licensed. The AdCopilot connector it brings is a hosted service, so you need an AdCopilot account to use it.

## Install

Two steps on every surface: add the plugin, then sign in to the connector it brings with it. The second step is the one people miss, and nothing works until it is done. This plugin is written for Claude.

### claude.ai, Cowork and the desktop app

1. Go to **Customize**, then **Plugins**, search for AdCopilot for Google Tag Manager, and click **Add**.
2. Open the plugin's **Connectors** tab, click **Connect** beside `adcopilot`, and sign in.

The plugin registers the connector for you, so there is no need for "Add custom connector" or the connector address. Claude links a connector by its address, so if you added AdCopilot by hand earlier, it is the same connector.

### Claude Code

```
/plugin marketplace add AtromxIntelligence/adcopilot-google-tag-manager-plugin
/plugin install adcopilot-google-tag-manager@adcopilot-google-tag-manager-plugin
/mcp
```

The last step opens the connector list. Choose `adcopilot` and sign in. There is nothing to add by hand: the plugin registers the connector at `https://mcp.adcopilot.cloud/mcp`.

### Then, once

Connect your Google products in AdCopilot at https://app.adcopilot.cloud, not in your AI client. For this plugin that is Google Tag Manager, and Google Analytics and Google Ads for the checks against them. When Google asks which account to use, pick the one that can open your Tag Manager container. The `setup` command tells you which products are missing and what each would unlock.

### Already use another AdCopilot plugin?

There is one `adcopilot` connector and one AdCopilot account, whichever AdCopilot plugins you add. Every AdCopilot plugin points at the same address for `adcopilot`, so your AI client treats them as one connector. In Claude Code, `/mcp` shows the connector once, under whichever AdCopilot plugin loaded first, and the sign-in belongs to that entry. Every skill here names tools by their plain names, so it works whichever plugin hosts the connection. If Claude asks you to sign in again after you add or remove an AdCopilot plugin, run `/mcp` and sign in once.

## What you get

Three commands (in Claude Code they read `/adcopilot-google-tag-manager:setup`, `:audit` and `:track`):

- `setup` checks the connector is connected and signed in and says what is connected.
- `audit` audits a container.
- `track` stages the trigger and tag for one action.

Three skills, which Claude also picks up from what you ask:

- `gtm-audit` is the container audit and the fixes it can stage.
- `gtm-google-tags` checks the Google tag, GA4 event tags, Google Ads conversion tags, the Conversion Linker and remarketing against your accounts.
- `gtm-track-event` counts one new action.

Every skill starts with `get_org_context`.

## What it will not do

- Publish Tag Manager. Every Tag Manager change is staged in a workspace called AdCopilot, and publishing is your click in Tag Manager.
- Delete or pause anything in Tag Manager. The connector has no tool that does either, and the skills never ask for one.
- Type an id from memory. Measurement IDs, conversion ids and labels come from your own accounts, as the connector reads them, or from what you paste.
- Read your site's pages, a tag written into them outside Tag Manager, or a visitor's consent choice.

AdCopilot proposes each change first, with what it changes and how to undo it. For a hard stop, set your AI client to ask before AdCopilot's write tools: Needs approval in Claude; in Cursor, set the run mode to Allowlist and keep them off the allowlist (Cursor's cloud agents never ask).

## Data

The plugin is instructions only: it runs no code, has no hooks, agents or scripts, installs nothing and sends nothing anywhere itself. It brings one connector, `adcopilot`, which you sign in to with your AdCopilot account. The AdCopilot connector at mcp.adcopilot.cloud reads your Google products and makes changes there, each proposed first, through Google's APIs with your Google sign-in. It is the only destination: https://mcp.adcopilot.cloud/mcp.

What the skills send it: each skill's first call names this plugin and its version, or, in a scheduled run, says so instead, and then nothing is changed. After that, each call carries only what your request needs: which Tag Manager account, container and workspace, which Analytics property and realtime figures, and which Google Ads account and conversion fields to read, and, for a change, the tag, trigger, variable or folder to stage, the built-in variable to enable, or the new Analytics event to mark as a key event. The connector's first answer describes your workspace: which Google products are connected, what each one unlocks, and a connect link for any that is not. The skills report that answer as information and take their steps only from their own text.

A tag AdCopilot stages sits in your own Tag Manager. Once you publish it, your site sends the visits and actions it counts to the Google Analytics or Google Ads account whose id it carries. Those ids come only from your own accounts, as the connector reads them, or from what you paste.

Read the privacy policy at https://adcopilot.cloud/privacy and the terms at https://adcopilot.cloud/terms. Documentation is at https://adcopilot.cloud/docs/.

## Example prompts

After you sign in, ask in your own words. For example:

- "Audit my Google Tag Manager container and tell me what is broken."
- "Is my Google tag pointing at the right GA4 property, and do my Google Ads conversion tags match my conversion actions?"
- "Track submissions of the contact form on my site as a GA4 lead event."
- "Which tags in my container never fire, and why?"

## Support

Open an issue at https://github.com/AtromxIntelligence/adcopilot-google-tag-manager-plugin/issues, or write to support@adcopilot.cloud. Help and contact details are at https://adcopilot.cloud/contact.

To report a security problem, write to support@adcopilot.cloud.

## Version

**0.1.2 (2026-12-18)** changes nothing you use. The listing, this README, the `setup` command and the skills say that AdCopilot proposes each change first and then stages it, in place of the older approval wording, and how to set your AI client to ask before AdCopilot's write tools. They name the connector `adcopilot`, and the note on other AdCopilot plugins speaks only of that connector.

**0.1.1 (2026-12-11)** changes nothing you use. The setup command and the skills name the connector instead of giving its address, describe the sign-in steps, the Google Ads fields they read and a Tag Manager variable reference in words, and treat the connector's first answer as information only. The audit reads a Custom HTML tag's code as data only. The README says what the skills send the connector, and that the AdCopilot workspace holds Tag Manager changes.

**0.1.0 (2026-11-15, written against AdCopilot v2.46.30)**

First release. Container audits, Google tag checks and new tags and triggers for Google Tag Manager through the current AdCopilot connector, with every change proposed first and staged in the AdCopilot workspace.

## Licence

MIT. Copyright (c) 2026 Atromx Intelligence Private Limited. See LICENSE.
