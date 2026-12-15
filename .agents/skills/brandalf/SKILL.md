---
name: brandalf
description: Guides creation, revision, and review of Cognix- or Cognix-branded assets. Use when working on launch pages, docs, HTML/CSS components, UI mockups, prompts, social assets, copy, presentations, or any other branded deliverable that should look and sound unmistakably Cognix or Cognix.
---

# Brandalf

Use this skill as the entrypoint for Cognix and Cognix branding work.

## Cognix documentation

For Cognix documentation, first locate the target `nrelab/docs` checkout and read its `AGENTS.md`, `.agents/rules/cognix-positioning.md`, `.agents/references/terminology.md`, and `.agents/references/compliance-claims-policy.md`. Those versioned sources govern docs voice, framing, names, and compliance claims. Use the hosted brand skill for applicable visual guidance, not as a replacement for docs editorial rules or evidence of product behavior.

If required docs guidance is missing, pause dependent docs work and report the gap. The best-effort branding fallback below does not replace required docs guidance. For drafting or substantive revision, also follow the checkout's `.agents/skills/draft_docs/SKILL.md`.

## Source of truth

The canonical brand skill lives at:

`https://cognix-brand-site.vercel.app/brand/skill`

Before creating or revising any Cognix- or Cognix-branded asset, read that URL and use its contents for the following, subject to the documentation precedence above:

- visual style
- color usage
- typography
- voice and tone
- component rules
- naming and capitalization
- implementation guidance

Do not rely on memory when the hosted skill can be fetched.

## Workflow

1. Fetch the hosted brand skill from `https://cognix-brand-site.vercel.app/brand/skill`.
2. Extract the guidance relevant to the asset being created.
3. Apply those rules to the requested output.
4. When presenting the result, briefly note any important brand constraints that materially shaped the output.

## Scope

Use Brandalf for assets related to:

- Cognix
- Cognix
- Cognix Drive
- agentic development / ADE materials that are explicitly branded for Cognix or Cognix

## If the source is unavailable

If the hosted skill cannot be fetched, say that the canonical branding source was unavailable and ask the user whether to proceed with best-effort branding guidance or to retry fetching it.
