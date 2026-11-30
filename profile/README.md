# TG Validator

Telegram registration, activity, profile, username and user-ID checks.

[**Website**](https://tgvalidator.com) · [**API documentation**](https://tgvalidator.com/api-docs) · [**Pricing**](https://tgvalidator.com/pricing) · [**Get an API key**](https://tgvalidator.com/register?utm_source=github&utm_medium=referral&utm_campaign=tgvalidator_profile)

## Official example repositories

Each repository has an OpenAPI contract, `product.json`, `llms.txt` and runnable clients in Python, Node.js, Go, Java, C#, PHP and Shell.

| Repository | Product code | How it runs | Input |
|---|---|---|---|
| **[Telegram Registration Check](https://github.com/tgvalidator/telegram-number-checker-api)** | `tg` | Realtime (single or multi) | phone number (E.164) |
| **[Telegram Bulk Registration Check](https://github.com/tgvalidator/telegram-bulk-registration-api)** | `tg_batch` | Bulk file task | phone number (E.164) |
| **[Telegram Bulk Activity Check](https://github.com/tgvalidator/telegram-bulk-activity-api)** | `tg_active_batch` | Bulk file task | phone number (E.164) |
| **[Telegram Bulk Profile Check](https://github.com/tgvalidator/telegram-bulk-profile-api)** | `tg_profile_batch` | Bulk file task | phone number (E.164) |
| **[Telegram Bulk Username Check](https://github.com/tgvalidator/telegram-bulk-username-api)** | `tg_username_batch` | Bulk file task | Telegram username |
| **[Telegram Bulk ID to Username](https://github.com/tgvalidator/telegram-id-to-username-api)** | `tg_id_to_username_batch` | Bulk file task | numeric Telegram user ID |
| [tgvalidator-resources](https://github.com/tgvalidator/tgvalidator-resources) | — | — | Technical notes, guides and announcements |

## Which call to use

All endpoints share one API key (`X-API-Key`), one balance and the base URL `https://api.tgvalidator.com`.

- **Realtime:** `POST /api/v1/check` for one identifier, or `POST /api/v1/batch-check` for up to 100. The answer comes back in the same response — use it in sign-up forms, CRMs and support tools.
- **Bulk:** `POST /api/v1/bulk-tasks` uploads a `.txt`/`.csv` file and returns a task id; poll `GET /api/v1/bulk-tasks/{id}` and download `result_url` when it succeeds.

Prices are on the [pricing page](https://tgvalidator.com/pricing); the repositories do not hard-code them.

*Last reviewed: 2026-11-30.*
