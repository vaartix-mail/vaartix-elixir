# Changelog

## Unreleased

- `Vaartix.Emails.list/2`: filter the email list by `:tag` (`"name"` or `"name:value"`), `:domain_id`, and
  `:since` / `:until` (a date, an ISO 8601 time with a zone, a `Date` or a `DateTime`), plus the existing API
  filters `:status`, `:search`, `:days` and `:api_key_id`.

## 0.1.0

- First release: send (with idempotency keys, scheduling, tags, attachments and open/click tracking),
  batch send, get, list and cancel emails, update domain tracking defaults, manage webhook
  endpoints and deliveries, and `Vaartix.Webhook.verify/4` (Standard Webhooks, constant-time comparison),
  including the receiving server's reply (`diagnosticCode`) for delays and bounces.
