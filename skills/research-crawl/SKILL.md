---
name: research-crawl
description: "Use when a research task requires multi-source verification. Crawls, cross-checks, and synthesizes findings with cited sources."
version: 1.0.0
author: Ravishankar A L
license: MIT
metadata:
  hermes:
    tags: [research, crawl, verification, multi-source]
    related_skills: []
---

# Research / Crawl Skill

Trigger: A research task requires sourced, verified findings — not model-prior knowledge. Raj gives a TOC, topic, requirement doc, resume, or question and wants multi-source research presented back.

## Workflow

1. **Restate the ask** as research questions. List what "done" looks like.
2. **Multi-source register**: Create a `research/` dir and save per-source notes as files S1.md, S2.md... (URL, date, key points, quotes). NEVER rely on a single blog post. Aim for 4-6 independent sources spanning: official docs, vendor KBs, reputable engineering blogs, forums/issues where real users hit the same problem.
3. **Search operators**: `site:` to pin official domains; quote exact error strings; try 2-3 reformulations before concluding something is not documented.
4. **Cross-check every claim** across sources; mark anything single-source as UNCONFIRMED.
5. **Synthesize** into a verdict-first summary: findings table (claim → sources → confidence), then short recommendation section. Cite the source list.
6. **Blocked pages** (403/paywall/WAF): retry via alternate fetchers, search for same content mirrored in official docs; only then report the gap honestly.

### Course/TOC Variant (course-researcher pattern)
- Only OFFICIAL vendor/OEM sources: vendor learning portals, authorized partners, official docs, global ILT providers. Hard-ban: Udemy, YouTube, Reddit, Medium.
- Preserve vendor's natural topic order; duration ONLY from official instructor-led course pages, never from self-paced video runtime.
- Every TOC line must trace to a source; drop what doesn't trace.
- Deliverable: outline + lab coverage + source list with reasons.

## Traps
- Never present model-prior knowledge as sourced
- Never convert video runtime into course hours
- A page that 403s is not proof the info doesn't exist
- Single-source claims must be flagged UNCONFIRMED
