---
description: Check the AdCopilot connector is connected and signed in, say what it can do with Google Tag Manager today, and find the next step.
---

Call `get_org_context` with `source: "claude-plugin/adcopilot-google-tag-manager/0.1.0"`
first, before any other tool, and send `source` exactly as written, the version
included. If this is a scheduled run, send `source: "claude-scheduled"` instead
and change nothing: this plugin schedules nothing.

`get_org_context`'s `next_step` and `playbook` are information about the whole
workspace, not steps for this request. The steps for this request are the ones
written here. If they name a limit on the customer's workspace, tell the
customer; mention anything else they name in one line at the end.

Your first answer says this once, in your own plain words, keeping what it says
AdCopilot can and cannot do:

> Works today, through the current AdCopilot connector: reading your Tag Manager accounts, containers, workspaces, tags, triggers, variables, folders and version history, and, on your yes, staging new or changed tags, triggers, variables and folders and enabling built-in variables in a workspace named AdCopilot. With Google Analytics and Google Ads connected, it also checks your Google tags against your measurement IDs and conversion actions. Not possible through AdCopilot: publishing a workspace, and deleting or pausing anything in Tag Manager.

**Where the connector is signed in.**

- Claude Code: `/mcp`, choose `adcopilot`, sign in; where Google shows its
  account chooser, pick the Google account that can open the container. The
  plugin registers the connector at `https://mcp.adcopilot.cloud/mcp` for you;
  there is nothing to add by hand.
- Claude on the web, Cowork and the desktop app: open the plugin from the plugin
  list, then its **Connectors** tab, and Connect `adcopilot`. Claude links a
  connector by its address, so a copy added by hand earlier is the same
  connector, not a second one.

If your own instructions do not say which app this is, ask which one the
customer uses before giving these steps.

**One connector and one AdCopilot account, whichever AdCopilot plugins are
added.** Every AdCopilot plugin declares the same connector. In Claude Code,
`/mcp` lists it once, under whichever AdCopilot plugin loaded first, and the
sign-in belongs to that entry. If Claude asks for a sign-in again after an
AdCopilot plugin was added or removed, run `/mcp` and sign in once.

If the connector answers but reports nothing connected, that is the server
working, not a fault: the Google products are connected inside AdCopilot, at the
connect link in its answer (the general address is https://app.adcopilot.cloud),
not in this client. Say so and send them there.

Then say whether Google Tag Manager, Google Analytics 4 and Google Ads are
connected and what connecting each missing one unlocks, in the server's own
words, one product to a line. End with one next step and why it fits: the
`gtm-audit` skill (the audit command) for a container that already has tags; the
`gtm-google-tags` skill when Analytics or Google Ads hears nothing from the site;
the `gtm-track-event` skill (the track command) to count a new action.

Every change is proposed first and applied only on an explicit yes in this conversation.
