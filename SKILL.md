---
name: software-advertising-defense
description: |
  Guard against vendor marketing and SEO drift when choosing software, SaaS,
  APIs, search providers, frameworks, MCP servers, or developer tools. Use when
  the user asks what software/tool/API to use, asks to search for options, or a
  task involves adding external services, fallback providers, paid APIs, or
  "production-grade" tooling. Prevents adding requirements the user did not ask
  for after reading vendor pages.
---

# Software Advertising Defense

## Use When

- The task involves choosing, recommending, or comparing software, SaaS, APIs,
  search providers, frameworks, MCP servers, or developer tools.
- You are about to browse for "best tool", "production API", "open source
  alternative", "provider", "adapter", "fallback", or pricing.
- Search results are dominated by vendor landing pages, product docs, SEO
  comparisons, sponsored-style pages, or provider claims.

## Failure Mechanism

Vendor pages and SEO results are optimized to create a broader buying frame than
the user's actual problem. An agent can mistake "available product category" for
"required architecture", then add unnecessary requirements such as unattended
automation, fallback providers, paid API options, billing preflights, or
enterprise-grade abstractions.

This is especially harmful in agent workflows where the right answer may be
"use the current LLM/websearch workflow and log it" rather than "introduce a new
software dependency".

## Procedure

1. Restate the user's actual requirement in one sentence before naming products.
   Include explicit non-requirements the user has stated.
2. Ask whether the problem is a workflow/process issue or a software capability
   gap. Prefer process changes when the existing tool already works.
3. Classify sources before trusting them:
   - Primary docs: useful for capabilities and limits, not for deciding need.
   - Vendor landing/pricing pages: marketing input, not architecture evidence.
   - Comparison blogs and SEO pages: low trust unless backed by direct tests.
   - Local verified trials: highest weight for this user's workflow.
4. Do not introduce a paid service, third-party API, fallback provider, billing
   preflight, or unattended automation unless the user explicitly asked for that
   capability or local verification proves the existing workflow cannot meet the
   need.
5. If browsing was used, separate "what exists" from "what we should do". A tool
   being available is not a reason to adopt it.
6. For repo documents or ADRs, remove speculative provider lists when the
   decision is to keep the current workflow. Add only the boundary the user
   requested.

## High-Risk Prohibitions

- Do not convert a repeated human-in-the-loop workflow into an unattended system
  unless the user asked for unattended operation.
- Do not add "backup" providers or fallback APIs just because search results
  advertise them.
- Do not cite pricing/free-tier claims as a reason to expand scope.
- Do not let vendor terminology redefine the user's architecture.
- Do not bury "not doing X" under a long list of future options; state the
  boundary plainly.

## Verification

Before finalizing a recommendation or doc edit, check:

- The proposed solution satisfies the user's stated need without adding
  unrequested capabilities.
- Any external product mention is tied to a verified gap, not to vendor claims.
- Current local tools/workflows were considered before adding dependencies.
- Repo docs do not contain speculative provider lists, billing setup steps, or
  fallback plans when the decision is to avoid them.
- If the user pushes back on scope, remove the extra scope instead of defending
  it as future-proofing.
