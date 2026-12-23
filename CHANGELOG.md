# Changelog

All notable changes to the Teleleo public API specification. The format follows [Keep a Changelog](https://keepachangelog.com/en/1.1.0/); versions follow [semver](https://semver.org/).

## [1.10.0] - 2026-12-23

Released as a minor version on the decision of Teleleo, although by the Versioning rules of `info.description` changing the status of an existing outcome is a major release: a contact with a number another contact of the account has in another format was created (200) and is refused with `400 CONTACT_ERROR_IDENTIFIER_ALREADY_EXISTS_SAME_NUMBER` now, and a mailing to a national number with formatting (`8 (993) 611-51-89`) was refused with `400 MAILING_MANAGEMENT_INVALID_PHONE` and is accepted now (Fixed below). Both outcomes are what the descriptions of the operations already said. A modem number with an international call prefix in place of the plus (`00 44 7400 123456`), or a national one on a modem that has reported its network (`8 (993) 611-51-89` on a Russian SIM), was refused with `400 DONGLE_MANUAL_PHONE_DETERMINATION_NUMBER_EXCEPTION` and is accepted now; a short code (`123456`), a number with an extension (`+7 993 611-51-89 x123`), letters (`+1 800 FLOWERS`), digits of another script or full-width ones, and one that starts with `810` and was read as a Japanese number (`81 090 1234 5678`, refused unless the modem is on a Japanese network) were accepted and are refused with it now (Fixed below).

### Added

- `GET /sip-account`, `POST /sip-account`, `GET /sip-account/{sip_account_id}`, `PUT /sip-account/{sip_account_id}`, `DELETE /sip-account/{sip_account_id}`, `POST /sip-account/{sip_account_id}/password`: SIP accounts of an integration, tag `SipAccount`. An organization API key of type standard with `call.make` creates a SIP account for a person without a Teleleo account (`name`, `dongle_ids`); the server makes the login and the 32-character password, and the answer `SipAccount` carries `pbx_sip_connections` with a `WSS` address for a browser and, for each bound modem, its `pbx_sip_user` to dial `<pbx_sip_user>#<number>`. The account calls through its modems and is rung by their incoming calls, after the accounts of the owner and the extra SIP address of the modem and before the members, at most 10 accounts a call. It belongs to its key and works while the key works with `call.make` and the owner of the organization is active. At most 100 accounts an organization: `400 SIP_ACCOUNT_LIMIT_REACHED`; an unknown or foreign account `400 SIP_ACCOUNT_NOT_FOUND_EXCEPTION`; a modem without a SIP login `400 SIP_ACCOUNT_DONGLE_WITHOUT_SIP_LOGIN`. The legacy user key answers `401` on these operations. Described in SIP accounts of an integration of `info.description`.
- `PbxSipConnection`: a description; `pbx_sip_protocol` `WSS` comes only in a `SipAccount`.

### Changed

- `sim_state_id` of the modem in `GET /dongle` (not with `is_short=1`), `GET`/`PUT /dongle/{dongle_id}` and the `dongle` of a mailing: 5 no mobile network is no longer reserved. It is reported for another SIM card than the one on record for the modem (a SIM card swapped, or another eSIM profile switched on) that is still not on the mobile network at the second check in a row. It is set together with `dongle_online_error_code_id` 1 and a cleared number, and the modem then shows `dongle_online_status` 3 (error; 1 when it is offline); a determination of the number starts once the network answers. 6 and 7 stay reserved.

### Fixed

- `POST /contact`, `PUT /contact/{contact_id}`, `POST /contact/import`: a phone number with formatting is stored without it, `+7 (993) 611-51-89` as `+79936115189`, as the description of `POST /contact` said; it was stored as sent. Spaces (no-break ones too), dashes, brackets, dots, slashes and the invisible characters of a copied text are removed when only a plus and digits remain; a value with letters, `~`, `*` or `#` (an extension `x123` or `~123`, a USSD code) is kept as sent. A number that belongs to a contact of the account in another format is refused with `400 CONTACT_ERROR_IDENTIFIER_ALREADY_EXISTS_SAME_NUMBER`, also as the description said; it was created as a second contact. `PUT /contact/{contact_id}` no longer says the phone is written as sent; `phone` in `errors` of `POST /contact/import` is the number after normalisation. Contacts stored before keep their phone as it is and are matched only by the number in the same format; `PUT /contact/{contact_id}` of such a contact is refused with `400 CONTACT_ERROR_IDENTIFIER_ALREADY_EXISTS_SAME_NUMBER` while another contact of the account has its number without formatting.
- `GET /contact`: `phones[]` also matches a number in its normalised form, so the number a contact was created with still finds it; a contact stored before with the number as sent is found by that number as well.
- `POST /dongle/{dongle_id}/outgoing-sms`, `PUT /dongle/{dongle_id}/sms/{sms_id}`, `POST /dongle/{dongle_id}/call` (`number`), `POST /call-scenario`, `PUT /call-scenario/{call_scenario_id}` (`call_scenario_phones`): the number is stored and sent to the modem without the same formatting; it was kept as sent. A call of `POST /dongle/{dongle_id}/call` to a number with formatting now finds the contact of the account with that number and gets its groups in `initial_contact_group_ids`; a contact stored before with formatting is no longer found by such a call, which went to the modem with the formatting before.
- `POST /mailing`, `POST /mailing/sms`, `POST /mailing/call`, `PUT /mailing/{mailing_id}` (`mailing_phones`): the same formatting is removed, not only spaces. A national number with formatting (`8 (993) 611-51-89`) is read in the country of the modem, as one without formatting is, instead of `400 MAILING_MANAGEMENT_INVALID_PHONE`.
- `PUT /dongle/{dongle_id}/number`: the number is normalised before the check, as for contacts, and the verification SMS goes to the normalised number, which is the one stored: `+7 (993) 611-51-89` is stored as `+79936115189`; it was stored with the formatting, and the SMS went to the number as sent. A number without a plus is first read as dialled in the country of the mobile network of the modem, as the verification SMS goes from that country, with the call prefixes of that country (810 in Russia): `8 (993) 611-51-89` and `8 (495) 123-45-67` on a Russian SIM are `+79936115189` and `+74951234567` (the first was refused, the second was checked as a Vietnamese number), `097 123 45 67` on a Ukrainian one is `+380971234567`; in a country whose national numbers follow a trunk prefix, digits that start with its country code are read with it (`49 151 12345678` on a German SIM is `+4915112345678`). A number that is none there, or one on a modem that has not reported a network, is read with the country code, as it was before. An international call prefix (`00`, `011`, `0011`, `09`, `810`) in place of the plus is read as the plus: `00 44 7400 123456` is accepted instead of `400 DONGLE_MANUAL_PHONE_DETERMINATION_NUMBER_EXCEPTION`, and `81 090 1234 5678`, read before as a Japanese number with its trunk zero, is refused with it unless the modem is on a Japanese network. A number of another country, and the number of a SIM roaming abroad, are to be written with the plus: without it, digits that are also a number of the country of the network are read as that number. So is the number of a SIM of another country put in the modem, until that number is determined: until then the modem keeps the network of the previous SIM, and a national number is read in its country and is usually refused. A trunk prefix written after the country code is dropped: `+44 (0)7400 123456` is stored as `+447400123456`. The number of a SIM is a plus and digits: a short code (`123456`), an extension (`x123`), letters, digits of another script or full-width ones are refused with the same code; they were accepted, and the verification SMS went to them. A number stored before keeps its formatting. The example of `number` is a number the check accepts; the old one, from the range reserved for TV and film, was refused.
- `PUT /dongle/{dongle_id}` (`number`): a number of a SIM written with a plus, or with `00` in place of it, is stored in E.164: `+7 (993) 611-51-89` and `00 7 993 611 51 89` are stored as `+79936115189`; they were stored as sent. Any other value, digits without them included, is still stored as sent, and so is a number after another international call prefix (`011`, `09`, `810`), as national numbers of other countries start with them (`093 904 29 27`, a Ukrainian number): the operation sends no verification SMS and refuses no number.

## [1.9.0] - 2026-12-17

### Added

- `sim_state_id` in the modem: `GET /dongle` (not with `is_short=1`) and `GET`/`PUT /dongle/{dongle_id}`, and the `dongle` of a mailing. What the modem said about its SIM card at the last check: 1 ready, 2 no SIM card, 3 PIN required, 4 PUK required, 5 no mobile network, 6 not readable, 7 unknown (5-7 reserved, not reported yet); `null` until the first check or when the firmware of the modem cannot tell. Whether SMS, calls and USSD go through stays `is_sim_inserted`.

## [1.8.0] - 2026-12-17

Released as a minor version on the decision of Teleleo, although by the Versioning rules of `info.description` changing the status of an existing outcome is a major release: `GET /pricing` answered `503 PRICING_UNAVAILABLE` when no texts could be read and answers 200 with English names and an empty `features` now (Changed below). A client that handled the 503 keeps working: it gets a usable answer instead.

### Added

- `GET /pricing`: the `Cache-Control` header of the answer, `public, max-age=60`, or `no-store` for an answer that stands in for a better one (English instead of `lang`, no texts, or without the prices of a currency that cannot be read now). A cache that keeps an answer may serve it without checking the key, so a request with an invalid key may get it instead of `401`.

### Changed

- `GET /pricing`: when the texts can be read neither in `lang` nor in English, the answer is 200 with the prices, the subscriptions and products named in English and an empty `features`, instead of `503 PRICING_UNAVAILABLE`. `503 PRICING_UNAVAILABLE` now means only that there are no prices to serve.
- `GET /pricing`: the description no longer promises that a new price shows within 5 minutes: the prices and texts are kept for 5 minutes, the first request after that is still answered with them while they are read again, and an answer may be kept for a minute more.

### Fixed

- `GET /pricing`: a product with 0 months of subscription in the store is no longer answered with `prepaid` `{"period_type": "month", "period": 0}`, below the `minimum` 1 of `period`: the modem alone is answered with `prepaid` null, and a product with months of subscription (`teleleo-modem-1-month`, `teleleo-modem-6-months`, `teleleo-modem-12-months`) is not listed while it has 0 months.
- `POST /dongle/{dongle_id}/public-vpn/enable`: when another VPN tunnel on the server points at the address of the modem and may not be removed (for example another live modem has the same address), the answer is `409 DONGLE_PUBLIC_VPN_TUNNEL_CONFLICT_EXCEPTION` with a sentence for the user in `error_details`; it was an undocumented `500 DONGLE_PUBLIC_VPN_API_HTTP_RESPONSE_EXCEPTION` without details. Tunnels left by deleted modems no longer stop the enable.

## [1.7.0] - 2026-12-09

Released as a minor version on the decision of Teleleo, although by the Versioning rules of `info.description` changing the status of an existing outcome is a major release, announced in advance: `GET /call/{call_id}/transcript` answered 200 for a transcript older than 90 days and answers 400 now (Changed below). The term applies on the release day to every older transcript at once; a client that needs a transcript for longer should save it within 90 days of its `created_at`.

### Added

- `GET /call`, `GET /dongle/{dongle_id}/call/{call_id}`, `POST /dongle/{dongle_id}/call`: `call_failure_reason_id` and `dongle_error_code` of a call of a call mailing that ended as not received (`call_status_id` 5), saying why: 1 nobody answered, 2 the modem could not make the call (`dongle_error_code` is the code it reported: 3001 generic error, 3002 invalid audio file URL, 3003 audio file too large for the modem, 3011 invalid WAV file), 3 the modem did not confirm the call (after a timeout it may still have dialled), 4 the modem sent no result within 30 minutes. Both are null for any other call and for calls that ended before; schema `CallFailureReason`.
- Every operation that returns a mailing (`GET /mailing`, `GET /mailing/{mailing_id}`, `POST /mailing`, `POST /mailing/sms`, `POST /mailing/call`, `PUT /mailing/{mailing_id}`): `count_successful_calls`, `count_unsuccessful_calls` and `count_pending_calls` of a call mailing - its calls answered, ended without an answer (not received, canceled, missed) and not finished yet. A mailing ends once every call is finished, answered or not, so an ended mailing with no successful call went through to nobody. All three are 0 until the mailing is sent and null for an SMS mailing.
- `GET /organization/webhook`, `PUT /organization/webhook`, `DELETE /organization/webhook`: the modem webhook of the organization. `PUT` sets the URL (`url`, an http or https URL of a public host without percent-encoding in the host, at most 2048 characters, otherwise `400 ORGANIZATION_WEBHOOK_URL_INVALID`) and cancels the deliveries still waiting for the old one; `DELETE` switches it off. The answer is `OrganizationWebhook` (`is_enabled`, `url`, `created_at`, `updated_at`); `url` is `null` without `automation.manage`. Reading needs `automation.view`, changing `automation.manage`. Until the environment has the feature, the three answer `503 ORGANIZATION_WEBHOOK_UNAVAILABLE`.
- The events `dongle.offline` and `dongle.online`, POSTed to that URL as `DongleNetworkWebhookEvent` (`event_id`, `event`, `occurred_at`, `dongle`, `dongle_online_status`, `offline_since`), for modems with a subscription. `dongle.offline` is sent only when the modem has not come back within 60 seconds; up to 5 attempts (when due, then 1, 5, 30 and 120 minutes after the previous failed one), a 2xx status within 10 seconds is a success, redirects are not followed, at most 2 requests per organization are in flight; the order is not guaranteed, deduplicate by `event_id`. Described in Webhooks and request signing of `info.description`.
- `GET /organization/signing-secret`, `POST /organization/signing-secret`, `DELETE /organization/signing-secret`: the signing secret of the organization (`OrganizationSigningSecret`: `is_enabled`, `secret`, `created_at`, `previous_secret_expires_at`), `api_key.manage`. `POST` issues or rotates it, the previous secret signs alongside for 24 hours; `DELETE` switches signing off. Until the environment has the feature, the three answer `503 ORGANIZATION_SIGNING_SECRET_UNAVAILABLE`. With a secret, the modem webhook, HTTP redirections and the SMS status callback carry `X-Teleleo-Timestamp` and `X-Teleleo-Signature` (`v1=` HMAC-SHA256 of `<timestamp>.<raw body>`) and are sent as `application/json`; without one nothing changes. The format and verification examples in PHP and Node.js are in Webhooks and request signing of `info.description`.
- `api_key.manage` in the table of Roles and capabilities; tag `Webhook`.
- `GET /file/{file_id}`: `400 FILE_CONTENT_NOT_FOUND` in `x-error-codes`: the file is known and open to the key, but its content is missing from the storage; it answered `500` before.
- `is_sim_inserted` in the modem: `GET /dongle` (also with `is_short=1`), `GET`/`PUT /dongle/{dongle_id}` and the `dongle` of a mailing (`GET /mailing`, the answers of the mailing operations). Whether the modem can use its SIM card, as of the last check: `null` until the first check, `false` when there is no SIM card or the modem cannot use it (locked by PIN or PUK); such a modem stays online (VPN, proxy, Wi-Fi, settings, firmware), but SMS, calls and USSD are refused.
- `409 DONGLE_SIM_NOT_INSERTED_EXCEPTION` while the modem has no usable SIM card (`is_sim_inserted` false): `POST /dongle/{dongle_id}/outgoing-sms`, `/outgoing-contact-sms`, `/reply-sms`, `POST /dongle/{dongle_id}/ussd`; `POST /mailing`, `/mailing/sms`, `/mailing/call` when the mailing is created as planned (`mailing_status_id` 2); `PUT /mailing/{mailing_id}` when it switches the mailing to planned; `POST /call-scenario`, `PUT /call-scenario/{call_scenario_id}`, `POST /call-scenario/{call_scenario_id}/retry`; `PUT /dongle/{dongle_id}/number`; `POST /dongle/{dongle_id}/call`.

### Changed

- `PUT /dongle/{dongle_id}/setting/usb-gateway`: a lost answer of the modem is checked by asking it again for up to 25 s; a request that waits more than 10 s for another change of the mode of the same modem answers `400 DONGLE_SETTING_API_EXCEPTION`. `dongle_online_status` 7 is also set after a connection that gives the modem back the USB gateway mode it lost (a reset, a reflash), at most once a day.
- `PUT /dongle/{dongle_id}/setting/wifi-isolation`: one change of the mode at a time per modem: a request waits up to 10 s for another change of it, then answers `400 DONGLE_WIFI_API_EXCEPTION`; when the connection drops while the modem runs its isolation script, the modem is asked again until 25 s after the mode was sent.
- `POST /dongle/{dongle_id}/outgoing-sms` (`callback_url`) and the HTTP redirections: a URL with percent-encoding in the host, one that cannot be parsed, a host that turns into a private address once normalized (full-width digits and dots), or an IP literal of multicast, `fec0::/10`, NAT64, 6to4, IPv4-compatible `::a.b.c.d` or IPv4-translated `::ffff:0:a.b.c.d` is refused like any other URL that is not of a public host. A fix rather than a contract change: such a URL never reached a public host.
- `GET /call`, `GET /call/{call_id}/transcript`: a transcript is served for 90 days from its `created_at`. After that `transcript` is absent from `GET /call`, and `GET /call/{call_id}/transcript` answers `400 CALL_TRANSCRIPT_NOT_FOUND_EXCEPTION` instead of 200, as for a call without one. Call recordings are not affected.
- `POST /dongle/{dongle_id}/wifi-extender/enable`, `POST /dongle/{dongle_id}/wifi-extender/disable`: a command written to the modem that got no answer in time (the modem switches its network after accepting it, so the answer is often lost) answers `200` instead of `400 DONGLE_API_CONNECTION_EXCEPTION`; `is_wifi_extender_processing` stays true until the outcome, which comes as the push event `dongle_wifi_extender_processing_success` or `dongle_wifi_extender_processing_error` from the status webhook of the modem or, when none arrives, about 3 minutes later from the state of the modem saved on the server. `400 DONGLE_API_CONNECTION_EXCEPTION` now means the command was not sent.

## [1.6.0] - 2026-12-03

Released as a minor version on the decision of Teleleo, although by the Versioning rules of `info.description` removing an operation is a major release, and a deprecated operation is removed only in a major release after its `x-sunset`. `GET /plan` is removed before the date it announced: it was published in 1.3.0 on 2026-12-02 and replaced by `GET /pricing` in 1.5.0 a day later, so it lived one day and has no clients. What else is announced for v2 (the legacy user key and the other deprecated parts) is not touched and keeps its dates.

### Removed

- `GET /plan`, deprecated in 1.5.0 with `x-sunset` 2027-03-10, with its `currency` parameter, its codes `PLAN_CURRENCY_NOT_SUPPORTED` and `PLAN_CATALOG_UNAVAILABLE`, the schemas `PlanCatalog`, `PlanListResponse`, `PlanPrice`, `PlanProduct`, `PlanSubscription`, `PlanTrial` and the tag `Plan`. Use `GET /pricing`: the same subscriptions and products, keyed by the same values (`id` of a subscription is the former `plan`, `id` of a product the former `handle`), with their prices in every currency, their trial and prepaid subscription and the features of a site, without a key. The path now answers as any unknown path does, `404 ROUTE_NOT_FOUND`. `GET /pricing` is the one operation without a key (Authentication of `info.description`).

### Fixed

- `GET /pricing`: `trial` and `prepaid` of `PricingProduct` declare `type: object` next to `nullable: true`; OpenAPI 3.0 ignores `nullable` without a `type`, so a validator or a generated client could refuse their `null`. The answer is not changed. The copy of 1.5.0 published in this repository declared it already.

## [1.5.0] - 2026-12-03

### Added

- `GET /pricing`: what a Teleleo site shows next to its prices, in one request and without a key (`security: []`, like `GET /plan`): `subscriptions` (`id` monthly or yearly, `name`, `period_type`, `period`, `prices`), `products` (`id`, `name`, `prices`, `trial`, `prepaid`, `url`, `is_available`) and the `features` of the site (`id`, `text`). `site` (`main`, `corp`, `ai`, `it`; `main` by default) picks the features, `lang` (`en`, `es`, `fr`, `zh-CN`; `en` by default) the language of `name` and `text`; a text without a translation is answered in English. `prices` is a map by currency of decimal strings with two digits after the point (`{"GBP": "10.00", "EUR": "12.00"}`), a currency without a price is left out. `trial` is the free trial of a new modem (`{"period_type": "day", "period": 30}` today), null for the modem with a lifetime subscription; `prepaid` is the subscription that comes with the product: `{"period_type": "month", "period": N}`, `{"period_type": "lifetime", "period": null}`, or null for the modem alone. The items, their ids, order, prices, `url` and `is_available` are those of `GET /plan`, cached the same way. Another `site` answers `400 PRICING_SITE_NOT_SUPPORTED`, another `lang` `400 PRICING_LANGUAGE_NOT_SUPPORTED`, nothing to serve `503 PRICING_UNAVAILABLE` with the `Retry-After` header. Schemas `Pricing`, `PricingResponse`, `PricingSubscription`, `PricingProduct`, `PricingPrices`, `PricingTrial`, `PricingPrepaid`, `PricingFeature`, tag `Pricing`.

### Deprecated

- `GET /plan`: use `GET /pricing`, which answers the same subscriptions and products with the same prices. `GET /plan` keeps working as it does and is removed in v2, not before 2027-03-10 (`x-sunset`).

## [1.4.1] - 2026-12-02

Released as a patch on the decision of Teleleo, on the day of 1.4.0, although by the Versioning rules of `info.description` part of it is not one: removing `currency` of the answer and a `price` that can be null would make a major release, and `trial` a minor one. A client that reads `currency` of the answer must stop reading it; one that reads `price` should move to `prices`.

### Removed

- `GET /plan`: `currency` of the answer (`data.currency`), deprecated in 1.4.0. It repeated the `currency` parameter of the request: the currency of `price` is the one asked for (GBP when none is sent), and each entry of `prices` names its own currency.

### Added

- `GET /plan`: `trial` - the free trial every new modem gets, `{"period_type": "day", "period": 30}` today. It is counted from the first activation of the modem; a subscription, and the months of subscription that come with a product, start after it. It is read from the setting the trial runs on, so a change of the trial shows here. Schema `PlanTrial`.

### Changed

- `GET /plan`: `plan` of a subscription and `handle` of a product are keys that never change: look the item up by them. `handle` is no longer the address of the product page in the store: it is picked by the SKU of the product, one of `teleleo-modem`, `teleleo-modem-1-month`, `teleleo-modem-6-months`, `teleleo-modem-12-months` and `teleleo-modem-lifetime` - the values answered until now. `url` keeps following the store page. A product of the store without one of these keys is no longer listed.
- `GET /plan`: the subscriptions and products, their order and their `prices` are the same whatever `currency` is asked for: every item sold in GBP or in EUR is listed, keyed as above. The deprecated `currency` parameter picks only the currency of the deprecated `price`, which is now `null` when the item has no price in that currency (not sold in it, or the prices of that currency cannot be read now); in 1.4.0 such an item was not listed, and a currency asked for whose prices could not be read answered `503`. `503 PLAN_CATALOG_UNAVAILABLE` is now answered only when no currency has prices to serve.

### Deprecated

- `GET /plan`: `price` of subscriptions and products and the `currency` parameter stay deprecated as in 1.4.0: read the price in the currency you need from `prices`. They are removed in v2, not before 2027-03-10 (`x-sunset`).

## [1.4.0] - 2026-12-02

### Added

- `GET /plan`: `prices` of every subscription and product - its price in every currency it has one in, one entry `{"currency": "GBP", "value": 10}` per currency, GBP first, then EUR, so one request gives every currency. `value` is a JSON number with at most two digits after the point (`10`, `9.99`), not a string. A currency the plan or the product is not sold in is left out, never null; the currency of the answer is always there, with the amount of `price`. Schema `PlanPrice`.

### Changed

- `GET /plan`: the answer reads the prices of every currency. When the prices of another currency than the one asked for cannot be read and none of the last 24 hours are left, that currency is left out of `prices` and the answer still comes; `503 PLAN_CATALOG_UNAVAILABLE` is answered, as before, only when the currency asked for has no prices to serve. `updated_at` is the oldest read among the currencies in `prices`; while every currency reads well, it is the same as before.

### Deprecated

- `GET /plan`: the `currency` query parameter, `currency` of the answer and `price` of subscriptions and products - read the price in the currency you need from `prices`. They keep working as they do, and are removed in v2, not before 2027-03-10 (`x-sunset`).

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
