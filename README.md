# TikTok Shop AI Creative Workflow

I'm Bruce Yao. I run a TikTok Shop US store and lead a 3-person content team.
This repo documents the AI creative workflow I'm building for our store —
real production use, not a demo.

## What I'm building

Selling on TikTok Shop US means producing a constant stream of product
creatives and testing them fast. Shooting everything by hand doesn't scale
for a 3-person team, so I'm wiring coding agents into our creative pipeline:

- **Agent-driven creative generation** — using coding agents (currently
  Codex) connected to creative APIs to generate, review, and iterate
  product ad creatives in batches instead of one at a time.
- **Graphic-selling content automation** — templates and scripts for
  image-and-text selling posts (before/after proof shots, product-card
  posts), with a daily research loop that collects high-performing
  reference posts and breaks down their structure.
- **Human-in-the-loop review** — agents generate and download drafts;
  nothing auto-publishes. Every asset passes a manual compliance and
  quality check (claims wording, product appearance, AI-content labeling)
  before it goes live.

## What I'm evaluating next

- **Grok Build + Grok API** as the agent/model layer for this workflow —
  especially multimodal generation quality for product creatives and
  tool-use reliability in long, multi-step agent runs.
- Creative APIs (e.g. TikTok Symphony API) as generation backends the
  agent can call, with budget caps and retry limits so automation can't
  burn credits unattended.

## Feedback I can share

Structured, from a real seller workflow: agent tool-use failures,
multimodal generation quality on real product photos, API latency and
reliability under batch workloads, and what breaks when a non-engineering
team operates these tools daily.

## Status

Active development. Workflow notes, templates, and evaluation results
will be added here as the pipeline matures.
