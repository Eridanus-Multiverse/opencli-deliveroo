# Changelog

## 0.2.0 - 2026-12-23

- checkout: a basket row that is only the upsell hint "Add £x to make this a reward order" is skipped instead of failing the preview with `MONEY_ROW_AMBIGUOUS`. The same hint mixed with other text, or any other £ sentence, still stops.
- checkout: once the confirm code is consumed, every failure (identity check, lost session, keypress error, no order page, bot wall) ends with "Result unknown": the code is not given back, and you are asked to check your Deliveroo orders and payment history before a new preview.
- Tests for both; README pitfalls 19 and 20.

## 0.1.0 - 2026-11-08

- Initial release.
