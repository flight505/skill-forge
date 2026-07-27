---
name: xquik-apify-x-research
description: |
  Collect bounded public X content and audience data with Xquik Apify Actors.
  Use when researching public posts, profiles, lists, threads, replies, quotes,
  followers, following, list members, community members, or audience overlap.
  Trigger with "research X with Xquik", "scrape public X posts",
  "collect X followers", or "compare public X audiences".
allowed-tools: Read, Write, Grep, Bash(apify:*), Bash(curl:*), AskUserQuestion
version: 1.0.0
author: Xquik
license: MIT
compatibility: Designed for Claude Code with Apify CLI or REST API access
tags: [apify, x, research, scraping, audience-analysis]
argument-hint: "[public X research request]"
---

# Xquik Apify X Research

## Overview

Use 2 purpose-built Actors for bounded research on public X data:

- [Xquik X Tweet Scraper](https://apify.com/xquik/x-tweet-scraper)
- [Xquik X Follower Scraper](https://apify.com/xquik/x-follower-scraper)

Read [Actor Contracts](references/actor-contracts.md) before drafting input.
Read [Run Safety](references/run-safety.md) before any billable execution.

Never bypass private profiles or access controls.
Never infer sensitive traits from public content or relation data.

## Prerequisites

- Apify CLI for read-only schema inspection
- `curl` and `APIFY_TOKEN` only when an approved run is ready
- A specific public research target and result limit

Do not place the token in a URL, input file, or saved artifact.

## Instructions

### 1. Select One Actor

Use Tweet Scraper for:

- Public post search
- Profiles and profile timelines
- Lists and list timelines
- Threads, replies, and quotes
- Retweeters and favoriters

Use Follower Scraper for:

- Followers and following
- Verified followers
- List members and list followers
- Community members
- Audience overlap

Do not substitute one Actor for the other.

### 2. Inspect the Live Input Schema

Run read-only inspection:

```bash
apify actors info "xquik/x-tweet-scraper" --input --json
apify actors info "xquik/x-follower-scraper" --input --json
```

Stop if the schema cannot be loaded.
Treat the live listing and schema as authoritative.

### 3. Draft a Bounded Input

Start from one matching example:

- [Tweet Search Input](references/tweet-search-input.json)
- [Audience Overlap Input](references/audience-overlap-input.json)

Replace each example value.
Remove fields that the task does not need.
Validate every field against the live schema.

For Tweet Scraper, `maxItems` caps the complete run.
For explicit multi-target modes, set `maxItemsPerTarget` when supported.

For Follower Scraper, set both `maxItems` and `maxItemsPerTarget`.
Keep `includeTargetMetadata: true` for multi-target work.

### 4. Get Explicit Approval

Present:

1. Actor slug and mode or relation.
2. Public targets or search terms.
3. Global and per-target limits.
4. Current pricing source.
5. Expected output shape.
6. Estimated cost.
7. Proposed `maxTotalChargeUsd`.

Do not run until the user approves the exact input and charge cap.

### 5. Run with a Hard Charge Cap

Follow the execution procedure in [Run Safety](references/run-safety.md).
Use the selected Actor's REST identifier.
Do not use a run surface that cannot enforce the approved charge cap.
Do not retry failed or partial billable runs automatically.

### 6. Collect and Validate Results

Poll the returned run ID until it reaches a terminal status.
Fetch the default dataset only after success.

Preserve:

- Post and user IDs
- Canonical URLs
- Search-term attribution
- Target metadata and relations
- Dedupe and overlap behavior
- Missing, unavailable, filtered, and partial counts

Separate rows with `resultType: "diagnostic"` from data rows.
Use `status` and `message` as diagnostic fallbacks.

## Output

Report:

- Actor, mode, and public targets
- Approved limits, charge cap, run status, and dataset ID
- Data and diagnostic counts, partial targets, and retained provenance
- A concise answer tied to the collected evidence

Do not claim that a follow or audience overlap proves endorsement or shared intent.

## Error Handling

| Problem | Fix |
| --- | --- |
| Live schema unavailable | Stop. Retry read-only inspection later. |
| Input field rejected | Remove it or update it from the live schema. |
| Approval missing | Present the complete run plan and wait. |
| Hard cap unavailable | Use the canonical REST run endpoint. |
| Run failed or timed out | Report status and diagnostics. Do not auto-retry. |
| Dataset is empty | Check diagnostics, targets, and filters. |
| Partial target results | Preserve target metadata and report the gap. |

## Examples

Use `search` for discovery and `profileTweets` for a public profile timeline.
Use `thread`, `replies`, or `quotes` for direct post analysis.
Use `followers` or `following` for a public account.
Use `overlapMode: true` only for an approved audience comparison.

## Resources

- [Xquik X Tweet Scraper](https://apify.com/xquik/x-tweet-scraper)
- [Xquik X Follower Scraper](https://apify.com/xquik/x-follower-scraper)
- [Apify Run Actor API](https://docs.apify.com/api/v2/act-runs-post)
- [Apify API Authentication](https://docs.apify.com/api/v2)

Xquik is an independent third-party service. Not affiliated with X Corp. "Twitter" and "X" are trademarks of X Corp.
