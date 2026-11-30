# Changelog

All notable changes to the Teleleo public API specification. The format follows [Keep a Changelog](https://keepachangelog.com/en/1.1.0/); versions follow [semver](https://semver.org/).

## [1.3.0] - 2026-12-02

The subscription requirement is released in this minor version: the API was never meant to work for modems without a subscription, and it closes that gap rather than changing the contract of a paid modem.

### Added

- `GET /dongle` (both modes) and `GET /dongle/{dongle_id}`: `is_lifetime` of each modem - its subscription is lifetime (a modem bought in the store with one), it never ends and is never billed; `is_tariff_package_active` is then true, `tariff_package_id`, `tariff_package_end` and `trial_end` are null.
- `PUT /dongle/{dongle_id}/setting/wifi-isolation`: turns the Wi-Fi isolation of the modem on or off (devices on its Wi-Fi do not see each other or the computer on USB), needs modem firmware 5.1.0 (`x-min-firmware`); `dongle_setting.is_wifi_isolation_enabled` in `GET /dongle`.
- `PUT /dongle/{dongle_id}/setting/usb-gateway`: whether the modem is the gateway of the computer plugged into it over USB, off by default; after a change the modem reboots to apply it, and a firmware that cannot turn the gateway off answers `400 DONGLE_SETTING_USB_GATEWAY_NOT_SUPPORTED`. `dongle_setting.is_usb_gateway_enabled` in `GET /dongle` (takes effect from modem firmware 5.1.0). `dongle_online_status` 7 is set by this operation as well, when it sends the mode to the modem. Needs modem firmware 5.1.0 (`x-min-firmware`).
- `GET /dongle/{dongle_id}`, `PUT /dongle/{dongle_id}`: `dongle_setting`, `public_vpn_server` and `public_vpn_endpoint` of the modem, as in the full mode of `GET /dongle`.
- `GET /plan`: the prices of Teleleo and what each plan or product includes, in GBP (default) or EUR (`currency`): `subscriptions` of the cabinet (`plan` monthly or yearly, `name`, `period_type`, `period`, `price`, `features`), `products` of the store (`handle`, `title`, `price`, `subscription_months`, `features`, `url`, `is_available`) and `updated_at`; prices are decimal strings with two digits after the point. The one operation without a key (`security: []`, no `x-required-capability`), named in Authentication of `info.description`; a key sent with it must still be valid, otherwise `401`. The answer is cached for 5 minutes; when the prices cannot be read, the last good answer is served for up to 24 hours. Another `currency` answers `400 PLAN_CURRENCY_NOT_SUPPORTED`, no answer to serve `503 PLAN_CATALOG_UNAVAILABLE` with the `Retry-After` header (`503` is now among the status codes of the Conventions). Schemas `PlanCatalog`, `PlanListResponse`, `PlanProduct`, `PlanSubscription`, tag `Plan`.

### Changed

- `GET /dongle/{dongle_id}`, `PUT /dongle/{dongle_id}`: now `x-served-by: backend-api`. `sms_outgoing`, `sms_incoming`, `call_outgoing`, `call_incoming` and `is_wifi_extender_processing` carry the real values; they were always `0` and `false`. A legacy user key of an account that is not active gets `401 UNAUTHORIZED_EXCEPTION` instead of `401 USER_NOT_ACTIVE`, as on every operation served by backend-api.
- Every operation with `x-served-by: backend-api`: a request made with the legacy user key spends the request budget of its owner, 1200 requests a minute per person shared with the person's own requests from the cabinet and the app, in a fixed clock minute. Over it the operation answers `429` with `error_message` `RATE_LIMIT_EXCEEDED` and the `Retry-After` header, the seconds (1-60) until the minute ends. The legacy user key was not rate limited; the organization API key keeps its own limit and is not counted here.
- The API works only for modems with an active subscription; a trial counts as one. An operation answers `400 BILLING_ERROR_IDENTIFIER_DONGLE_SUBSCRIPTION_NOT_ACTIVE` when a modem the request names has no subscription (in the path, `dongle_id` or `dongle_ids` of the query or the body, or the modem of the call, mailing, redirection, call scenario, follow-up SMS setting, SOCKS proxy, SIP user or file the request names), and on every operation when no modem of the organization has one (contacts, contact groups and files included). Lists leave out the objects of modems without a subscription. Reading (SMS, calls, transcripts, USSD, statistics), the reboot, the Wi-Fi hotspot, switching a function off and deleting now need the subscription too; before, only sending and switching on did. `GET /dongle` and `GET /dongle/{dongle_id}` keep answering. The cabinet is not affected.
- `POST /mailing`, `POST /mailing/sms`, `POST /mailing/call`, `PUT /mailing/{mailing_id}`, `DELETE /mailing/{mailing_id}`: a modem without a subscription answers `BILLING_ERROR_IDENTIFIER_DONGLE_SUBSCRIPTION_NOT_ACTIVE` instead of `MAILING_MANAGEMENT_DONGLE_TARIFF_INVALID`; `POST /dongle/{dongle_id}/call` and `PUT /dongle/{dongle_id}/sms/{sms_id}` answer it instead of `DONGLE_ERROR_DONGLE_NOT_FOUND`.

### Fixed

- `dongle_online_status` 6 (Updating) and `409 DONGLE_FIRMWARE_UPDATING_EXCEPTION` of `POST /dongle/{dongle_id}/outgoing-sms`, `POST /dongle/{dongle_id}/outgoing-contact-sms`, `POST /dongle/{dongle_id}/reply-sms`, `POST /dongle/{dongle_id}/ussd`, `POST /mailing`, `POST /mailing/sms`, `POST /mailing/call`, `PUT /mailing/{mailing_id}`, and `409 DONGLE_WIFI_CLIENT_LIST_DONGLE_BUSY_EXCEPTION` of `GET /dongle/{dongle_id}/wifi/clients`: a modem is Updating only while it installs a firmware update, from the manifest that gives it files until the one that has nothing left to install. A modem that has not fetched its new target firmware yet stays Online and is not refused; it used to be Updating from the moment the target was assigned until the update was installed, an hour or longer for a modem that asks for updates hourly. The description of `DONGLE_WIFI_CLIENT_LIST_DONGLE_BUSY_EXCEPTION` no longer says it can last an hour or longer. Texts and behaviour only: no field or value changes.
- `PUT /dongle/{dongle_id}`: an empty `name` or one of spaces only, a `name` longer than 255 characters and a `number` longer than 50 answer `400 REQUEST_VALIDATION_EXCEPTION`, as `x-error-codes` says; they were answered with `400 DONGLE_ERROR_ERROR_WHILE_SAVING`.
- `PUT /dongle/{dongle_id}`: `x-error-codes` names `400 DONGLE_ERROR_CALL_SCENARIO_NOT_REMOVED`, the answer when switching `dongle_call_type_id` to 1 (SIP) cannot take the call scenario off the modem; nothing is changed then.
- `Dongle`: the descriptions of `dongle_setting`, `public_vpn_server`, `public_vpn_endpoint`, `wifi_extender_mode` and `dongle_wifi_extender_mode_id` say which operations return them. Texts only.
- `POST /redirection`, `PUT /redirection/{redirection_id}`: for redirection types 1 and 2, an address with a control character in `params.email` or `params.emails` is refused with `400 PARAMS_NOT_VALID_EXCEPTION`; a line break or a tab around `params.email` is still taken, the letter has always gone out to it. A line break escaped in a quoted local part passed the check of `params.emails`, and `params.email` was not checked at all; such an address was stored, and no mail could be sent to it.
- `POST /redirection`, `PUT /redirection/{redirection_id}`: for redirection types 4 and 5, `params.url` must be an http or https URL of a public host, otherwise `400 PARAMS_NOT_VALID_EXCEPTION`: an address of a private network, a single-label or internal name (`localhost`, `*.local`, `*.internal`) and any other scheme are refused. The SMS is POSTed to that URL from inside our network, so such an address never reached a server of the client.
- `POST /dongle/{dongle_id}/outgoing-sms`: `callback_url` must be an http or https URL of a public host, otherwise `400 SMS_ERROR_IDENTIFIER_INVALID_CALLBACK_URL`, for the same reason.
- Redirections and status callbacks are now sent only to a public address: the host is resolved when the request goes out, the request goes to the checked address and follows no redirect. A `url` or `callback_url` stored earlier that resolves to a private address gets nothing.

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
