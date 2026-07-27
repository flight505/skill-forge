# Safe Xquik Actor Runs

## Scope

Collect only public data needed for the stated research task.
Respect access controls, platform rules, and applicable law.
Do not target private profiles.
Do not infer sensitive traits.

## Approval Gate

Before execution, show:

- Actor and route
- Public targets
- Input JSON
- Global and per-target limits
- Live pricing source
- Estimated cost
- Maximum approved charge

Require explicit approval for the exact input and cost cap.

## Authentication

Use `APIFY_TOKEN`.
Send it only in an authorization header.
Never:

- Add it to a URL
- Store it in the input JSON
- Print it
- Commit it
- Include it in an output artifact

## Execution

Use the canonical endpoint:

```text
POST https://api.apify.com/v2/actors/<actor-id>/runs
```

Pass the approved JSON as the request body.
Pass `maxTotalChargeUsd` as a query option.
Do not execute if the cap cannot be enforced.
Do not auto-retry.

Save the approved JSON object as `approved-input.json`.
Set the selected Actor's REST identifier and approved cap.

```bash
XQUIK_ACTOR_ID="xquik~x-tweet-scraper"
APPROVED_MAX_CHARGE_USD="APPROVED_VALUE"

curl --fail-with-body --silent --show-error \
  --request POST \
  --header "Authorization: Bearer ${APIFY_TOKEN}" \
  --header "Content-Type: application/json" \
  --data-binary "@approved-input.json" \
  "https://api.apify.com/v2/actors/${XQUIK_ACTOR_ID}/runs?maxTotalChargeUsd=${APPROVED_MAX_CHARGE_USD}"
```

Use `xquik~x-follower-scraper` for audience research.

## Result Review

Check the run status before reading the dataset.
Keep data rows separate from diagnostic rows.
Preserve stable IDs, URLs, target metadata, and query attribution.
Report partial, filtered, unavailable, or failed targets.

Treat follower and overlap data as a public relationship snapshot.
Do not treat it as proof of endorsement, identity, or intent.
