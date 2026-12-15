# 0008. A session timeline can be filtered by role

Status: proposed, 2026-12-15 (contract v0.2.4)

## Context

`GET /v1/sessions/{key}/events` returns every event of a session, whatever its role. A client that shows the
conversation (the Hub's Work overview) reads only `user` and `assistant` events and throws the rest away.
Measured on the live store, about 90 % of the bytes that such a client downloads are `tool_call` (50 %) and
`tool_result` (40 %) events. Filtering on the client cannot fix it: `limit` counts every event, so a page of 100
events of a tool-heavy session may hold three messages, and a client that wants twenty has to page through the
whole session.

## Decision

The endpoint gains one optional query parameter, `role`: a comma-separated list of event roles, for example
`user,assistant`. Only events whose role is in the list are returned.

- It is applied before `limit`. `limit` counts matching events, and the ordering rules do not change: with neither
  `since` nor `around`, the newest `limit` matching events in time order; with `since`, the oldest `limit` matching
  events; with `around`, a window centred on that time among the matching events. `since` and `until` bound the
  window as before.
- It is validated by shape only, so that adding a role to the vocabulary (`envelope/event.go`) needs no change in a
  store. The list is split on `,`. Empty items are ignored (`user,` is `user`) and a role listed twice counts once.
  What is left must be 1 to 8 different roles, each 1 to 32 characters of `a-z` and `_`. Nothing is trimmed and
  nothing is lower-cased: `User` and `user assistant` are refused. An empty value is the same as no parameter.
- Anything else is a 400 in the usual problem format: a role of another shape, more than eight different roles, a
  list with no role at all (`,`), and `role` given more than once (the value of the second would otherwise be
  dropped without a word, and a missing role means missing events).
- A role of a valid shape that no event carries is not an error. It matches nothing, so `role=nope` returns an
  empty list. That keeps a client working when it asks for a role that a newer collector will send later.
- No other endpoint changes. `/v1/search` already takes `role`, one value, and `/v1/sessions` takes none.

| `role` | Result |
|---|---|
| (absent), `role=` | every role, as before |
| `user,assistant` | user and assistant events only |
| `assistant,user,assistant` | the same: a duplicate counts once |
| `user,` | `user` |
| `tool_call,tool_result` | tool events only |
| `nope` | `{"events":[]}` |
| `,` | 400: no role |
| `User`, `user assistant`, `user;drop`, `user-x` | 400: not `a-z` and `_` |
| nine different roles | 400: more than eight |
| a role of 33 characters | 400: longer than 32 |
| `role=user&role=assistant` | 400: given twice |

## Consequences

Backward compatible. A store older than v0.2.4 ignores `role`, exactly as it ignores any query parameter it does
not know (it never rejected one), and returns every role. A client that needs only some roles must therefore keep
checking `role` on every event it gets, and treat a response that holds other roles as coming from an older store
(it is still correct, only larger). A client that sends `role` to a newer store and reads a short or empty list has
not lost anything: the store counted `limit` over matching events.

The contract fixes only the meaning. How a store finds the matching events quickly (an index, a plan) is its own
business.
