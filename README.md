# GoFaceless Agent Plugin

Make short videos from a conversation: put yourself into a video template from
one photo, create a faceless explainer or ad, refine a scene, and find your videos.

This package contains four skills and one remote Streamable HTTP MCP connection.
It includes Claude and Codex manifests as well as the open Agent Plugins 1.0
format for other compatible clients.

## What the plugin does

- Creates template videos from photos and new videos from an idea or script.
- Reads server-authored credit quotes before generation.
- Submits only the exact action and state version the user authorizes.
- Monitors durable operations without holding a host conversation open.
- Retrieves previews and native editor links.
- Sends scoped revisions while preserving accepted parts of a video.

After you approve the credit quote, a video session proceeds autonomously within
that budget. Where the connected workflow supports controlled review, you can
ask for approval checkpoints along the way. Connecting your account alone
never approves a generation.

The plugin does not implement video generation itself. GoFaceless remains
authoritative for account access, organization isolation, typed video plans,
billing, credit ceilings, provider routing, rendering, quality evaluation,
retries, export, and delivery.

## Install

### Claude Code

```bash
claude plugin marketplace add goagentic/gofaceless-agent-plugin
claude plugin install gofaceless@gofaceless
```

Start Claude Code, run `/mcp`, select `plugin:gofaceless:gofaceless`, and sign
in to GoFaceless in the browser. The plugin adds four skills
(`gofaceless:template-video`, `gofaceless:video-session`,
`gofaceless:video-library`, and the shared `gofaceless:gofaceless`). Try:

> Put me in the Hotel Lobby template with ~/Downloads/me.jpg. Show me the
> price first.

### Codex

```bash
codex plugin marketplace add goagentic/gofaceless-agent-plugin
codex plugin add gofaceless@gofaceless
```

Codex asks you to sign in to GoFaceless when the plugin is installed. If it
does not, run `codex mcp login gofaceless`.

### Claude directory and other hosts

The commands above install directly from this public repository; they do not
require a directory listing. Claude web users can add the remote MCP endpoint
as a custom connector. Neither installation route establishes an Anthropic
directory listing.

As checked on November 19, 2026, Anthropic's [Software Directory Policy, section 4](https://support.claude.com/en/articles/13145358-anthropic-software-directory-policy)
excludes AI video and audio generation software without express written permission.
This includes plugins. No written GoFaceless exception is recorded here; verify
the current policy and any exception before seeking directory review.

When prompted, connect your GoFaceless account through OAuth. Never paste an
API key or access token into an agent conversation. The bundle's MCP connection is:

```text
https://mcp.gofaceless.ai/mcp
```

The consent page selects create and edit access by default, so templates and
previews work right away; credits are spent only at a price the user
approves. Review-only and delivery access are separate GoFaceless grants.
Hosts skip the consent page when an approved app reconnects, so access is
changed in GoFaceless Settings → Connectors, where it applies to the agent's
next request.

## Local files and the optional CLI

The MCP tools handle normal work. In a terminal-capable host, the photo skill
can run `curl` to upload only the photo you selected to a short-lived HTTPS
upload URL returned by GoFaceless. For session reference files, the optional
GoFaceless CLI runs locally and sends the selected file to GoFaceless. It is
not installed or executed by a plugin hook or on plugin installation.

Install this pinned CLI version from npm if you need it (Node.js 20 or newer):

```bash
npm install --global @gofaceless/cli@0.1.10
gofaceless auth login
```

The CLI uses browser OAuth and keeps its credential in the local credential
store. The plugin does not ask for credentials from your environment. A host
without local file access can use an HTTPS reference, a photo already in your
GoFaceless account, or the GoFaceless website's upload flow.

## Example

> Make a 30-second portrait video about three ways a bakery can reduce food
> waste. Show me the credit quote first.

GoFaceless returns the quote before generation. After you approve it, the agent
starts one durable session with that credit limit and monitors the same session.
It asks again if a requested change needs additional credits.

## Privacy and data handling

The plugin sends GoFaceless the brief, references, selected files, video and
scene identifiers, and instructions needed for the action you request. Its
skills do not ask for unrelated local files or conversation history. Tool results
can return account and credit details, progress, previews, and video or share
links to your connected host.

A share link makes that video viewable by anyone with the link. Create one
only when you ask to share the video.

GoFaceless handles these requests through its hosted MCP service, API, and
storage. Photos can be uploaded to server-issued HTTPS storage URLs; the CLI
also uses the GoFaceless API. GoFaceless uses the image, video, voice, and model
providers listed in its [Privacy Policy](https://gofaceless.ai/privacy) to make
and check the result. No provider keys are bundled in this repository.

Account data is retained while the account is active. Uploaded photos,
previews, and generated videos remain until you delete them or the account.
Intermediate render files are deleted after one year unless your organization
sets another retention period. Limited legal, billing, fraud-prevention, and
safety-report records can remain as described in the policy. Your uploads and
generated videos are not used to train AI models. Claude and other hosts handle
their own copies under their own policies.

Change or revoke access in GoFaceless Settings → Connectors. Disconnecting
stops future access; it does not delete existing videos or the host's copies.
See the [data deletion instructions](https://gofaceless.ai/data-deletion) or
contact privacy@goagentic.com to request deletion. GoFaceless is not directed
to children under 13; users aged 13–17 need a parent or guardian's permission.

## Package structure

```text
plugin.json                         Agent Plugins 1.0 manifest
mcp.json                            Portable remote MCP configuration
icon.png                            Approved 512 by 512 marketplace icon
assets/icon.png                     Codex marketplace copy of the same icon
skills/gofaceless/SKILL.md          Shared agent workflow and safety contract
skills/template-video/SKILL.md      Template video from a photo, price first
skills/video-session/SKILL.md       Chat video sessions: price, start once, poll
skills/video-library/SKILL.md       Library, status, share links, account
.claude-plugin/plugin.json          Claude Code manifest
.claude-plugin/marketplace.json     Claude Code marketplace (this repository)
.codex-plugin/plugin.json           Codex manifest
.agents/plugins/marketplace.json    Codex marketplace (this repository)
.mcp.json                           Claude Code and Codex MCP configuration
```

See `grok-bot/README.md` for the marketplace handoff and
`grok-bot/test-cases.json` for the fixed acceptance tasks.

The release archive is built from an explicit public-file allowlist with
`python3 scripts/build_gofaceless_agent_plugin_release.py` in the private source
repository. The build rejects unreviewed files and produces a deterministic
archive for marketplace review.

## Support and security

- Support email: support@goagentic.com
- Support page: https://gofaceless.ai/support
- Privacy: https://gofaceless.ai/privacy
- Terms: https://gofaceless.ai/terms
- Security reports: see [SECURITY.md](SECURITY.md)

This Agent Plugin package is available under the MIT License. That license
applies only to the files distributed in this plugin package. It does not apply
to the private GoFaceless application, backend, session agent, prompts, billing,
provider routing, rendering, quality, infrastructure, or other service code.
