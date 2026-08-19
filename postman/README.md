# Reeple Checkout API — Postman collection

A Postman collection covering the Reeple Checkout API, mirroring the pages under
`../api-reference/`.

## Files

| File | What it is |
|---|---|
| `reeple-checkout.postman_collection.json` | 27 requests across 12 folders |
| `reeple-checkout.postman_environment.json` | `baseUrl` plus the variables the requests reference |

## Importing

1. In Postman, **Import** → drop both files in.
2. Select the **Reeple Checkout API** environment from the environment picker.
3. Fill in `publicKey` and `secretKey` (both are stored as secret-type variables, so they
   aren't exported if you share the environment).
4. Set `reference` to a unique value — you'll change this for each new order.

## Authentication

Collection-level auth sends `api-key: {{publicKey}}` on every request. Three folders override
it with `{{secretKey}}`:

- **Tokenize Charge with Sec key**
- **Verify Order with Sec key**
- **Refund Order with Sec key**

Sending the wrong kind of key returns `401 — Invalid public key passed` or
`401 — Invalid SECRET key`, which is the API telling you the key is valid but of the wrong type
for that endpoint. See `../api-reference/authentication.mdx`.

## Working with encrypted payloads

Most request bodies are RSA-encrypted and sent as `{ "data": "<ciphertext>" }`. Every encrypted
request is paired with a **`Sample Payload to encrypt`** request in the same folder holding the
*plaintext* body — that plaintext is the thing you actually need to know, and it is the reason
those requests are in the collection rather than being collapsed away.

To run an encrypted request on sandbox:

1. Open the folder's `Sample Payload to encrypt` request and edit the plaintext body.
2. Send it. It goes to `POST /charge/data/encrypt`.
3. Copy `data` from the response into the `encryptedData` environment variable.
4. Send the real request in the same folder — its body is `{ "data": "{{encryptedData}}" }`.

> `/charge/data/encrypt` **does not exist in production.** It is a sandbox aid. Implement RSA
> encryption yourself before going live — see `../encryption.mdx`.

Two shape quirks worth knowing:

- **Track event** uses a capitalised envelope key: `{ "Data": ... }`, not `{ "data": ... }`.
- **Save Card** is the only `PATCH` endpoint.

## A full run-through

| Order | Folder | Note |
|---|---|---|
| 1 | Ping | Confirms connectivity and that your key is accepted |
| 2 | Get Order Fee | Optional — quote the total before creating anything |
| 3 | Create Order | Set a fresh `reference` first |
| 4 | Banks | Only if paying by bank transfer or USSD |
| 5 | Pay Order | Pick the sample payload matching the method |
| 6 | Get Order Status | Repeat until `data.isFinalStatus` is `true` |
| 7 | Verify Order | Secret key — the authoritative answer |

## Notes

- There is no OpenAPI spec for this API. The collection is maintained by hand alongside the
  MDX pages under `../api-reference/`; changing one means changing the other.
- Encrypted `data` values are left empty rather than filled with placeholder ciphertext — a
  stale ciphertext would fail to decrypt and look like a bug in your integration.
- No saved example responses are included. Real response shapes are documented on each
  endpoint's page under `../api-reference/`.
- Several endpoints have no published response body from the provider (save-card, payment
  links, refunds, chargebacks). Those pages say so explicitly — confirm the shapes against your
  own sandbox account rather than assuming.
