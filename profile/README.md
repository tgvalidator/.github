# TG Validator

TG Validator provides synchronous Telegram registration and ID-to-username checks, plus five file-based services.

[**Website**](https://tgvalidator.com) · [**API documentation**](https://tgvalidator.com/api-docs) · [**Pricing**](https://tgvalidator.com/pricing) · [**Get an API key**](https://tgvalidator.com/register?utm_source=github&utm_medium=referral&utm_campaign=tgvalidator_profile)

## Official example repositories

Each repository has an OpenAPI contract, `product.json`, `llms.txt` and runnable clients in Python, Node.js, Go, Java, C#, PHP and Shell.

| Service | Input | Synchronous code | File code | Minimum billable entries per file |
| --- | --- | --- | --- | ---: |
| Registration | E.164 phone number | [`tg`](https://github.com/tgvalidator/telegram-number-checker-api) | [`tg_batch`](https://github.com/tgvalidator/telegram-bulk-registration-api) | 500 |
| Activity | E.164 phone number | — | [`tg_active_batch`](https://github.com/tgvalidator/telegram-bulk-activity-api) | 500 |
| Profile | E.164 phone number | — | [`tg_profile_batch`](https://github.com/tgvalidator/telegram-bulk-profile-api) | 1,000 |
| Username existence | Username | — | [`tg_username_batch`](https://github.com/tgvalidator/telegram-bulk-username-api) | 500 |
| ID to username | Numeric Telegram user ID | [`tg_id_to_username`](https://github.com/tgvalidator/telegram-id-to-username-api) | [`tg_id_to_username_batch`](https://github.com/tgvalidator/telegram-id-to-username-api) | 0 |

## Choosing a request

Use `https://api.tgvalidator.com` with the `X-API-Key` header. Only process identifiers you are authorized to check.

- Use `POST /api/v1/check` for one identifier or `POST /api/v1/batch-check` for 1–100 in input order. A list item with `exists: false` is unresolved. ID lookups are charged only when a username is returned.
- Submit 1–500,000 entries with `POST /api/v1/bulk-tasks`. The default file size limit is 20 MB. Phone files require one country per task and the `country` field before `file`. Omit it for usernames and numeric IDs.
- A billing minimum applies only when a file produces billable results. Zero means the charge reflects the billable count.
- Poll `GET /api/v1/bulk-tasks/{id}` at least 30 seconds apart. Download `data.result_url` when `data.status` is `success`.

Username checks return an existence signal. The profile service takes phone numbers. The former username profile service has been retired.

[Guides and discussions](https://github.com/tgvalidator/tgvalidator-resources) · [Pricing](https://tgvalidator.com/pricing)

*Last reviewed: 2026-12-14.*
