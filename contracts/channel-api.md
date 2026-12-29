# Channel API catalogue

Every endpoint and Notification type between a Channel and the backend. Decided in [Endpoints and Notification types in the Channel API](https://github.com/potluck-labs/kitty/issues/23). The mechanism and conventions are ADR 0005, from [The contract between Channels and the backend](https://github.com/potluck-labs/kitty/issues/11).

This file is the source for `contracts/channel-api.yaml`, the OpenAPI file both services build against. If the two disagree, fix this file first, then the YAML.

Later tickets added their endpoints and fields: [Leaving a Group, removing a Member, and the Invite code lifecycle](https://github.com/potluck-labs/kitty/issues/42), [Dates and time zones for Transactions and statistics](https://github.com/potluck-labs/kitty/issues/43), [Closing an Account that has Transactions](https://github.com/potluck-labs/kitty/issues/44), and [Write channel-api.yaml 1.1.0](https://github.com/potluck-labs/kitty/issues/68), which added the date cases, the rule that a Closed Account can't become the Default Account, and the amount limits. [Name matching on Unicode 17.0](https://github.com/potluck-labs/kitty/issues/70) moved name matching to Unicode 17.0. [Write channel-api.yaml 1.3.0](https://github.com/potluck-labs/kitty/issues/76) added `group_changed` and `sender_has_no_side`, and settled open questions about edits, deletes, and the `Idempotency-Key`.

## Conventions

From ADR 0005, repeated here so this file reads on its own.

### Versions

`info.version` in `contracts/channel-api.yaml` is a semantic version, starting at 1.0.0. Every change to the YAML in `kitty` bumps it. Each ticket that copies the YAML into a service names the version to copy.

The backend sends a `Kitty-API-Version` response header on every response, including `GET /health` and every error. Its value is the `info.version` of the backend's YAML copy, such as `Kitty-API-Version: 1.0.0`, so a Channel can see which contract the running backend serves.

### Headers

| Header | On | Value |
|---|---|---|
| `Authorization` | Every request except `GET /health` | `Bearer <Channel API key>`. The key tells the backend which Channel calls. |
| `Kitty-Actor` | Every request except `GET /health`, `GET /v1/privacy-notice`, and Channel calls | The acting Channel identity, such as the Telegram user id. |
| `Kitty-Actor-Username` | Every request that has `Kitty-Actor` | The actor's Telegram @username without the `@`. Left out if they have none. The backend stores the latest one on the Channel identity. A username is unique in Telegram at any one time, so the backend also removes the same username from every other Channel identity in that Channel. |
| `Idempotency-Key` | Every `POST`, `PUT`, `PATCH`, and `DELETE`, except `POST /v1/notifications/acks` | Made from the Telegram update, so a retry of the same update sends the same key: `tg:<chat_id>:<message_id>` for a command, `tg:cb:<callback_query_id>` for a button press, and `tg:upd:<update_id>` for a chat event. When one update leads to a second write, the key of the second write has a suffix, such as `tg:cb:<callback_query_id>:join` or `tg:<chat_id>:<message_id>:link`. A call that comes from no update, such as a lease renewal, gets a UUID, and its retries reuse the UUID. A draft gets a UUID when the bot creates it, and the bot stores the UUID with the draft. |
| `If-Match` | `PUT` and `DELETE` on a Transaction only | The `ETag` value, with its quotes, such as `If-Match: "1"`. |

A **Channel call** is a request that the Channel makes for itself, not for a User. It has no `Kitty-Actor`, and it never gets `actor_not_registered` or `notice_not_accepted`. Only these are Channel calls:

- `GET /v1/notifications`, `POST /v1/notifications/lease-renewals`, and `POST /v1/notifications/acks`.
- `PUT /v1/chats/{chat_id}`, after a supergroup migration.
- `DELETE /v1/chats/{chat_id}`, when someone removes the bot from the chat. That person may not be a User.

**Edited messages**: the bot sends no request for an edited command message. It replies once that editing a sent command changes nothing, and that the User can tap Edit on the receipt. Editing through Telegram is not in the MVP (`docs/telegram-recording.md`).

### Values

- Ids are UUIDv7 strings. A Channel id, such as a Telegram chat id, is never a Kitty id. It is always a string, such as `"-1001234567890"`.
- Amounts are integer cents in EUR. €36.90 is `3690`.
- A Transaction `amount` is at most 99,999,999,999 cents (€999,999,999.99). An `opening_balance`, in `POST /v1/me/accounts` and `PATCH /v1/me/accounts/{account_id}`, is from -99,999,999,999 to 99,999,999,999.
- An amount outside these limits doesn't match the schema, so it gets `400 invalid_request`. The bot refuses such amounts in its parser first, so a User never causes this error. An `amount` of zero or below still gets `422 validation_failed` with `amount_not_positive`.
- Timestamps are RFC 3339 in UTC. Dates are `YYYY-MM-DD`.
- JSON fields use `snake_case`.
- A Member, Category, Account, or Group in a response is an object with `id` and `name`, so one call is enough to write one message.
- The bot ignores fields it doesn't know, and handles an unknown enum value, error code, or Notification type with a generic fallback and a log warning.

### Lists

Every list in the MVP has a maximum, so it returns all items in one response:

| Limit | `limit` | Maximum | Refused by |
|---|---|---|---|
| Members in a Group, Placeholder Members included | `group_members` | 50 | `POST /v1/memberships`, `POST /v1/groups/{group_id}/members` |
| Categories in a Group | `group_categories` | 50 | `POST /v1/groups/{group_id}/categories` |
| Accounts of a User, Untracked money not included | `user_accounts` | 20 | `POST /v1/me/accounts` |
| Groups of a User, the Personal Group included | `user_groups` | 50 | `POST /v1/groups`, `POST /v1/memberships` |

A request that would go over a limit gets `409 limit_reached`, with `limit` set to the name of the limit. Cursor pagination is added only to a list that can grow without limit, such as a later list of Transactions. Notifications use `limit` and a lease.

### Names

- Groups, Members, and Accounts: at least one letter or digit, at most 64 characters.
- Categories: at least one letter or digit, at most 32 characters.
- These names are unique under the matching rule below, not as typed: Member names in one Group, Category names in one Group, and the Account names of one User, open and Closed Accounts alike. A deleted Account's name is free.
- Group names are not unique. Two Groups of one User can have names that match. `POST /v1/memberships` then returns the warning `same_group_name`.

### Errors

Every error is RFC 9457 Problem Details with a stable `code`.

| Status | `code` | Meaning |
|---|---|---|
| 400 | `invalid_request` | The body, parameters, or headers don't match the schema. A bug in the Channel. |
| 401 | `invalid_api_key` | The API key is missing or wrong. |
| 403 | `actor_not_registered` | No User has this Channel identity. The bot shows the privacy notice. |
| 403 | `notice_not_accepted` | The User hasn't accepted the current notice. Carries `current_version`. Every endpoint returns it except reading and accepting the notice, the export, Erasure, and Channel calls. A User who refuses new terms can still take their data and leave. |
| 403 | `not_permitted` | The User can see it but may not do this. |
| 404 | `not_found` | It doesn't exist, or the User can't see it. This applies everywhere a request names it: in the path or in the body. The one exception is the `group_id` of a Transaction `PUT`, which gets `group_changed`. |
| 409 | `request_in_progress` | A request with this `Idempotency-Key` is still running. |
| 409 | one code per rule | A domain rule refuses the request. Each endpoint lists its codes. |
| 412 | `revision_conflict` | The `If-Match` revision is not the current one. Carries `current_revision`. |
| 422 | `idempotency_key_reused` | The same `Idempotency-Key` came with a different body. |
| 422 | `validation_failed` | Carries `errors: [{field, code}]`. Each endpoint lists its field codes. |
| 428 | `if_match_required` | A Transaction `PUT` or `DELETE` has no `If-Match`. |

The idempotency check runs before the revision check. On a deleted Transaction, `409 transaction_deleted` wins over `412 revision_conflict`. "Errors" under each endpoint below lists only the codes added to this table.

## Name matching

The bot matches typed names against `GET /v1/me/directory`. The backend uses the same rule to keep names unique. Both services must give the same result for every case below, and each service's CI runs this table.

To turn a name into its match key:

1. Apply Unicode NFKD.
2. Remove every character from U+0300 to U+036F (Combining Diacritical Marks). These are the accents of Latin, Greek, and Cyrillic letters. Marks in other scripts stay, because there they change the meaning, such as the voiced mark in `ガス` or the vowel signs in Devanagari.
3. Lower-case with the Unicode default mapping: `str.lower()` in Python, `toLowerCase()` in TypeScript.
4. Replace every `ς` (final sigma) with `σ`. Step 3 picks the form from the next character, so without this step `ΟΔΟΣ-Α` and `ΟΔΟΣΑ` give different keys.
5. Keep only characters in categories `L` (letters), `N` (numbers), and `M` (marks).
6. Apply Unicode NFC, so the key is easy to read and compare in logs.

Two names match when their keys are equal. An empty key means the name has no letter or digit.

Both services use Unicode 17.0: Node 26 in the backend and Python 3.15 in the bot. Each service's CI fails when `process.versions.unicode` (Node) is not `17.0`, or `unicodedata.unidata_version` (Python) is not `17.0.0`. A Unicode upgrade is then one change to both services together, and it adds test cases for the new characters.

| Input | Key | Note |
|---|---|---|
| `Eating out` | `eatingout` | |
| `eating-out` | `eatingout` | |
| `Eating_Out` | `eatingout` | |
| `Café` | `cafe` | Accents are ignored. |
| `CAFÉ` | `cafe` | |
| `Ben N.` | `benn` | |
| `Ｌｉｄｌ` | `lidl` | Full-width letters fold to plain ones. |
| `Москва` | `москва` | |
| `Ёлка` | `елка` | The Cyrillic diaeresis is an accent, so step 2 removes it. `Елка` matches. |
| `Straße` | `straße` | `ß` is kept. `Strasse` doesn't match it. |
| `ΟΔΟΣ` | `οδοσ` | Step 4 turns `ς` into `σ`. |
| `οδοσ` | `οδοσ` | Matches `ΟΔΟΣ`. |
| `Οδός` | `οδοσ` | Matches `ΟΔΟΣ`. The accent goes in step 2. |
| `ΟΔΟΣ-Α` | `οδοσα` | |
| `ΟΔΟΣΑ` | `οδοσα` | Matches `ΟΔΟΣ-Α`. |
| `ガス` | `ガス` | The voiced mark stays. `カス` doesn't match it. |
| `किताब` | `किताब` | Devanagari vowel signs stay. `कातब` doesn't match it. |
| `١٢٣` | `١٢٣` | Arabic-Indic digits stay as they are. `123` doesn't match them. |
| `꟒` | `ꟓ` | New in Unicode 17.0. Its small letter `ꟓ` is older, so `ꟓ` matches it. Unicode 16.0 gives an empty key. |
| `Flat 3B` | `flat3b` | |
| `🏠🏠` | (empty) | No letter or digit. |
| `!!!` | (empty) | |

A Telegram @username matches without the `@` and ignoring case. A Member with a username can be named by the username or by their Member name.

## Dates

From ADR 0014 and "Dates" in `docs/telegram-recording.md`. Both services must give the same result for every case below, and each service's CI runs this table.

- The backend computes a revision's `happened_on` once, from `happened_at` and the time zone of the User who sends the revision.
- The bot turns a local date and time into `happened_at` with the sender's time zone. A date with no time means 12:00 local time.
- A local time that doesn't exist, on the day clocks go forward, moves forward by the gap. When clocks jump from 02:00 to 03:00, 02:30 means 03:30.
- A local time that happens twice, on the day clocks go back, means the first one, before the clocks go back.

In Python, `datetime(..., tzinfo=ZoneInfo(zone), fold=0)` gives both of the last two rules.

Both services use IANA time zone data release 2026e. It is the release in the backend's Node version, `process.versions.tz` in Node 26. The bot pins the `tzdata` package to 2026.5, whose `tzdata.IANA_VERSION` is `2026e`, and runs with an empty `PYTHONTZPATH`, so that `zoneinfo` reads only that package and never the system's zone files. Each service's CI fails when `process.versions.tz` (Node) or `tzdata.IANA_VERSION` (Python) is not `2026e`. A time zone data upgrade is then one change to both services together, as for Unicode.

The backend checks the moment and the zone against the Transaction date. The bot checks the local date and time and the zone against the moment.

| Time zone | Local date and time | Moment (UTC) | Transaction date | Note |
|---|---|---|---|---|
| `Europe/Lisbon` | `2026-11-30 23:30` | `2026-11-30T23:30:00Z` | `2026-11-30` | The same moment as the next row, on another date. |
| `Europe/Berlin` | `2026-12-01 00:30` | `2026-11-30T23:30:00Z` | `2026-12-01` | It is already 1 December in Berlin. |
| `Europe/Berlin` | `2026-11-02` | `2026-11-02T11:00:00Z` | `2026-11-02` | A date with no time is 12:00 local time. |
| `Europe/Berlin` | `2026-11-18 18:30` | `2026-11-18T17:30:00Z` | `2026-11-18` | 18:30 in Berlin, in winter time. The worked example "Recording with a date". |
| `Europe/Berlin` | `2026-03-29 02:30` | `2026-03-29T01:30:00Z` | `2026-03-29` | Doesn't exist: clocks jump from 02:00 to 03:00. It moves forward by the gap, to 03:30 summer time. |
| `Europe/Berlin` | `2026-10-25 02:30` | `2026-10-25T00:30:00Z` | `2026-10-25` | Happens twice: clocks go back from 03:00 to 02:00. The first one, in summer time. |
| `America/Santiago` | `2026-09-06 00:00` | `2026-09-06T04:00:00Z` | `2026-09-06` | Doesn't exist: south of the equator, clocks go forward in September, and Chile changes them at midnight, from 00:00 to 01:00. It moves forward to 01:00. |
| `America/Santiago` | `2026-09-06` | `2026-09-06T15:00:00Z` | `2026-09-06` | A date with no time on the day clocks go forward: 12:00 summer time. |
| `America/Santiago` | `2026-04-04 23:30` | `2026-04-05T02:30:00Z` | `2026-04-04` | Happens twice: at midnight, clocks go back to 23:00 on 4 April. The first one, in summer time. The UTC date is a day later. |
| `America/Santiago` | `2026-04-05` | `2026-04-05T16:00:00Z` | `2026-04-05` | A date with no time on the first day after clocks go back: 12:00 winter time. |
| `Pacific/Kiritimati` | `2026-11-02` | `2026-11-01T22:00:00Z` | `2026-11-02` | UTC+14, so the UTC date is a day earlier. |

## Health

### `GET /health`

No API key, no `/v1`. Returns `200` when the backend can reach its database, and `503` otherwise, both with an empty body. Healthchecks.io and the deploy step use it, and look only at the status. This `503` is the one error that is not Problem Details.

## Sign-up and the privacy notice

### `GET /v1/privacy-notice`

Needs the API key but no `Kitty-Actor`. Returns `{version, markdown}`, the current notice. A notice version is an integer from 1. The text has one source in `kitty` and ships with the backend.

### `POST /v1/users`

Signs up the `Kitty-Actor`. Request: `{notice_version, first_name}`, where `first_name` is the sender's Telegram first name. Creates the User, the Channel identity with its username, the Personal Group with its 11 default Categories, and Untracked money. The User's Member in the Personal Group is named from `first_name` with steps 1 and 2 of `POST /v1/memberships`, and the backend doesn't keep `first_name` itself. The Personal Group has no other Member, so the name never needs a suffix. It creates no other Account, so the new User has no Default Account until they add one. Until then, their own side of a Transaction goes to Untracked money.

Response `201`: `{user_id, personal_group: {id, name}}`.

Errors: `409 already_registered`. `422 validation_failed` with `notice_version_outdated` when the version is not the current one.

### `POST /v1/me/notice-acceptances`

Accepts a new notice version. Request: `{version}`. Response `204`.

Errors: `422 validation_failed` with `notice_version_outdated`.

## The User's own data

### `GET /v1/me/directory`

Everything the sender can name, for the bot's resolver. One call per command.

```json
{
  "user_id": "…",
  "time_zone": "Europe/Berlin",
  "groups": [
    {
      "id": "…",
      "name": "Flat 3B",
      "is_personal": false,
      "has_chat": true,
      "members": [
        { "id": "…", "name": "Ana", "username": "ana", "is_me": true, "is_placeholder": false },
        { "id": "…", "name": "Dad", "username": null, "is_me": false, "is_placeholder": true }
      ],
      "categories": [ { "id": "…", "name": "Groceries" } ]
    }
  ],
  "accounts": [
    { "id": "…", "name": "Bank", "is_default": true, "is_untracked": false, "is_closed": false },
    { "id": "…", "name": "Untracked money", "is_default": false, "is_untracked": true, "is_closed": false }
  ]
}
```

- `members` lists current Members only. Former Members can't be named.
- `username` is set only for a User Member who has one.
- `accounts` has no balances. Balances come from `GET /v1/me/accounts`. Each Account has `is_closed`, so the resolver can answer a Closed Account with a problem that suggests `/account reopen`.
- `time_zone` is the sender's IANA time zone. The bot uses it to turn `on:` into `happened_at` (ADR 0014).

### `PUT /v1/me/time-zone`

Sets the sender's time zone, from `/timezone`. Request: `{time_zone}`, an IANA name such as `Europe/Lisbon`. Response `204`. Only revisions written after the change use the new zone. The default for a new User is `Europe/Berlin`.

Errors: `422 validation_failed` with `time_zone_unknown`.

### `GET /v1/me/export`

Returns the export as one JSON document, which the bot sends as a file in the private chat. It holds `format_version`, the User with their time zone, their Channel identities with usernames, their Accounts with balances and `closed_at`, every Transaction they recorded or are a Party to with all revisions, their Group memberships with the other Members' names, their computed balances, and the accepted notice version.

### `POST /v1/me/erasure`

Runs Erasure at once. Request: `{keep_name}`, `false` by default. Response `204`. Open balances never block it. The bot does the export offer, the list of open balances from `GET /v1/me/balances`, and the confirm step first.

Writes `member_erased` to each Group the User leaves behind. If the User was the Group owner there, `new_owner` names the User Member who joined first after them.

In a Group the User already left, their old Member becomes a former Placeholder Member named "Former member N", and their Postings there move to its Book (ADR 0015). Nobody can name it, claim it, or settle with it.

Erasure removes the Channel identity, so a retry of this request gets `403 actor_not_registered`, not the stored `204`. The bot treats `actor_not_registered` on a retry of `POST /v1/me/erasure` as success and shows the done message.

## Channel chats

`{chat_id}` is the Channel's own chat id. The API key tells the backend which Channel, so a chat id only has to be unique inside one Channel.

### `GET /v1/chats/{chat_id}`

Returns the linked Group: `{chat_id, group: {id, name}}`.

Errors: `404 chat_not_linked`.

### `POST /v1/chats`

Links a chat to a Group with the one-time code from `/group link`. Request: `{link_code, chat_id, title}`. The sender must be a current Member of the code's Group. Response `201`: `{chat_id, group: {id, name}}`.

Writes `chat_linked`.

Errors: `404 link_code_unknown`. `409 link_code_used`, `link_code_expired`, `chat_already_linked`, `group_already_linked`. `403 not_permitted`.

### `PUT /v1/chats/{chat_id}`

Moves a link to a new chat id after a supergroup migration. A Channel call, with no `Kitty-Actor`. Request: `{new_chat_id}`. Response `200` with the link. The Group's id doesn't change.

Errors: `404 chat_not_linked`.

### `DELETE /v1/chats/{chat_id}`

Removes the link. Response `204`. The Group and its Transactions stay. Two forms:

- With `Kitty-Actor`, from `/group unlink`. Only a current Member may do this.
- As a Channel call, when someone removes the bot from the chat. There is no permission check, because the bot can no longer use the chat.

Writes `chat_unlinked` to the chat before the link is removed. In the Channel call form, `unlinked_by` is `null`, and the Notification goes to each User Member privately, because the bot can no longer write to the chat.

Errors: `404 chat_not_linked`. `403 not_permitted`.

## Groups and Members

### `POST /v1/groups`

Makes a Group with the sender as its only Member and the 11 default Categories. Two forms:

- `{name}`, from `/group new`.
- `{chat: {chat_id, title}}`, from `/start@kitty_bot` in a chat with no link. The backend names the Group after the title, or "Group chat" if the title is "Personal" or has no letter or digit. It links the chat in the same step.

Response `201`: the Group as in `GET /v1/groups/{group_id}`, plus `name_from_fallback: true|false`.

Errors: `422 validation_failed` with `name_reserved` or `name_invalid`. `409 chat_already_linked`, `limit_reached`.

### `GET /v1/groups/{group_id}`

Returns `{id, name, is_personal, owner_member_id, members: [{id, name, is_placeholder}], chat: {chat_id, title} | null}`. Only current Members may read it. `owner_member_id` is the Group owner, so `/group` can mark them. A Personal Group's owner is its User.

### `PATCH /v1/groups/{group_id}`

Renames the Group. Request: `{name}`. Any current Member. Response `200` with the Group.

Writes `group_renamed`.

Errors: `409 personal_group_restricted`. `422 validation_failed` with `name_reserved` or `name_invalid`.

### `GET /v1/groups/{group_id}/invite-code`

Returns `{code}`, the Group's one reusable Invite code. A Channel shows it as `t.me/kitty_bot?start=<code>`. Any current Member. The code never expires.

Errors: `409 personal_group_restricted`.

### `POST /v1/groups/{group_id}/invite-code`

Rotates the Invite code, from `/group invite new`. Returns `{code}`, the new code. The old code stops working at once, and a join with it gets `404 invite_code_unknown`. Any current Member. Writes no Notification.

Errors: `409 personal_group_restricted`.

### `PUT /v1/groups/{group_id}/owner`

Hands the Group owner role to another Member, from `/group owner`. Request: `{member_id}`. Group owner only. Response `200` with the Group.

Writes `owner_changed`.

Errors: `403 not_permitted`. `409 not_a_user_member` when `member_id` is a Placeholder Member.

### `POST /v1/groups/{group_id}/chat-link-codes`

Returns `{code, expires_at}` for `t.me/kitty_bot?startgroup=<code>`. It works once, for 1 hour, and a newer one cancels it. Any current Member.

Errors: `409 personal_group_restricted`, `group_already_linked`.

Every code Kitty issues is at most 32 characters from `A-Z a-z 0-9 _ -`, so it fits Telegram's start parameter.

### `POST /v1/memberships`

Joins a Group with an Invite code, either the Group's code or a single-use Claim code. Request: `{invite_code, first_name, last_initial}`. `last_initial` is one letter or `null`. The backend builds the Member name from them and keeps neither:

1. Remove any `@` at the start of `first_name`, and cut it to 56 characters. This leaves room for a suffix within the 64-character limit.
2. If the result has no letter or digit, or is `me` under the matching rule, use "Member".
3. Use the first of these names that no Member of the Group has under the matching rule: "Ben", then "Ben N." (only if `last_initial` is set), then "Ben 2", "Ben 3", and so on.

With a Claim code, the sender takes over that Placeholder Member and its name.

A Former Member who joins with the Group's Invite code gets their old Member back. Their name is checked again with the steps above, and changes only if another Member now has it.

Response `201`: `{group: {id, name}, member: {id, name}, claimed: true|false, warnings: [...]}`. A warning is `same_group_name` when the sender now has two Groups whose names match.

Writes `member_joined`, or `placeholder_claimed` for a Claim.

Errors: `404 invite_code_unknown`, also for a rotated Invite code or a cancelled Claim code. `409 invite_code_used`, `invite_code_expired` (a Claim code older than 7 days), `already_member`, `limit_reached`.

### `DELETE /v1/memberships/{group_id}`

The sender leaves the Group, from `/group leave`. Response `204`. The sender becomes a Former Member: they keep their Book, and nothing recorded later touches it.

- Leaving doesn't rotate the Invite code.
- If the sender is the Group owner, the role passes to the remaining User Member who joined first.
- If the sender is the last User, the Group ends. Kitty deletes its Placeholder Members and their Books, cancels the Invite code and any Claim codes, and removes the chat link. Nobody can see or join the Group after that.

Writes `member_left`, or `chat_unlinked` with `reason: last_member_left` when the Group ends and has a chat.

Errors: `409 open_balances`, which carries the sender's nonzero balance lines in this Group in `lines`, in the shape of `GET /v1/me/balances`. `409 personal_group_restricted`.

### `POST /v1/groups/{group_id}/members`

Adds a Placeholder Member. Request: `{name}`. Any current Member. Response `201`: `{id, name, is_placeholder: true}`.

Errors: `409 name_taken`, `personal_group_restricted`, `limit_reached`. `422 validation_failed` with `name_reserved` (`me` or a name starting with `@`) or `name_invalid`.

### `PATCH /v1/groups/{group_id}/members/{member_id}`

Renames a Member. Request: `{name}`. A User renames only their own Member. Any current Member renames a Placeholder Member. Response `200`.

Errors: `403 not_permitted`. `409 name_taken`. `422 validation_failed` with `name_reserved` or `name_invalid`.

### `DELETE /v1/groups/{group_id}/members/{member_id}`

Removes a Member. Two cases:

- **A Placeholder Member**: any current Member, while it has no Postings. Response `204`. Cancels any open Claim code for it.
- **A User Member**: the Group owner only. Their place in this Group goes to a new Placeholder Member with the same name. All their Postings in this Group move to its Book, and their payments move to its Untracked money (ADR 0015). It works whatever the balances are, and it rotates the Invite code. Response `200`: `{placeholder: {id, name}}`.

Writes `member_removed` for a User Member.

Errors: `403 not_permitted`. `409 member_has_postings` (a Placeholder Member only), `cannot_remove_self`, which points to leaving.

### `POST /v1/groups/{group_id}/members/{member_id}/claim-codes`

Issues a single-use Invite code tied to a Placeholder Member. Request: none. Any current Member. Response `201`: `{code, expires_at}`. The bot always sends it to the sender's private chat.

The code stops working after 7 days. A newer Claim code for the same Placeholder Member cancels the older one, and removing or claiming the Placeholder Member cancels any open code.

Errors: `409 not_a_placeholder`.

## Categories

Any current Member of the Group. Only a rename writes a Notification.

### `GET /v1/groups/{group_id}/categories`

Returns `[{id, name}]` in the Group's order.

### `POST /v1/groups/{group_id}/categories`

Request: `{name}`. Response `201`: `{id, name}`.

Errors: `409 name_taken`, `limit_reached`. `422 validation_failed` with `name_invalid`.

### `PATCH /v1/groups/{group_id}/categories/{category_id}`

Request: `{name}`. Response `200`. Every Expense in it shows the new name. A rename is not a revision, so the Transaction history doesn't show it.

Writes `category_renamed`.

A new name that matches only this Category's own name, such as `groceries` for "Groceries", is not `name_taken`.

Errors: `409 name_taken`. `422 validation_failed` with `name_invalid`.

### `DELETE /v1/groups/{group_id}/categories/{category_id}`

Response `204`.

Errors: `409 category_in_use`, `last_category`. `category_in_use` means that a Posting in any revision uses the Category, so a deleted Expense or an old revision counts too.

## Accounts

Only the owner sees or changes an Account.

### `GET /v1/me/accounts`

Returns `[{id, name, balance, opening_balance, is_default, is_untracked, closed_at}]`. Untracked money is in the list with its balance. Its `opening_balance` is `null`, because it has none. `closed_at` is `null` while the Account is open.

Without parameters, it returns open Accounts only. `?include_closed=true` returns all Accounts. For `/account` and Account balances, the bot asks with `include_closed=true`. It shows a Closed Account whose balance is not zero, marked closed, and names the Closed Accounts at zero on one "Closed:" line in `/account`.

### `POST /v1/me/accounts`

Request: `{name, opening_balance}`. `opening_balance` defaults to 0 and may be below zero. Response `201` with the Account. The User's first Account becomes their Default Account, so `is_default` is `true`.

Errors: `409 name_taken`, also when a Closed Account has the name. `409 limit_reached`. `422 validation_failed` with `name_reserved` ("untracked") or `name_invalid`.

### `PATCH /v1/me/accounts/{account_id}`

Request: `{name?, opening_balance?}`. Changing the opening balance changes its amount only, never its timestamp. Response `200`.

Errors: `409 name_taken`, `untracked_money_restricted`. `422 validation_failed` with `name_reserved` or `name_invalid`.

### `DELETE /v1/me/accounts/{account_id}`

Response `204`. Allowed only while the only Postings are the opening balance. A deleted Account is hidden for good, and its name is free. An Account with Transactions is closed instead.

Errors: `409 account_has_postings`, `default_account`, `untracked_money_restricted`.

### `POST /v1/me/accounts/{account_id}/close`

Closes an Account, from `/account close`. Response `200` with the Account. Closing records no Transaction. If the Account is already closed, the call changes nothing and still returns `200`.

Errors: `409 account_not_empty` when the Account balance is not zero, `default_account`, `untracked_money_restricted`.

### `POST /v1/me/accounts/{account_id}/reopen`

Reopens a Closed Account exactly as it was, from `/account reopen`. Response `200` with the Account. If the Account is already open, the call changes nothing and still returns `200`.

### `PUT /v1/me/default-account`

Request: `{account_id}`. Response `200` with the Account.

Errors: `404 not_found` when `account_id` is not one of the sender's Accounts. `409 account_closed` when `account_id` is a Closed Account, `untracked_money_restricted`.

## Transactions

One collection for all five kinds. Renames have no revisions, but every Transaction change does.

### Request bodies

Every kind has `amount`, `note` (optional, up to 200 characters), and `happened_at` (optional). The bot always sends `happened_at`: the Telegram message's send time, or the time from `on:`. "Defaults to now" is only a fallback for other Channels.

| `kind` | Fields |
|---|---|
| `expense` | `group_id`, `category_id`, `payer_member_id`, `account_id`, `split`, `merchant`, `origin_chat_id` |
| `loan` | `group_id`, `lender_member_id`, `borrower_member_id`, `account_id`, `origin_chat_id` |
| `settlement` | `group_id`, `payer_member_id`, `payee_member_id`, `balance` (`shared` or `loan`), `account_id`, `origin_chat_id` |
| `transfer` | `from_account_id`, `to_account_id` |
| `income` | `account_id` |

- `merchant` is optional free text, stored as typed.
- `origin_chat_id` is optional: the chat the command came from. The backend uses it only to decide `transaction_recorded`.
- The bot always sends `balance` for a Settlement. It picks it from the balances, as `docs/telegram-recording.md` says.
- `account_id`, `from_account_id`, and `to_account_id` can't name a Closed Account.

### `happened_at` and `happened_on`

Decided in [Dates and time zones for Transactions and statistics](https://github.com/potluck-labs/kitty/issues/43), ADR 0014.

- Each revision stores `happened_at`, the moment in UTC, and `happened_on`, its date. The backend computes `happened_on` once, from the time zone of the User who sends the revision, and never again. A later change of zone moves nothing.
- Statistics, receipts, Notifications, and the export use `happened_on`. Ordering, the opening check in ADR 0012, and the future check use `happened_at`.
- A `happened_at` more than 5 minutes after the backend's clock is refused with `happened_at_in_future`. The 5 minutes allow for clock difference between Telegram and the VPS. Any past date is allowed.
- A `PUT` without `happened_at` keeps both values. A `PUT` with it computes `happened_on` again, in the zone of the User who sends the edit.
- An opening balance gets `happened_on` from the owner's zone when the Account is made.

`split` is one of:

```json
{ "kind": "equal",   "member_ids": ["<Ana>", "<Ben>", "<Cara>"] }
{ "kind": "exact",   "shares": [ { "member_id": "<Ana>", "amount": 2000 }, { "member_id": "<Ben>", "amount": 1690 } ] }
{ "kind": "percent", "shares": [ { "member_id": "<Ana>", "percent": 60 }, { "member_id": "<Ben>", "percent": 40 } ] }
```

- `percent` is a JSON number above 0 with at most two decimal places. The percentages must add up to exactly 100, so a three-way split is `33.34`, `33.33`, `33.33`. More decimal places get `422 validation_failed` with `percent_invalid`.
- The backend computes the Shares in cents and gives any leftover cent to a random Member, as `docs/telegram-recording.md` says.
- On an edit, if the `amount` and the `split` are the same as in the previous revision, every Share stays as it was. The leftover cent does not move. The backend picks a new random Member only when the amount or the Split changes.
- Two Splits are the same when they have the same `kind`, the same Members, and, for `exact` and `percent`, the same number for each Member. The order doesn't matter.

### The `account_id` rule

`account_id` is always the sender's own side. Only the owner picks their Account.

- **Record**: when `account_id` is missing, the sender's side uses their Default Account, or Untracked money if they have none. Income with no Account is an error. Another Member's side always goes to that Member's Untracked money.
- **Edit**: when `account_id` is missing and the person on that side is unchanged, their Account stays, even if it is now a Closed Account. When the person changed, the new side follows the record rule.
- `account_id` must be the sender's own Account and not Untracked money.
- When the sender is not on either side of the money, such as with `by:@ben`, an `account_id` gets `sender_has_no_side`. A Loan or Settlement where the sender is neither Member gets `403 not_permitted` instead.

### Response

`POST`, `GET`, and `PUT` return the same shape. The `ETag` is the revision number as a strong entity tag, with quotes, such as `ETag: "1"`.

```json
{
  "id": "…",
  "kind": "expense",
  "revision": 1,
  "group": { "id": "…", "name": "Flat 3B" },
  "recorded_by": { "id": "…", "name": "Ana" },
  "recorded_at": "2026-11-21T09:14:03Z",
  "happened_at": "2026-11-21T09:14:03Z",
  "happened_on": "2026-11-21",
  "amount": 3690,
  "category": { "id": "…", "name": "Groceries" },
  "payer": { "id": "…", "name": "Ana" },
  "merchant": "lidl",
  "note": null,
  "split": { "kind": "equal", "member_ids": ["…", "…", "…"] },
  "shares": [
    { "member": { "id": "…", "name": "Ana" }, "amount": 1230 },
    { "member": { "id": "…", "name": "Ben" }, "amount": 1230 },
    { "member": { "id": "…", "name": "Cara" }, "amount": 1230 }
  ],
  "my_account": { "id": "…", "name": "Cash", "is_untracked": false, "is_closed": false },
  "can_change": true,
  "deleted_at": null
}
```

- `split` is the form that was sent, so the Edit button can write the command again. `shares` holds the computed cents.
- `my_account` is the sender's own side, or `null` if they have none. Other Members' Accounts never appear. `is_closed` lets the bot write "Cash (closed)".
- `happened_on` is the Transaction date. Receipts show it as `20 Nov 2026`, with no time.
- A Loan has `lender` and `borrower`. A Settlement has `payer`, `payee`, and `balance`. A Transfer has `from_account` and `to_account`. An Income has `account`. Transfers and Income have no `group`.
- `recorded_by` is the Member who recorded revision 1. A Transfer or an Income has no Group, so it has no Member, and `recorded_by` is `null`. Only the owner may record one, so the owner is always the recorder.
- `can_change` tells the bot whether the sender may edit or delete it.

### `POST /v1/transactions`

Records a Transaction. Response `201`.

Writes `transaction_recorded` and `untracked_money_added` as the Notification rules say.

Errors: `404 not_found`: a `group_id`, `category_id`, or `account_id` the sender can't see, such as a Group they are not a current Member of, or another User's Account. `403 not_permitted`: a Loan or Settlement where the sender is neither Member. `422 validation_failed` with these field codes:

| Field code | When |
|---|---|
| `amount_not_positive` | The amount is zero or below. |
| `member_not_in_group` | A named Member is not a current Member of the Group. |
| `member_listed_twice` | A Split names a Member twice. |
| `split_does_not_add_up` | Exact Shares don't sum to the amount, or percentages don't sum to 100. |
| `category_not_in_group` | The Category belongs to another Group the sender is in. |
| `percent_invalid` | A percentage is zero or below, or has more than two decimal places. |
| `account_is_untracked` | `account_id` is Untracked money. |
| `sender_has_no_side` | The request has an `account_id`, but the sender is not on either side of the money, such as an Expense that another Member paid. The field is `account_id`. |
| `same_account` | A Transfer's two Accounts are the same. |
| `same_member` | A Loan or Settlement names one Member on both sides. |
| `no_account` | Income, and the sender has no Account yet. |
| `note_too_long` | The Note is over 200 characters. |
| `happened_at_in_future` | `happened_at` is more than 5 minutes after now. |

Also `409 account_closed` when `account_id`, `from_account_id`, or `to_account_id` names a Closed Account.

### `GET /v1/transactions/{transaction_id}`

Returns the current revision. A deleted Transaction comes back as it was before the delete, with `deleted_at` set. Its `revision` and the `ETag` also stay at the last revision before the delete.

Who may read it:

- A Loan, Expense, or Settlement: every current Member of its Group, Parties or not.
- A Transfer or an Income: only its owner.

Anyone else gets `404 not_found`, and a former Member too. The same rule decides who may see it in `PUT` and `DELETE`: a User who may not read it gets `404`, and a User who may read it but not change it gets `403 not_permitted`.

### `PUT /v1/transactions/{transaction_id}`

Replaces the whole Transaction as a new revision. Needs `If-Match`. The body is the same as for `POST` and must keep the same `kind` and the same `group_id`. Response `200`.

Writes `transaction_edited`, and `untracked_money_added` for a User who is new on that side of the money and whose side went to Untracked money. A User who was already there gets `transaction_edited`.

Errors: `403 not_permitted`. `409 transaction_deleted`, `account_closed`, `former_member_affected`. `412 revision_conflict`. `428 if_match_required`. `422 validation_failed` with the codes above, plus `kind_changed` and `group_changed`.

An edit can't move a Transaction to another Group. Any `group_id` other than the Transaction's own gets `group_changed` on the field `group_id`. This includes a Group that the sender can't see, so the answer never says whether that Group exists. This is the one exception to `404 not_found` for a Group named in a body.

`transaction_deleted` wins over `revision_conflict`, so a late edit learns that the Transaction was deleted, not that its revision is old.

`former_member_affected` means the edit would change a Former Member's Postings. An edit may change the Category, Merchant, Note, date, and Shares between current Members, as long as every Former Member's Postings stay exactly the same.

### `DELETE /v1/transactions/{transaction_id}`

Deletes it. Needs `If-Match`. Response `204`.

Writes `transaction_deleted`.

Errors: `403 not_permitted`. `409 transaction_deleted`, `former_member_affected`. `412 revision_conflict`. `428 if_match_required`.

`transaction_deleted` wins over `revision_conflict`, as for an edit.

There is no list of Transactions in the MVP. The export holds all of them.

## Statistics

Read-only, one endpoint per statistic and view. A Group endpoint is for current Members only. Anyone else gets `404 not_found`, under the later rule in [Who may record, edit, or delete a Transaction](https://github.com/potluck-labs/kitty/issues/22).

`from` and `to` are required on every endpoint that lists them, and a missing one gets `400 invalid_request`. The bot computes them, such as the first day of this month and the first day of the next. `from` is inclusive and `to` is exclusive, both as dates, compared against each Transaction's `happened_on` (ADR 0014). A month is `from` = the 1st and `to` = the 1st of the next month. The bot's current month is today's month in the time zone of whoever sent `/stats`. `to` before or equal to `from` gets `422 validation_failed` with `period_invalid`.

| Endpoint | Returns |
|---|---|
| `GET /v1/me/accounts` | Account balances, as in Accounts. The bot leaves out Closed Accounts at zero and marks the others closed. |
| `GET /v1/groups/{group_id}/balances` | `{lines: [{kind, debtor, creditor, amount}]}` for every pair in the Group. |
| `GET /v1/me/balances` | `{lines: [{kind, debtor, creditor, amount, group}]}`, the sender's lines with each Member. |
| `GET /v1/groups/{group_id}/category-totals?from=&to=` | `{from, to, total, rows: [{category, amount}]}` |
| `GET /v1/me/category-totals?from=&to=&group_id=` | `{from, to, total, rows: [{name, amount, category_ids}]}` |
| `GET /v1/groups/{group_id}/member-spending?from=&to=` | `{from, to, rows: [{member, paid, share}]}` |

- A balance line's `kind` is `shared` or `loan`. `amount` is always above zero, and `debtor` and `creditor` give the direction. Pairs that net to zero are left out, and an empty list means everyone is settled.
- Category rows have a nonzero amount and are sorted largest first. The backend returns every row, and the bot trims them.
- In the personal Category totals, Categories whose names match are one row, named after the Category with the largest amount. If two have the same amount, the row is named after the Category that was made first. With `group_id`, every row is one Category.

## Notifications

### `GET /v1/notifications?limit=50`

A Channel call. Leases up to `limit` Notifications (1 to 50, 50 when left out) for 5 minutes and returns them as a JSON array, each in the shape below. A Notification whose lease runs out comes back in a later pull.

Telegram lets a bot send about 20 messages each minute to one group chat, so 50 Notifications to one chat take about 2.5 minutes. When Telegram slows the bot down more, the bot renews the lease before it runs out.

```json
{
  "id": "…",
  "type": "transaction_edited",
  "recipient": { "kind": "user", "user_id": "…", "external_id": "<Telegram user id>" },
  "created_at": "2026-11-21T09:20:11Z",
  "data": { }
}
```

A Group recipient is `{kind: "group", group_id, external_chat_id}`.

### `POST /v1/notifications/lease-renewals`

A Channel call. Request: `{ids}`. Gives each Notification a new 5-minute lease from now. Response `200`: `{renewed: [id], lost: [id]}`. An id is in `lost` when its lease already ran out or it is acked, so the bot must not send it.

### `POST /v1/notifications/acks`

A Channel call, with no `Idempotency-Key`, because a second ack changes nothing.

Request: `{acks: [{id, result}]}`, where `result` is `delivered` or `unreachable`. Response `204`. The backend ignores an id that is already acked. An unreachable User gets no fallback.

### Who gets them

- A Placeholder Member or a Former Member never gets a Notification. The one exception is `member_removed`, which also goes to the removed User at the moment of removal.
- The actor never gets a Notification about their own action.
- **Group** below means: one Notification to the Group's linked chat. If the Group has no chat, one Notification to each User Member in their private chat instead.
- On one Transaction change, a User gets at most one Notification. `untracked_money_added` replaces `transaction_recorded` or `transaction_edited` for that User.
- On an edit, `untracked_money_added` goes only to a User who is new on that side of the money. A User who was already there gets `transaction_edited`.
- `transaction_recorded` is written only when `origin_chat_id` is missing or is not the Group's linked chat. People in the linked chat already see the receipt there.
- Being in the chat does not make someone a Member, and Kitty can't know who is in a Telegram chat. So a Party who is not in the linked chat sees no receipt and gets no `transaction_recorded`. This is accepted for the MVP. That Party still sees the change in `/balance` and in the export, and edits and deletes always notify them.

### Types

`data` holds a copy of everything the bot needs to write the message, so the bot needs no second call. A Transaction in `data` has the shape of `GET /v1/transactions/{transaction_id}` as the recipient would see it, so `my_account` and `can_change` are theirs.

| `type` | When | To | `data` |
|---|---|---|---|
| `transaction_recorded` | A new Transaction, by the rule above | Each Party except the recorder | `{transaction, my_share}` |
| `untracked_money_added` | A revision puts money in a User's Untracked money. An edit writes it only if the User is new on that side of the money. | That User | `{transaction, amount, direction: paid\|received, my_share}` |
| `transaction_edited` | An edit | The recorder of revision 1, the Parties of the previous revision, and the Parties of the new revision. So a Member whom the edit removes from the Split still learns about it. | `{previous, current, edited_by}` |
| `transaction_deleted` | A delete | The recorder of revision 1 and the Parties of the last revision | `{transaction, deleted_by}` |
| `member_joined` | A User joins | Group | `{group, member}` |
| `placeholder_claimed` | A Claim | Group | `{group, member}` |
| `group_renamed` | A Group rename | Group | `{group, old_name, new_name, renamed_by}` |
| `category_renamed` | A Category rename | Group | `{group, category, old_name, new_name, renamed_by}` |
| `chat_linked` | A link | Group | `{group, chat_title, linked_by}` |
| `chat_unlinked` | An unlink, or the end of a Group | Group, sent to the chat before the link goes. If the bot was removed from the chat, each User Member privately. | `{group, chat_title, unlinked_by, reason}`. `unlinked_by` is `null` when the bot was removed. `reason` is `last_member_left` when the last User left and the Group ended, and `null` otherwise. |
| `member_erased` | Erasure | Group | `{group, member, name_kept, new_owner}`. Without `keep_name`, `member.name` is the new name, such as "Former member 1", and `data` never holds the old name. With `keep_name: true`, `member.name` is the name the User chose to keep, and `name_kept` is `true`. `new_owner` is the new Group owner if the erased User was Group owner, and `null` otherwise. |
| `member_left` | A User leaves | Group | `{group, member, new_owner}`. `new_owner` is the new Group owner if the leaver was Group owner, and `null` otherwise. |
| `member_removed` | The Group owner removes a User Member | Group, and the removed User | `{group, member, placeholder, removed_by}` |
| `owner_changed` | The Group owner hands the role on | Group | `{group, old_owner, new_owner}` |
| `inactivity_warning` | 18 months with no activity | That User | `{erasure_on}`, a date |

`my_share` is the recipient's Share in cents, or `null` if they have none. Adding or deleting a Category, Account changes (closing and reopening too), and Placeholder Member changes write no Notification. Neither does rotating the Invite code or a Claim code expiring.

When the Group owner leaves or is erased, the new Group owner rides inside `member_left` or `member_erased`, so each change still writes one Notification.

## Worked examples

Ana, Ben, and Cara are Users in Flat 3B, which is linked to its Telegram chat. Ana's Accounts are Bank, her Default Account, and Cash.

**Recording in the Group's chat**

1. Ana sends `/expense 36.90 groceries at:lidl` in the Flat 3B chat.
2. The bot calls `GET /v1/chats/<chat>` and gets Flat 3B, then calls `GET /v1/me/directory` and resolves "groceries".
3. The bot sends `POST /v1/transactions` with `kind: expense`, `payer_member_id: <Ana>`, no `account_id`, an equal Split of all three, and `origin_chat_id: <Flat 3B chat>`.
4. The backend pays from Bank and returns revision 1 with `my_account: Bank`.
5. `origin_chat_id` is the linked chat, so the backend writes no Notification. Ben and Cara see the receipt in the chat.

**Recording someone else's payment in a private chat**

1. In her private chat, Ana sends `/expense 30 eating-out by:@ben split:@ana,@ben`.
2. The bot finds Flat 3B as the one Group with Ben in it, and sends `payer_member_id: <Ben>` with an `origin_chat_id` that is Ana's private chat.
3. Ben's side goes to his Untracked money. Ana has no side as Payer, so `my_account` is `null`.
4. The backend writes `untracked_money_added` to Ben with `amount: 3000`, `direction: paid`, and `my_share: 1500`. Ben gets one message, not two.
5. If Cara had a Share too, she would get `transaction_recorded`, because the Expense was not recorded in the Group's chat.

**Ben picks his Account**

1. Ben taps Pick an Account and chooses Cash. The bot sends `PUT /v1/transactions/<id>` with `If-Match: "1"`, `Idempotency-Key: tg:cb:<callback_query_id>`, the same fields, and `account_id: <Ben's Cash>`.
2. Revision 2 pays from Ben's Cash. The amount and the Split are the same, so every Share stays as it was. Ana recorded revision 1, so she gets `transaction_edited`.

**A stale edit**

1. Ana tapped Edit before Ben's change, and now replies with a corrected amount. The bot sends `PUT` with `If-Match: "1"`.
2. The backend returns `412 revision_conflict` with `current_revision: 2`. The bot tells Ana and shows the current Transaction.

**Someone with no rights taps Edit**

1. Cara is in Flat 3B, but she has no Posting on the eating-out Expense and didn't record it. She taps Edit.
2. The bot calls `GET /v1/transactions/<id>`, sees `can_change: false`, and shows a popup only Cara sees.

**Joining from a chat**

1. In a new chat titled "🏠🏠", Ana sends `/start@kitty_bot`. The bot calls `GET /v1/chats/<chat>` and gets `404 chat_not_linked`.
2. The bot sends `POST /v1/groups` with `{chat: {chat_id, title: "🏠🏠"}}`. The Group is named "Group chat", with `name_from_fallback: true`, so the bot asks for a rename.
3. Ana adds her brother, who isn't on Telegram, as a Placeholder Member: `POST /v1/groups/<id>/members` with `{name: "Ben"}`.
4. The bot calls `GET /v1/groups/<id>/invite-code` and posts the Join button.
5. Ben Novak taps it. The bot sends `POST /v1/memberships` with `first_name: "Ben"` and `last_initial: "N"`. The Group already has a Member named Ben, so he becomes "Ben N.".
6. The backend writes `member_joined` to the Group, which goes to the chat.

**Leaving a Group with an open balance**

1. Cara sends `/group leave` in the Flat 3B chat and taps the confirm button. The bot sends `DELETE /v1/memberships/<Flat 3B>`.
2. The backend returns `409 open_balances` with the line `{kind: shared, debtor: Cara, creditor: Ben, amount: 1200}`. The bot lists it and points to `/settle`.
3. Cara records the Settlement and leaves. The backend returns `204` and writes `member_left` with `new_owner: null`, because Ana is the Group owner.

**Recording with a date**

1. Ana's `time_zone` in the directory is `Europe/Berlin`. She sends `/expense 12 groceries on:18.11 18:30`.
2. The bot sends `happened_at: 2026-11-18T17:30:00Z`, which is 18:30 in Berlin.
3. The backend stores `happened_on: 2026-11-18` from Ana's zone and returns it. The receipt shows 18 Nov 2026.

**Delivering Notifications**

1. The bot calls `GET /v1/notifications?limit=50` and gets three.
2. It sends two. The third is to a User who never opened a private chat with the bot, so Telegram refuses it.
3. The bot sends `POST /v1/notifications/acks` with two `delivered` and one `unreachable`.
