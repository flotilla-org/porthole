# Can xa11y supply porthole's element access?

Research for porthole#205 (map: porthole#202). Recorded 2026-12-10.

Sources were read at these commits:

- xa11y `247ad66` (v0.16.3), https://github.com/xa11y/xa11y. Docs are the
  source of https://xa11y.dev, under `docs/site/src/content/docs/`.
- Peekaboo `965f29a`, https://github.com/openclaw/Peekaboo.
- cua `fbd4ce5`, https://github.com/trycua/cua, `libs/cua-driver`.

No xa11y code was built or run. Every claim below comes from source, docs or
the GitHub and crates.io APIs. Claims not confirmed that way are marked
**UNVERIFIED**.

## Answer

- **Yes, as the element source on all three platforms.** xa11y reads AX, UIA
  (plus an explicit MSAA/IA2 source) and AT-SPI2 through one Rust API. It is
  MIT, published on crates.io, active, and its API is synchronous Rust that a
  porthole adapter can call directly.
- **Porthole still owns the parts above it:** element refs for agents, the
  window pairing on KWin, the message shape on the accessibility track, and
  input. xa11y gives typed identity and staleness, not wire refs.
- **Two gaps need porthole-side work:** Chromium/Electron on Linux needs a
  launch flag, and on Wayland AT-SPI bounds are not screen coordinates.
- **Two build facts need a check before adoption:** xa11y needs Rust 1.88
  (porthole declares 1.85), and its Linux crate's zbus features must coexist
  with porthole's tokio zbus.

## What xa11y is

- A Rust workspace: `xa11y-core`, `xa11y-macos`, `xa11y-windows`,
  `xa11y-linux`, and the facade crate `xa11y`. Python (PyO3) and Node (napi-rs)
  bindings sit on top. (`Cargo.toml`)
- The facade picks the backend by `cfg(target_os)`. The `xa11y` crate's
  default `cli` feature adds the CLI and a stdio MCP server
  (`xa11y/Cargo.toml`, `xa11y/src/mcp/`).
- Surfaces: `App` (attach by name, pid or predicate), `Element` (live handle),
  `Locator` (CSS-like selector, re-resolves every call), `Subscription`
  (event stream), bounded `capture`, screenshots with annotation, and a
  separate `input_sim` facade.
  (`docs/.../explanation/how-it-works.mdx`)
- Design tenets that matter for porthole (`AGENTS.md`):
  - No silent fallbacks. An action fails rather than tries another route.
  - Element actions use the accessibility API only, never simulated input.
  - Errors carry a structured `Diagnosis`, including whether an action was
    delivered.

## Backend coverage and fidelity

The generated capability table is in
`docs/.../reference/platform-details.mdx` (source:
`xa11y-core/src/capabilities.rs`). It marks each feature Supported, Partial or
Unsupported per backend, and names the platform call behind each. Highlights:

### macOS (AXUIElement)

- Tree, actions, events (`AXObserver`), relations, text and tables.
- Reads each child's attributes in one `AXUIElementCopyMultipleAttributeValues`
  call (`xa11y-core/src/capture.rs` module docs).
- A 2 s AX messaging timeout per element (`AX_MESSAGING_TIMEOUT_SECS`,
  `xa11y-macos/src/ax.rs`).
- Every CF/AX FFI call goes through Objective-C `@try/@catch` wrappers, because
  an AX value can throw through FFI and abort the process (`AGENTS.md`,
  `xa11y-macos/src/exception_safe.m`). Porthole's own `ax.rs` does not do this.
- No window maximised state (AX has none). No word-boundary text API.
- Needs the Accessibility TCC grant on the reading process, and Screen
  Recording on macOS 26+ to see window content (README).

### Windows (UI Automation, plus MSAA/IA2)

- UIA is the default. It fetches child properties in one `FindAllBuildCache`
  request (`capture.rs` docs).
- For `ControlType.Custom` it reads `LegacyIAccessible.Role` to recover the
  MSAA role (quirks page).
- An explicit IA2 source can be chosen (`backend="ia2"`,
  `XA11Y_ACCESSIBILITY_SOURCE`). It adds hypertext and richer relations, but
  has no events and no window verbs (capability table;
  `xa11y-windows/src/ia2/mod.rs`).
- Gaps: no window-activated event; no fullscreen state; no reverse relations
  (UIA has none).
- COM: it takes an MTA usage cookie (`CoIncrementMTAUsage`), so calls work
  from any thread, including tokio workers (`xa11y-windows/src/uia.rs`,
  `ensure_mta_usage`).

### Linux (AT-SPI2 over D-Bus)

- Pure Rust over `zbus` 5; no libatspi or Python
  (`xa11y-linux/Cargo.toml`).
- Uses `Collection.GetMatches` for queries and builds children in parallel
  (`xa11y-linux/src/atspi/collection.rs`; `capture.rs` docs).
- 5 s method timeout (`ATSPI_METHOD_TIMEOUT`, `xa11y-linux/src/atspi.rs`).
- Works on X11 and Wayland. AT-SPI itself has no display-server dependency.
  Window management is X11 (EWMH) or Sway only. On KDE Plasma and GNOME,
  native window verbs report Unsupported.
  (`platform-details.mdx`, "Linux: X11 vs Wayland")
- On Wayland, AT-SPI bounds are not screen coordinates. xa11y refuses
  element-targeted pointer input there and reports no element `center`.
  GTK 4 bounds are `None` under Wayland. (`platform-details.mdx`)
- No menu opened/closed events.
- **UNVERIFIED:** nothing in xa11y is tested on KWin. Its CI and Wayland window
  backend target Sway. Qt apps' bounds under KWin Wayland are not documented.

### Fidelity safeguards

- Bidi control characters are stripped from `name`, `value` and
  `description`. The raw platform string stays in `element.raw`
  (`how-it-works.mdx`).
- `raw` keeps platform data such as `uia_framework_id`, `automation_id` and
  `uia_activation_patterns` (`platform-details.mdx`).
- The quirks page catalogues per-toolkit behaviour (Qt, GTK, WinForms, WPF,
  egui, AccessKit, WebKitGTK, Chromium)
  (`docs/.../explanation/accessibility-quirks.mdx`).

## Locator and stale-handle model

- **Locator** holds a selector and re-resolves on every call. Actions on it
  auto-wait for visible and enabled. Selectors support role, attribute
  matches (`=`, `^=`, `*=`), child and descendant combinators, `:nth`, unions,
  and `stable_id` as an attribute (`reference/selectors.mdx`,
  `reference/locator.mdx`).
- **Element** is a captured handle. Its actions do not re-resolve. Each action
  first runs `revalidate`, which proves the node exists, its process is the
  same instance, and its role is unchanged (`xa11y-core/src/element.rs`).
- A failure is `Error::ElementStale` with a typed `StaleReason`: `removed`,
  `process_exited`, `process_restarted`, `identity_changed`, `evicted`
  (`xa11y-core/src/error.rs`).
- **NodeIdentity** says whether two elements are the same node
  (`xa11y-core/src/identity.rs`):
  - process key: pid plus creation time (Windows), pid (macOS), D-Bus unique
    name (Linux);
  - native key: UIA `RuntimeId`, `AXUIElementRef` compared with `CFEqual`,
    AT-SPI object path.
  - It is not serialisable and not stable across restarts. Platforms reuse
    native keys, which is why each action revalidates.
- **stable_id** is a string for correlating across snapshots
  (`element.rs`): `AXIdentifier` on macOS, the HWND or `AutomationId` on
  Windows, the D-Bus object path on Linux. Not every element has one.
- Handles live in a bounded table of 65,536 entries per provider. Older ones
  are evicted, giving `evicted` (`xa11y-core/src/handle_cache.rs`).
- **What porthole must add:** agent-facing refs. xa11y's MCP has none; agents
  pass selectors, and `action` refuses an ambiguous selector
  (`docs/.../guides/mcp.mdx`). Porthole would keep its own ref table mapping
  refs to `Element`s, and use `ElementStale` to answer a stale ref.

## Electron, Chromium and web content

- **macOS:** Chromium builds the web tree lazily. Before that the window holds
  an empty `AXWebArea`. `App::enable_web_accessibility` sets
  `AXManualAccessibility` on the app element and waits for content. It never
  sets `AXEnhancedUserInterface`. The attribute stays set. It is not called
  implicitly. (`platform-details.mdx`, "macOS Electron and Chromium apps";
  quirks page)
- **Windows:** no switch is needed. Chromium builds the tree when a UIA client
  connects. IA2 needs `--force-renderer-accessibility=complete` at launch.
  The IA2 fixture is verified against Chrome 156; Firefox and older Chromium
  are not. (`platform-details.mdx`)
- **Linux:** Chromium and Electron expose only an `application → frame`
  skeleton unless launched with `--force-renderer-accessibility`. Without a
  settings daemon they also need `ACCESSIBILITY_ENABLED=1`. Firefox needs
  `MOZ_ACCESSIBILITY_ATK2=1`. Measured on Ubuntu 24.04 + GNOME 46: VS Code 1 →
  140 nodes, Chrome 1 → 210. (quirks page)
- **Linux text input:** Chromium exposes no `EditableText` anywhere, so there
  is no accessibility route to set a Chromium/Electron field's value. Only
  keyboard synthesis works. (quirks page)
- Chromium leaves `AXTitle` empty on text leaves; xa11y names them from
  `AXValue` (quirks page).
- xa11y has no CDP or DOM route. Web content is reached only through the
  platform accessibility tree.

Porthole consequence: on KWin, porthole's launcher must add the flags when it
starts a Chromium or Electron app. Apps it did not launch stay skeletal.

## Speed on large trees

- Documented benchmarks are Windows/Qt only, with a small fixture
  (`design/windows-automation-performance.md`,
  `design/shared-query-performance.md`). Examples after the latest changes:
  attach by pid 4 ms, shallow tree 7 ms, capture 32 nodes 27 ms, count buttons
  40 ms, descendant selector 86 ms, press to visible dialog control 287 ms.
- A synthetic 10k-node selector bench exists (`cargo bench -p xa11y-core
  --bench selector_scan`). A limited union read 2 children instead of 10,101.
  It runs against a mock, not a real app.
- Captures are bounded: 2,000 nodes by default, plus depth, text and time
  budgets, and cancellation. Each cut is reported (`DEFAULT_MAX_NODES`,
  `xa11y-core/src/capture.rs`).
- A capture is not atomic. Each node is read at some instant in the capture
  window; vanished nodes are counted. (`capture.rs`)
- **UNVERIFIED:** no measurement on a large real tree (VS Code, a big web
  page, Office) on any platform. A porthole spike should time a full capture
  of VS Code on each OS.

## Licence, maintenance, release health

- **Licence:** MIT (`LICENSE`, copyright Stephen Crowe). Dependencies are
  limited to permissive licences, enforced by `cargo-deny` (`deny.toml`,
  README).
- **Releases:** 32 GitHub releases. The library went v0.3.0 (2026-03-28) to
  v0.16.3 (2026-12-10). The last four months saw 0.14.0, 0.15.0–0.15.4 and
  0.16.0–0.16.3. Crates publish in lockstep, pinned with `=` so mismatched
  versions fail to build (`Cargo.toml`, `release.toml`).
- **crates.io:** `xa11y` 0.16.3, about 23.7k downloads in total, 18.4k recent
  (crates.io API, 2026-12-10).
- **Activity:** over 300 commits since mid-September 2026; last commit
  2026-12-10.
- **Contributors (GitHub API):** `crowecawcaw` 471 commits, then bots
  (dependabot 131, github-actions 79), `claude` 72, `chinmayajha` 15, and five
  others with 1–6 each. **This is a single-maintainer project.**
- **Issues:** 202 issues filed, all closed; 0 open issues or PRs. 26 of the
  202 were opened by someone other than the maintainer (GitHub search API).
- 99 stars, 13 forks. Pre-1.0: the API still breaks between minor versions.
- Known downstream users: `strands-xa11y`, `agent-desktop` (README).

## Running inside porthole's adapters

- **API shape:** synchronous Rust. `Provider` is `Send + Sync`
  (`xa11y-core/src/provider.rs`). Porthole's adapters are tokio-based, so
  calls belong on `spawn_blocking` or a dedicated thread.
- **Session:** xa11y reads from the process it runs in, which must be in the
  logged-in GUI session. Porthole already runs there: a `gui/<uid>`
  LaunchAgent on macOS (`docs/development.md`), Session 1 on Windows
  (`docs/2026-09-07-windows-117-evidence.md`). Screenshots fail in Session 0
  or a disconnected RDP session (quirks page).
- **macOS permissions:** xa11y in-process uses porthole's own TCC grants.
  Porthole already asks for Accessibility (`porthole-adapter-macos/src/permissions.rs`).
  Without the grant, AX returns an empty tree, not an error (quirks page).
- **Linux:** needs the AT-SPI bus up and `org.a11y.Status.IsEnabled` true.
  Nothing to grant. Plasma's own launchers normally run the bus
  (**UNVERIFIED** for porthole's KWin sessions).
- **Toolchain:** xa11y declares `rust-version = "1.88"`. Porthole declares
  `1.85` (`Cargo.toml`). Porthole's MSRV must rise.
- **Dependencies:**
  - `xa11y-windows` uses `windows` 0.101. Porthole uses 0.62. Both would
    compile; build time and binary size grow.
  - `xa11y-linux` uses `zbus` 5 with `async-io` and `blocking-api`. Porthole
    uses `zbus` with `tokio`. Features unify into one zbus build.
    **UNVERIFIED** whether xa11y's blocking calls still work with zbus's
    `tokio` feature on; a build-and-run check on KWin is needed.
  - `xa11y-linux` also pulls `x11rb`, `evdev`, `xkbcommon` and
    `wayland-client` for its input, screenshot and window code, even if
    porthole uses only the tree.
  - Depend on `xa11y` with `default-features = false` to drop the CLI and MCP.
- **Overlap with porthole:** xa11y also does input simulation, screenshots
  and window verbs. Porthole has its own for all three. Porthole would use
  xa11y for tree, actions, events and identity only.
- **Window pairing:** porthole names windows by its own ids (CGWindowID, HWND,
  KWin window). xa11y gives HWND as a `stable_id` on Windows. On macOS porthole
  already pairs AX windows with `_AXUIElementGetWindow`. On KWin, pairing an
  AT-SPI frame to a KWin window has to be by pid and title; cua does the same
  for niri and refuses when it is not unique.

## Comparison

| | xa11y | Peekaboo | cua-driver |
| --- | --- | --- | --- |
| Platforms | macOS, Windows, Linux | macOS only (15+) | macOS, Windows, Linux (X11, Sway, niri; KWin through a helper) |
| Language | Rust library; Python, JS bindings | Swift (AXorcist); CLI, MCP, app | Rust workspace; per-platform crates |
| Licence | MIT | MIT | MIT for the driver; other cua parts differ |
| Element refs | Selectors; typed `NodeIdentity`; `ElementStale` with reason | Opaque IDs scoped to a `see` snapshot; `SNAPSHOT_STALE` once a snapshot is used up | `element_token` with `snapshot_id` from `get_window_state` |
| Web content | AX/UIA/AT-SPI only; macOS switch via `AXManualAccessibility` | Optional `AXPress` on `AXWebArea`; a CDP `browser` tool for Chrome | CDP browser tools beside AX; web writes reported `unverifiable` |
| Result semantics | `ok` = platform accepted; `Delivery` in errors | `verified` / `effect` on routed clicks | `effect`: confirmed, unverifiable, suspected_noop, partial, refused |
| Embeddable in porthole | Yes, as a crate | No (Swift, macOS) | Only by taking code; its a11y layer lives inside the driver |

Sources:

- Peekaboo: `docs/commands/see.md`, `docs/commands/click.md`,
  `docs/platform-support.md`, `LICENSE`.
- cua-driver: `libs/cua-driver/README.md`, `docs/action-support.md`,
  `docs/action-result-contract.md`, `kwin-target-helper/README.md`,
  `rust/Cargo.toml` (`license = "MIT"`), `rust/crates/platform-linux/Cargo.toml`.
  Its Linux layer uses the `atspi` crate with tokio.

Points from the comparison:

- Peekaboo and cua both bind an element ref to a snapshot and re-check the
  window before acting. xa11y binds to the node and re-checks the node.
  Porthole's refs can combine both: a snapshot id from porthole, a node check
  from xa11y.
- cua's KWin helper is a compiled KWin plugin, built against the installed
  KWin and Qt ABI. It gives trusted window identity and an input gate. It is
  window identity, not element access.

## Open questions for later tickets

- Does `xa11y-linux` build and work inside porthole's tokio zbus on a KWin
  Wayland session? What do Qt and Chromium bounds look like there?
- How long does a full capture of a large real tree (VS Code, a long web page)
  take on each OS? Does the 2,000-node default need to change?
- How does porthole mint agent refs: from `NodeIdentity`, `stable_id`, or a
  per-snapshot table like Peekaboo and cua?
- Should porthole's launcher always add `--force-renderer-accessibility` for
  Chromium and Electron on Linux, and call `enable_web_accessibility` on
  macOS? Both change the target app's behaviour.
- With one maintainer and a pre-1.0 API, does porthole pin a version, vendor,
  or contribute upstream?
