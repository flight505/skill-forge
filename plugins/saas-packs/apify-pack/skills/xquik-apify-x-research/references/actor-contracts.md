# Xquik Actor Contracts

## Xquik X Tweet Scraper

- Listing: <https://apify.com/xquik/x-tweet-scraper>
- Actor slug: `xquik/x-tweet-scraper`
- REST identifier: `xquik~x-tweet-scraper`
- Actor ID: `wAusCMrm284Voaw86`
- Global result cap: `maxItems`
- Optional explicit multi-target cap: `maxItemsPerTarget`

Supported modes:

- `legacy`
- `tweet`
- `tweets`
- `search`
- `profileTweets`
- `profileReplies`
- `profileMedia`
- `profileLikes`
- `listTweets`
- `article`
- `replies`
- `quotes`
- `thread`
- `retweeters`
- `favoriters`

Select one mode.
Use only target fields accepted by that mode.
`maxItems` applies across all search terms in one run.

Output controls include:

- Rich, raw, or legacy variants
- Camel case, snake case, or legacy field styles
- Nested or flat presets
- Optional diagnostic rows

Preserve search-term attribution when searches are combined.

## Xquik X Follower Scraper

- Listing: <https://apify.com/xquik/x-follower-scraper>
- Actor slug: `xquik/x-follower-scraper`
- REST identifier: `xquik~x-follower-scraper`
- Actor ID: `AaT0BcKU5GQh97wdt`
- Global result cap: `maxItems`
- Per-target result cap: `maxItemsPerTarget`

Supported relations:

- `followers`
- `following`
- `verified_followers`
- `list_members`
- `list_followers`
- `community_members`

Output modes include compact, full, and raw records.
Multi-target behavior includes first-target and merged results.
Use overlap only when the request requires comparison.

Keep `includeTargetMetadata: true` for multi-target runs.
This preserves the source account, list, or community.

## Contract Rules

- Inspect the live schema before each planned run.
- Treat the live Actor listing as the pricing source.
- Never hardcode prices.
- Stop when a documented field is absent from the live schema.
- Do not silently convert a failed target into an empty result.
