# Automate Google Ads with AI

A five-layer Google Ads decision workspace for Claude Code and Codex.

[Open the public guide](https://vibha-ramprakash.github.io/automate-google-ads/) · [Open the Command Center](https://vibha-ramprakash.github.io/automate-google-ads/app/command-center.html)

**Commented BUDGET?** Start with the five-minute prompt at the top of the [guide](https://vibha-ramprakash.github.io/automate-google-ads/). The [Meridian setup](https://vibha-ramprakash.github.io/automate-google-ads/meridian/) is there too.

## What is included

- A complete five-layer architecture
- The working Google Ads AI Command Center
- Nine copy-paste setup and operating prompts
- One umbrella skill and 12 complete PPC skill folders
- Ready-to-use skill locations for Codex and Claude Code
- Google Ads MCP configuration examples for both clients
- Business-context and decision-log templates
- Mutation Safety rules for any proposed account change

## Start here

1. Clone this repository.
2. Open the folder in Claude Code or Codex.
3. Copy `workspace/business-context.md` into your private working file and complete it.
4. Follow the MCP setup on the [public guide](https://vibha-ramprakash.github.io/automate-google-ads/#setup).
5. Start with Prompt 1 in [PROMPTS.md](PROMPTS.md).

Codex discovers the bundled skills in `.agents/skills`. Claude Code uses the matching folders in `.claude/skills`.

## Architecture

| Layer | Inputs | Skills | Output |
| --- | --- | --- | --- |
| Context and Memory | Goals, economics, rules, website, CRM stages, decisions | Investigation Methodology | Saved business context |
| Account Review | Google Ads MCP, GAQL, change history | Account Diagnostic, GAQL Query Patterns, Change History Checker | Evidence-backed account findings |
| Search Terms and Ads | Search terms and landing pages | SQR Pipeline, Ad Copy Verification Standard | Reviewed negative and copy drafts |
| Tracking and Profit | Ads, GA4, forms, CRM, offline outcomes | Conversion Tracking Health, GA4 Cross Analysis, GA4 Lead Quality Investigation | Qualified-lead and profit diagnosis |
| Current State | All confirmed findings | Portfolio Health Prioritization, Client Communication Standards | Weekly brief and decision log |

Mutation Safety wraps every layer. The default mode is read-only.

## Accuracy and safety

Google's official Google Ads MCP currently exposes read/search tools. It does not expose a general campaign mutation tool. This package uses it for retrieval and stages recommendations separately. Read [SAFETY.md](SAFETY.md) before configuring any write-capable script.

The browser Command Center uses illustrative data and does not contact a real account.

## Files

- [PROMPTS.md](PROMPTS.md): all setup and operating prompts
- [SKILL-MAP.md](SKILL-MAP.md): umbrella and sub-skill map
- [SAFETY.md](SAFETY.md): approval and credential rules
- [SOURCES.md](SOURCES.md): repository snapshots and official references
- [social/ads-caption-and-replies.md](social/ads-caption-and-replies.md): reel caption, replies, and DM sequence
- `mcp/`: client configuration examples
- `workspace/`: business-context and decision-log templates

## Third-party credit

The 12 PPC skill folders are from [fourteenwm/ppc-ai-skills](https://github.com/fourteenwm/ppc-ai-skills), created by Kurt Henninger and distributed under the MIT License. The source and license are preserved in this repository.
