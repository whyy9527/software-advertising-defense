# Software Advertising Defense

A Codex skill for keeping AI agents from turning vendor marketing pages into
unrequested architecture.

When an agent searches for software, APIs, SaaS products, MCP servers, or
developer tools, search results often push a buying frame: paid providers,
fallback APIs, billing checks, unattended automation, and "production-grade"
platform choices. This skill forces the agent to separate the user's real need
from what vendors are advertising.

## What It Does

- Restates the user's actual requirement before recommending tools.
- Treats vendor pages and SEO comparisons as capability claims, not adoption
  evidence.
- Gives local verified workflows more weight than marketing copy.
- Blocks scope drift into paid APIs, fallback providers, billing preflights, or
  unattended automation unless the user explicitly asked for them.
- Requires clean removal of extra scope when the user points out drift.

## Install

Clone the repository into your Codex skills directory:

```bash
mkdir -p ~/.codex/skills
git clone https://github.com/whyy9527/software-advertising-defense.git \
  ~/.codex/skills/software-advertising-defense
```

Restart Codex, then use it when a task involves software selection, API choice,
tool comparisons, or provider research.

## Use Cases

- Choosing between search APIs, MCP servers, hosted SaaS tools, or local scripts.
- Reviewing an ADR that grew provider lists after web research.
- Auditing a proposed "production-grade" integration that the user did not ask
  for.
- Keeping agent workflows human-in-the-loop when that is the real requirement.

## Example Trigger

Use this skill before answering prompts like:

```text
Find the best API/tool/provider for this workflow.
```

The agent should first say what the user actually needs and what they did not
ask for, then evaluate whether the current workflow already solves the problem.

## License

MIT
