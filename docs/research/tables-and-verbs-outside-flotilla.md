# What publishing tables and verbs from outside flotilla takes

Research for porthole#204, under the map porthole#202. Read on 2026-12-10.

Sources, all read-only:

- flotilla `origin/main` at `bdc0bfc31`
- rigging `origin/main` at `c68e220`
- binnacle `origin/main` at `6819ec0`
- porthole `origin/main` at `eee1144`
- issues flotilla#4182, #4217, #4267, #4215 and binnacle#435

## Answer

- **The client side is done and generic.** rigging-verbs and binnacle-described take any server that serves the
  wire. binnacle#435 is now built (binnacle PR #448, `922f545`, merged 2026-12-09). The survey's "not built" is out
  of date.
- **The producer side splits in three.**
  - Verb declarations, the derive, the registry, the load check and the invoke loop are generic in shape. They are
    tied to flotilla by a few types: the closed `Kind` enum, `Address`, `CommandCaller` and the `Row` alias.
  - The HTTP verb route is thin. Only its caller extractor is flotilla's.
  - Table serving is the large part, and it is flotilla's storage. There is no small producer for tables anywhere.
- **What porthole would need first:** a producer crate in rigging that takes open kinds and a caller type the
  consumer picks, plus a small in-memory table server. porthole has no rigging dependency today.
- **The 202 path needs more than #4217 says.** flotilla's `GET /v1/commands/{id}` serves daemon command records, not
  verb outcomes. binnacle already expects it to answer an `Invoked`. For a non-flotilla service, the follow-up path
  `/v1/commands/{id}` is flotilla's command API, which such a service does not have.

## What is generic today

| Piece | Where | Notes |
|---|---|---|
| Verb wire types | rigging `crates/rigging-verbs/src/wire.rs` (`1f66285`, rigging#77) | `Invocation`, `Invoked`, `Outcome`, `Status`, `Accepted`. No I/O; builds for wasm. |
| Catalogue from `verbs` and `verbs_params` rows | rigging `crates/rigging-verbs/src/catalogue.rs` | Kinds are plain strings (`subject: String`, `verbs_for(&str)`). |
| `when` reader | rigging `crates/rigging-verbs/src/legacy.rs` | Reads today's `.status.phase != Landed` form into rigging-condition. To be removed by flotilla#4215. |
| HTTP wire rules | rigging `crates/rigging-http-wire` | `Encoding`, `Wire<T, LIMIT>`, JSON/CBOR, sequences. flotilla's verb route already uses them. |
| Listeners and caller identity | rigging `crates/rigging-http-serve` | Unix socket and loopback TCP with a token. Routes get `Extension<Caller<C>>`, where `C` is the consumer's own identity type. |
| Table client | binnacle `crates/binnacle-described` | Needs `GET /tables` and `GET /tables/{t}/rows`. Host does transport through `HostRequest`. |
| Verbs in the table client | binnacle `crates/binnacle-described/src/verbs.rs`, `src/source.rs` (`922f545`) | Watches `verbs` and `verbs_params`, matches rows by subject kind, sends `HostRequest::InvokeVerb`, handles `200` and `202`, follows with `HostRequest::FollowCommand`. |

binnacle-described reads a row's kind from the schema's subject, or else from the last segment of its address
(`address_kind` in `crates/binnacle-described/src/message.rs:113`). Any `kind:value` address works, so a porthole
`surface:<id>` would be read without change.

## The producer side, piece by piece

### `VerbDeclaration`, `Verb`, `Param`, `VerbEffect`, `ParamType`

flotilla `crates/flotilla-verbs/src/declaration.rs` (last change `805b27ea5`).

- **Moves almost as is.** These are plain data plus a trait. The crate is "light by rule": it reaches no storage and
  no daemon (`crates/flotilla-verbs/Cargo.toml`).
- **Flotilla assumption: `Kind`.** `subject: Kind`, `result: Option<Kind>` and `ParamType::Subject(Kind)` use
  `flotilla_address::Kind` (`crates/flotilla-address/src/kind.rs`). It is a closed enum of 20 flotilla kinds
  (`project`, `convoy`, `vessel`, `cr` and so on). It also holds flotilla's address grammar (`may_follow`). A porthole
  kind such as `surface` or `window` cannot be named.
- **Fix:** an open kind in rigging, such as `&'static str` or a kind type the consumer supplies. The wire and
  rigging-verbs already use strings.

### `#[derive(Verb)]`

flotilla `crates/flotilla-schema-derive/src/verb.rs`.

- **Moves with small changes.** It emits `::flotilla_verbs::…` paths and maps `subject = "convoy"` to a `Kind` variant
  name. It would need its own proc-macro crate in rigging, emitting the rigging crate's paths and an open kind.
- It lives in flotilla-schema-derive beside `Stored` and `Describe`, so it does not move on its own today.

### `NativeVerb`, `Handler`, `Call`, `Failure`, `Subject`

flotilla `crates/flotilla-verbs/src/native.rs`.

- **The shape is generic.** A verb takes typed params and its subjects, and answers `Ok(result)`, `Refused` or
  `Failed`.
- **Flotilla types in it:**
  - `Call::caller: &CommandCaller` from flotilla-protocol (`crates/flotilla-protocol/src/lib.rs:112`). It holds
    flotilla's principal, crew and host.
  - `Subject::address: flotilla_address::Address`.
  - `Subject::row: flotilla_protocol::table::Row`, which is only `BTreeMap<String, Value>`.
- **Fix:** make the caller a type parameter, the way rigging-http-serve's `Caller<C>` is. Use an address string, or an
  address type in rigging.

### `VerbRegistry`, `Presentation`, `SubjectTable`

flotilla `crates/flotilla-verbs/src/registry.rs`, `src/subject.rs` and the flotilla-presentation crate.

- **`VerbRegistry` moves as is** once kinds are open. It only collects handlers, presentation entries and subject
  tables, and refuses duplicates.
- **Presentation** (`verbs/<kind>.yaml`, baked by a build script) has light dependencies (flotilla-cbor, schemars,
  serde). It could move as is.
- **`SubjectTable` is tied to flotilla storage.**
  - `address: fn(&Value) -> Option<Address>` reads a resource document.
  - `described: &'static [Described]` comes from flotilla-schema.
  - It was built so the daemon names no kind (#4355, `ff7a3890b`). A non-flotilla service needs only "the table
    serving kind K, and a row's address".

### The catalog and its load check

flotilla `crates/flotilla-daemon/src/server/verbs/catalog.rs` (`805b27ea5`) and `when.rs`.

- **The checks are generic and worth sharing.**
  - `when` and `confirm` must name columns of the subject table.
  - A destructive verb needs a confirm.
  - `picks: set` needs a set verb.
  - There is one default per kind.
  - Defaults must parse.
  - A broken verb is listed with its reason, never dropped.
- **Flotilla parts:**
  - `Subjects::table` returns a `flotilla_schema::Table`.
  - `when` is parsed with flotilla-address's `Template` grammar (`when.rs`). rigging-verbs already has a reader for
    the same form over rigging-condition (`legacy.rs`), so producer and client could share one.
  - The `verbs` and `verbs_params` table descriptions (`Catalog::description`) are built with flotilla-schema's
    `Layout`. `source` is always `"builtin"`.
- **Fix:** move the catalog into rigging next to rigging-verbs. Write the two table schemas as fixed data rather than
  through `Layout`.

### Invocation: `server/verbs/invoke.rs`

flotilla `crates/flotilla-daemon/src/server/verbs/invoke.rs` (`691b0dfdf`).

- **Generic logic:**
  - Request limits: an invocation id is required and at most 256 bytes; at most 1024 subjects.
  - `picks` rules.
  - Per-subject checks in order: exists, policy, `when`.
  - `set` versus `each`.
  - Param checks against the declaration.
  - The `verb.invocation` span as the intent record (#4197).
- **Flotilla parts:**
  - `CommandCaller`.
  - The `namespace` string (flotilla's provisioning namespace).
  - `flotilla_address::Address` parsing and kind checks.
  - `Policy` is `fn(&CommandCaller, &Entry, &Address)`.
- Runs are sequential, with no cap and no deadline. #4217 is open.

### The route: `POST /verbs/{name}`

flotilla `crates/flotilla-daemon/src/server/http/verb_api.rs` (`9fb83e64c`).

- **31 lines, already on axum and rigging-http-wire.** It answers 200, 400, 404 or 409.
- **Flotilla part:** the `UserCommandCaller` extractor (`crates/flotilla-daemon/src/server/http/auth.rs:129`). It
  resolves the caller through the daemon's provisioning namespace, socket peer, crew and Tender host. Any caller not
  acting as the user is refused before the body is read.
- **Fix:** a rigging route that takes `Caller<C>` from rigging-http-serve and a consumer-supplied resolver.

### Caller policy (flotilla#4182 ruling 6)

- **Not decided per caller in flotilla either.** Two layers stand in today:
  - The route admits only callers acting as the user (`UserCommandCaller`).
  - The per-subject policy is `allow_all` (`invoke.rs`).
- A shared producer can only offer the hook: a policy function over the consumer's caller type, the verb and the
  subject. Rules for porthole callers belong to the GUI crews map (porthole#163), not here.

### Table describe and serving

- **The wire is small.** `flotilla_protocol::table::Message` (`crates/flotilla-protocol/src/table.rs`, about 3 KB)
  has these messages: `table`, `rows`, `synced`, `upsert`, `delete`, `progress`, `resync`, `count`, `values`. It is
  ADR 0067 vocabulary. rigging has no copy.
- **The description is big and storage-bound.** `Describe` and `Layout` are in flotilla-schema
  (`crates/flotilla-schema/src/describe.rs`, `layout.rs`). That crate is the backend-neutral *storage* schema. It
  includes `Stored`, codecs, history and records. It depends on flotilla-address, flotilla-cbor and rigging-condition.
  `Layout::subject` takes a `flotilla_address::Kind` (`layout.rs:228`).
- **Serving is flotilla's store.**
  - `crates/flotilla-daemon/src/server/tables.rs` is about 80 KB, plus `tables/` (decided, filter, position, query).
  - It reads the sqlite stream service, resource reads, memory tables and query feeds.
  - The HTTP adapter `crates/flotilla-daemon/src/server/http/table_api.rs` (203 lines) is thin, but sits on that
    `TableSource`.
- **What a non-flotilla publisher must emit:** `GET /tables`, and `GET /tables/{t}/rows` streaming the messages above.
  The first message is a Frictionless schema with roles, keys, subject and facets. It must also honour flotilla's
  conventions: `namespace`, `where` and `scope` in rigging-condition (the client filters again), ADR 0066 addresses,
  and a `progress` heartbeat at least every 15 s (`PROGRESS` in `tables.rs`).
- **Nothing reusable exists for a small in-memory publisher.** The nearest is binnacle's test fake in
  `crates/binnacle-described/tests/verbs.rs`.
- **Fix:** a rigging crate with the table message types, a schema builder that has open kinds and no storage, and an
  in-memory table that serves snapshot plus watch. Moving flotilla-schema's `Describe` is not needed for this, and it
  would bring storage with it.

## What binnacle-described still lacks for verbs

binnacle#435 is closed as completed (PR #448, `922f545`). The C and wasm surfaces followed in #450 (`6819ec0`). What
is left is a mismatch with servers, not missing client code:

- **The follow-up contract is assumed, not served.**
  - binnacle follows a `202` with `GET /v1/commands/{id}`, hard-coded in `CommandRequest::path` in
    `crates/binnacle-described/src/scope.rs:115`.
  - It reads the answer as it reads an invoke answer: `200` with an `Invoked` (`source.rs:797`).
  - It asks again while any subject is still waiting. The host paces these reads.
  - This is tested only against scripted answers. No server answers this way yet.
- **Kinds come from the server.** A verb shows on a row only if the `verbs` table's `subject` equals the row's kind
  string. Nothing more is needed for porthole kinds.

## What the 202 path needs (flotilla#4217)

The owner's ruling on flotilla#4217 (2026-11-01):

- Subjects run under a fixed concurrency cap, with a response deadline.
- Past the deadline the route answers `202 {"invocation", "command"}`.
- Outcomes are read from `/v1/commands/{id}` "in the same shape".
- A timeout never answers `failed`.

What building it needs, from the code:

- **In `invoke.rs`:** replace the sequential loop in `Verbs::run` with capped concurrent runs. Race them against a
  deadline. On expiry, hand the still-running futures to something that outlives the request.
- **A run record that `/v1/commands/{id}` can serve.** This is the gap #4217 does not spell out.
  - Today `GET /v1/commands/{id}` (`crates/flotilla-daemon/src/server/http/commands.rs:293`) answers a
    `CommandState` for records made by `execute`. That is steps plus a `CommandValue` outcome, not an `Invoked`.
  - Records are owned by crew (`Commands::record`). Ids are UUIDs.
  - A verb run needs a new record kind whose answer is the `Invoked` binnacle expects, under the same owner rule.
- **rigging-verbs** already has `Accepted`. Its doc names `/v1/commands/{id}`.

For a publisher other than flotilla, the path is the problem. `/v1/commands` is flotilla's command API. porthole
would have to serve `/v1/commands/{id}` only for verb runs, or the follow-up URL would have to change.

## A sketch of the move into rigging

Not a design, just the cut the code suggests:

1. **rigging-verbs** gains the producer half, or a sibling crate does:
   - declarations with open kinds;
   - the derive;
   - `NativeVerb<C>` with the caller type `C`;
   - the registry;
   - presentation;
   - the catalog and its load check;
   - the invoke loop with a policy hook;
   - the two table schemas.
2. **A route** on rigging-http-wire, with `Caller<C>` from rigging-http-serve, and the 202 path with a run record.
3. **A small table producer:** the message types, a storage-free schema builder and an in-memory table with watch.
4. flotilla then uses these. Its `Kind`, `CommandCaller`, `SubjectTable` and store-backed `TableSource` become the
   consumer's side.

porthole today has axum 0.8 (the same as rigging-http-serve) and no rigging dependency (`Cargo.toml`).

## Open questions for later tickets

- Should the 202 follow-up live under a verb path (for example `/verbs/runs/{id}`) instead of `/v1/commands/{id}`, so
  a service without flotilla's command API can serve it? This changes binnacle's `CommandRequest::path` and
  rigging-verbs' doc. flotilla#4217 should settle it before it is built.
- Where does the ADR 0066 address grammar live for non-flotilla kinds? Today it is flotilla-address's closed `Kind`
  with `may_follow`. The clients only split on `/` and `:`.
- Does a table producer in rigging copy `flotilla_protocol::table::Message`, or does flotilla move it? binnacle has its
  own decoder in `crates/binnacle-described/src/message.rs`.
