# Documentation project instructions

## About this project

- This is a documentation site built on [Mintlify](https://mintlify.com)
- It documents the **Reeple Checkout API** — card, bank transfer and USSD payments
- Pages are MDX files with YAML frontmatter
- Configuration lives in `docs.json`
- The companion reverse proxy lives in `../reeple-proxy`

## Terminology

- Say **order**, not "transaction" or "payment intent" — an order is the unit of work
- Say **payment method** for the customer-facing choice, **payment option** only when quoting
  the API's own `otherPaymentOptions` field
- Say **public key** / **secret key** for the two API keys, and **encryption key** for the RSA
  key — never call the encryption key an API key, they are different credentials
- Say **reference** for the merchant's own order reference; qualify Reeple's identifiers
  explicitly (`processorReference`, `orderPaymentReference`, `paymentReference`)
- Say **final status** rather than "completed" — `isFinalStatus` is the field readers branch on

## Style preferences

- Use active voice and second person ("you")
- Keep sentences concise — one idea per sentence
- Use sentence case for headings
- Bold for UI elements: Click **Settings**
- Code formatting for file names, commands, paths, and code references
- Parameters go in markdown tables, not `ParamField` — match the existing pages

## Content boundaries

- **Never name the upstream payment provider.** These docs describe the Reeple API. Provider
  brand names, key prefixes and hostnames must not appear anywhere, including in example
  responses. Use `YOUR_PUBLIC_KEY` / `YOUR_SECRET_KEY` and `https://api-v4.reeple.ai`.
- **Never invent a response body.** Where the upstream has published no response, the page says
  so in a `<Note>`. Leave the gap until the shape is confirmed against a sandbox account.
- Don't document the proxy's internals — `x-reeple-callback-url` is the only part of it that is
  a public integration detail.
- Don't promise webhooks. This API has none; status is poll-only.
- Always be explicit that a success response from pay-order is **not** proof of payment. This is
  the single most consequential thing a reader can get wrong.
