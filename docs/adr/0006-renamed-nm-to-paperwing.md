<!-- SPDX-License-Identifier: AGPL-3.0-only -->

# 0006 — The product is Paperwing; some identifiers keep the old name NM

Status: accepted, 2026-12-02.

## Why rename

The product was called NM and its binary `nm`. `nm` is also the binutils symbol lister that most
Linux machines already have, so `nm serve` on a host could run the wrong program. The product, its
binary, its crate and its configuration prefix are now `paperwing` / `PAPERWING_`.

## What changed

- The binary and crate: `paperwing` (`paperwing serve`, `paperwing worker`, `paperwing all`, …).
- Configuration: every setting is `PAPERWING_<NAME>`. The old `NM_<NAME>` is still read for every
  one of them (`config::env_layers`, and `config::env_var` for `CONFIG_FILE` and `LOG`), so an
  existing `.env` or deployment keeps working without an edit. When both are set, `PAPERWING_` wins.
- The compose service is `paperwing`; the image's binary, user and entrypoint are `paperwing`.
- Names a person sees: the UI heading and page title, the OpenAPI title, the passkey relying-party
  name, the recovery-codes file name, and the docs.

## What keeps `nm`, and must not be renamed

Each of these is stored, mailed or relied on by someone outside this repository. Renaming one
breaks something that already exists, and nothing in the test suite would show it.

| Identifier | Where | What a rename would break |
| --- | --- | --- |
| `nm:suppression:v1` | `crypto::SUPPRESSION_DOMAIN` | every stored suppression hash: erased and unsubscribed people become mailable |
| `nm:public-token:v1` | `public::token::PUBLIC_DOMAIN` | every unsubscribe and confirm link already mailed |
| `nm:track-token:v1` | `public::track::TRACK_DOMAIN` | every tracked link already mailed |
| `nm:selection:v3` | `contacts::selection::SELECTION_DOMAIN` | outstanding selection tokens (bump only as that comment says) |
| `nm_` API key prefix | `auth::api_keys` | every API key already issued |
| `nm_session` cookie | `auth::sessions::COOKIE_NAME` | every session: everyone is signed out |
| `urn:nm:problem:<code>` | `error.rs` | API clients that match on problem types (the documented contract) |
| `…:nm` Feedback-ID suffix | campaign, confirmation and test sends | the continuity of Gmail feedback-loop reporting |
| `nm-` form element ids | `web/src/routes/form-detail.tsx` | consistency with embed code already pasted into customers' pages, and styling written against it |
| Compose project `nm` / `nm-local`, Postgres user and database `nm`, volume `nm_target` | compose files, `scripts/dev*.sh`, CI | existing volumes would look empty, and a Postgres volume ignores new credentials |
| `nm-import-` temp files | `contacts::import` | the sweep that deletes abandoned uploads, which matches on this prefix |
| `migrations/*` | | sqlx checksums: an edited migration stops the database migrating |

Planning notes under `.scratch/` and the earlier ADRs are history and keep the name they were
written with.

## Not carried over

A log filter that names the crate, such as `NM_LOG=nm=debug`, no longer matches anything: log
targets follow the crate name, now `paperwing::…`. Write `paperwing=debug` instead. The same
applies to any log search or alert keyed on an `nm::` target.
