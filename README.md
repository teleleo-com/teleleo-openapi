# Teleleo OpenAPI specification

Teleleo is a platform for managing SIM-card modems from the cloud: SMS, calls, USSD, mailings, redirections, Wi-Fi, VPN and SOCKS proxy. This repository holds the official OpenAPI 3.0 description of the Teleleo REST API v1.

- **Spec:** [`openapi.yaml`](openapi.yaml), version 1.10.0, 99 operations
- **Base URL:** `https://app.teleleo.com/react_api`
- **Auth:** the `auth-key` header with an organization API key (`tlk_...`), created in the Teleleo cabinet in the team settings of the organization with a role: `owner`, `admin`, `member` or `viewer`. The personal key from Settings → API key still works but is deprecated and will be removed in v2

## SDKs

| Language | Install | Repository |
|---|---|---|
| Python | `pip install teleleo` | [teleleo-com/teleleo-python](https://github.com/teleleo-com/teleleo-python) |
| TypeScript / JavaScript | `npm install teleleo` | [teleleo-com/teleleo-node](https://github.com/teleleo-com/teleleo-node) |

## Check your key

```bash
curl -H "auth-key: $TELELEO_API_KEY" "https://app.teleleo.com/react_api/dongle?is_short=1&limit=1"
```

## Use the spec

- Browse it locally: `npx @redocly/cli preview-docs openapi.yaml`
- Import it into Postman, Insomnia or Bruno to try the requests.
- Generate a client for a language without an official SDK with any OpenAPI 3.0 generator.

## Conventions in short

The full rules are in `info.description` of the spec. The ones a client needs most:

- **Success** is HTTP 200 with `{"data": ...}`.
- **Errors** share one body: `{"is_successful": false, "code": <HTTP status>, "error_message": "<CODE>", "error_details": [...], "request_id": "..."}`. Act on `error_message`, quote `request_id` to support.
- **A missing object** answers 400 with an `error_message` that contains `NOT_FOUND` (v1 does not use 404 for it).
- **Pagination:** `page` is 0-based, `limit` is 1 to 1000, a paginated answer carries `total_count`.
- **Arrays in the query** are repeated with square brackets: `dongle_ids[]=1&dongle_ids[]=2`.
- **Dates** in answers are `YYYY-MM-DD HH:MM:SS[.ffffff]` in UTC; date filters also take RFC 3339 with an offset.
- **Rate limits:** an organization API key makes at most 600 reads (`GET`) and 120 writes a minute; above that the API answers `429` with `Retry-After`.
- **Roles:** every operation names the capability it needs in `x-required-capability`; a key whose role lacks it gets `403 ORGANIZATION_CAPABILITY_FORBIDDEN`.
- **Webhooks:** an organization can set one URL that gets `dongle.offline` and `dongle.online` of its modems (`PUT /organization/webhook`), and a signing secret (`POST /organization/signing-secret`) that adds `X-Teleleo-Timestamp` and `X-Teleleo-Signature` to every request Teleleo sends to it. The events, the retries and how to verify a signature are in Webhooks and request signing of `info.description`.

## Versioning

`info.version` follows semver; the rules for what counts as a breaking change are in the spec. Changes are listed in [CHANGELOG.md](CHANGELOG.md).

## Support

support@teleleo.com · [teleleo.com](https://teleleo.com)

## License

[MIT](LICENSE)
