# Reeple Checkout docs

[Mintlify](https://mintlify.com) documentation for the Reeple Checkout API, deployed to
`docs-v2.reeple.ai`.

## Layout

```
docs.json                 navigation, theme, logo
index.mdx                 introduction
quickstart.mdx            a full create → pay → verify walkthrough
encryption.mdx            RSA payload encryption, with code in four languages
order-lifecycle.mdx       statuses, response codes, polling
payment-methods.mdx       card / bank transfer / USSD compared
currencies.mdx            supported currencies and amount units
callbacks-and-verification.mdx
sandbox-testing.mdx
troubleshooting.mdx
api-reference/            one page per endpoint
postman/                  hand-maintained collection + environment
```

## Development

```sh
npm i -g mint
mint dev          # http://localhost:3000
```

Run from the directory containing `docs.json`.

## Authoring conventions

Follow the existing pages rather than inventing a new shape.

- **Frontmatter** is only `title` (sentence case, imperative for endpoints) and `description`
  (one line, no trailing period).
- **Endpoint pages** run: lead paragraph → `## Endpoint` (an untagged fence with
  `METHOD https://api-v4.reeple.ai/...`) → `## Request body` → `## Payload (before encryption)`
  → `## Request example` (a `bash` curl) → `## Response` (a realistic `json` body) →
  `### Response fields` → callouts.
- **Parameters are markdown tables**, `| Field | Type | Description |`, with `**Required.**` or
  `Optional.` leading the description cell. This site does not use `ParamField`,
  `ResponseField`, `CodeGroup` or an OpenAPI playground.
- **Components** in use: `Note`, `Warning`, `Tip`, `Info`, `Card`, `CardGroup`, `Steps`/`Step`,
  `Tabs`/`Tab`, `Accordion`/`AccordionGroup`.
- **Links** are root-relative: `/api-reference/orders/pay-order`.

### Two rules specific to this site

1. **Never name the upstream provider.** These docs describe the Reeple API. Provider brand
   names, their key prefixes and their hostnames must not appear — use `YOUR_PUBLIC_KEY`,
   `YOUR_SECRET_KEY`, and `https://api-v4.reeple.ai`. There's a check for this below.
2. **Don't invent response bodies.** Several endpoints have no published response from the
   provider. Those pages say so in a `<Note>`. Leave it that way until the shape has actually
   been confirmed against a sandbox account — a plausible-looking fabricated response is worse
   than an honest gap.

## Checks

```sh
# no page is orphaned and no nav entry is missing
python3 - <<'EOF'
import json, os
D = "."
d = json.load(open(f"{D}/docs.json"))
pages = [p for t in d["navigation"]["tabs"] for g in t["groups"] for p in g["pages"]]
files = {os.path.relpath(os.path.join(r, f), D)[:-4]
         for r, _, fs in os.walk(D) for f in fs if f.endswith(".mdx")}
print("missing:", [p for p in pages if p not in files] or "none")
print("orphaned:", sorted(files - set(pages)) or "none")
EOF

# the provider is never named
grep -rniE 'blaaiz|payinvert|BLZP|payshiga' . --include='*.mdx'

# every endpoint points at the right base URL
grep -rhoE 'https://api-v[0-9]+\.reeple\.ai' . --include='*.mdx' | sort -u
```

## Publishing

Install the Mintlify GitHub app from the
[dashboard](https://dashboard.mintlify.com/settings/organization/github-app). Changes deploy
automatically on push to the default branch.

## Related

- `../reeple-proxy` — the reverse proxy serving `api-v4.reeple.ai`, and the redirect wrapper
  page at `payment-v2.reeple.ai`.
