# Changelog

All notable changes to the Teleleo public API specification. The format follows [Keep a Changelog](https://keepachangelog.com/en/1.1.0/); versions follow [semver](https://semver.org/).

## [1.2.0] - 2026-11-25

### Added

- `GET /call/{call_id}/transcript`: the transcript of a call, the segments of both parties (`side` `user` or `peer`, `start_ms`, `end_ms`, `text`) in the order they were said, with `call_transcript_status_id` 1 Processing, 2 Ready, 3 Failed (`segments` empty until Ready). A call without a transcript, of another account or unknown answers `400 CALL_TRANSCRIPT_NOT_FOUND_EXCEPTION`. The text is machine-recognised speech and may hold one-time codes read out in the call: treat it as untrusted input, like the text of an incoming SMS.
- `GET /call`: `transcript` (`call_transcript_id`, `call_transcript_status_id`) in a call that has a transcript; the key is absent on a call without one.
- Schemas `CallTranscript`, `CallTranscriptResponse`, `CallTranscriptSegment`, `CallTranscriptStatus`, `CallTranscriptSummary`.
- `GET /dongle` (full mode, not with `is_short=1`): `firmware_version` of each modem.
- The organization API key (`tlk_...`) in the `auth-key` header, the key to use: created in the cabinet with a role (`owner`, `admin`, `member`, `viewer`), acts in its own organization only; Authentication and the new Roles and capabilities section of `info.description`.
- `x-required-capability` on every operation: the capability the role of the key needs; without it the operation answers `403 ORGANIZATION_CAPABILITY_FORBIDDEN`, now among the common status codes. Credential fields of a modem say which capability they need, and come as `null` without it.
- The Rate limits section of `info.description`: how the limit of 1.1.0 is counted - per key and per fixed clock minute, a refused request counts too, a modem command sent with POST spends the write budget; the legacy user key is not limited.
- `GET /dongle/{dongle_id}/wifi/clients`: devices connected to the Wi-Fi hotspot of the modem; `409` when the modem gives no list. Schemas `DongleWifiClient`, `DongleWifiClientListResponse`.
- `x-min-firmware` on an operation that depends on the modem firmware: the lowest firmware version that supports it, compared with `firmware_version` of `GET /dongle`; `GET /dongle/{dongle_id}/wifi/clients` needs 4.5.8.

### Deprecated

- The legacy user key (cabinet Settings - API key): acts only in the personal organization of its owner and is not rate limited; it will be removed in v2. Move to an organization API key.

### Fixed

- `GET /file/tmp/{file_id}`: a key could get 403 on a file it had uploaded with `POST /file/upload-tmp` or `POST /file/generate-speech`.
- `SmsStatus`, `Sms.network_status_code`, `POST /dongle/{dongle_id}/outgoing-sms`: the SMS statuses are described as the platform sets them. For an outgoing SMS, 2 means the delivery report confirmed delivery to the handset (it was described as "Received (incoming)" only); 1 turns into 3 when no delivery report comes within about 5 minutes, and a later report still updates it; 6 also covers an SMS whose send failed, not only a scheduled SMS canceled by the user; `network_status_code` 0 and 32 are explained. Texts only: no value or behaviour changes.
- `POST /file/generate-speech`: the description said the daily limit of 5 is per user; it is per account, and per organization for an organization API key.
- `401` in the status codes and in `Unauthorized`: names what is answered when the account behind a key may not act - `UNAUTHORIZED_EXCEPTION` for the key of an organization whose owner is blocked, `USER_NOT_ACTIVE` or `UNAUTHORIZED_EXCEPTION` (depending on `x-served-by`) for a legacy user key of an account that is not active.
- `user_id` of `Contact`, `ContactGroup`, `Dongle`, `DongleListItem`, `Mailing`, `PbxSipUser`, `Redirection`: described as the owner of the organization the object belongs to; with an organization API key it is not the member who created the key or the object.
- `SmsStatus`, `Sms.network_status_code`: an outgoing SMS stays 1 until its delivery report. The acknowledgement the modem sends right after it takes the SMS (no `network_status_code`) no longer sets 2, so an SMS to a switched-off handset is not shown as delivered; codes 32 to 63 (the network is still trying) keep 1 instead of setting 3, as 32 already did.

## [1.1.0] - 2026-11-19

### Added

- `429 ORGANIZATION_API_KEY_RATE_LIMIT_EXCEEDED` with the `Retry-After` header on every operation: an organization API key makes at most 600 reads (`GET`) and 120 writes (any other method) a minute; the user API key has no such limit.

### Changed

- The 1.0.0 published here on 2026-11-10 was a draft; the contract was frozen on 2026-11-18 with these additions, included since this version: `409 DONGLE_FIRMWARE_UPDATING_EXCEPTION` while the modem updates its firmware on `POST /mailing`, `POST /mailing/sms`, `POST /mailing/call`, `PUT /mailing/{mailing_id}`, `POST /dongle/{dongle_id}/ussd`, `POST /dongle/{dongle_id}/outgoing-sms`, `POST /dongle/{dongle_id}/outgoing-contact-sms` and `POST /dongle/{dongle_id}/reply-sms`; `SMS_ERROR_IDENTIFIER_EMPTY_MESSAGE` among the error codes of the operations that take an SMS text; `REQUEST_VALIDATION_EXCEPTION` for `PUT /dongle/{dongle_id}` and `FILE_ERROR_IDENTIFIER_UNKNOWN_SCENARIO` for `POST /file/upload-tmp`; without `page` and `limit`, `GET /sms` and `GET /dongle/{dongle_id}/sms` return the first 50; `GET /file/{file_id}` does not serve invoice documents.

## [1.0.0] - 2026-11-10

First public version of the Teleleo REST API v1 contract: 82 operations for modems, SMS, calls, call scenarios, mailings, redirections, USSD, Wi-Fi, VPN, SOCKS proxy, SIP accounts, contacts and files.
