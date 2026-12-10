# What porthole can take from cua's driver

Research for porthole#206 (map porthole#202). Date: 2026-12-10.

All claims below come from the trycua/cua repository at commit
[`fbd4ce5f`](https://github.com/trycua/cua/tree/fbd4ce5f18491c22857e44e7db679a36a265944e)
(Cua Driver 0.74.8), read as source. No cua code was built or run. Paths are
relative to that commit. Anything not backed by a file there is marked
**UNVERIFIED**.

Short link prefix used below: `cua:` means
`https://github.com/trycua/cua/blob/fbd4ce5f18491c22857e44e7db679a36a265944e/`.

## Answer in brief

- The whole driver is MIT. That includes `cursor-overlay`,
  `cua-cursor-motion` and the YAML/Rego policy evaluator. Only the optional
  `cua-perception` model bundle is AGPL-3.0-only.
- The streaming protocol crates are FSL-1.1-MIT. The README's "stays MIT"
  only holds for the `cua-proto` contract. Porthole should take nothing from
  the streaming crates.
- Easy to take: `cua-cursor-motion` (no deps but optional serde) and
  `policy.rs` (self-contained). `cursor-overlay` is MIT but tied to
  `cua-driver-core` and `cua-driver-contract`. Its platform renderers live in
  the platform crates.
- Windows background input is a ladder: UIA patterns first, then
  `PostMessage` of window messages, then synthetic pen injection for left
  clicks. Before sending, the driver refuses known silent drops by window
  class.
- Its result vocabulary has changed since the survey. `verified` is gone.
  `escalation` is now `{target, reason}`, not `recommended`.

## 1. Licences

### How the repo assigns licences

`legal/LICENSING.md` sets the rule: the root `LICENSE.md` (MIT) covers
everything unless a subdirectory has its own LICENSE file. Package metadata
(`license` in `Cargo.toml`) states it too. A CI script
(`scripts/check-license-direction.py`, run by `license-check.yml`) stops MIT
packages from depending on FSL packages.
Source: `cua:legal/LICENSING.md`, sections "How licensing works here" and
"Dependency direction".

### The parts porthole asked about

| Part | Path | Licence | Evidence |
| --- | --- | --- | --- |
| Driver workspace | `libs/cua-driver/rust` | MIT | `[workspace.package] license = "MIT"` in `Cargo.toml`; no LICENSE file in `libs/cua-driver` itself, so the root MIT applies |
| `cua-driver`, `cua-driver-core`, `cua-driver-contract`, `cua-driver-uia`, `platform-windows`, `platform-macos`, `platform-linux` | `libs/cua-driver/rust/crates/*` | MIT | `license.workspace = true` in each `Cargo.toml`; source files carry `SPDX-License-Identifier: MIT` |
| `cursor-overlay` | `crates/cursor-overlay` | MIT | `license.workspace = true`; `src/lib.rs` SPDX header MIT |
| `cua-cursor-motion` | `crates/cua-cursor-motion` | MIT | Its own `LICENSE` (MIT text); `license = "MIT"`; listed in the LICENSING.md table |
| YAML/Rego policy evaluator | `crates/cua-driver-core/src/policy.rs` | MIT | SPDX header MIT; crate is `license.workspace = true` |
| Rego engine dependency `regorus` 0.10.1 | crates.io | `MIT AND Apache-2.0 AND BSD-3-Clause` | regorus's own `Cargo.toml` on github.com/microsoft/regorus (main branch, not the 0.10.1 tag: version match **UNVERIFIED**) |
| Python driver SDK | `libs/cua-driver/python` | MIT | Own `LICENSE` (MIT text) |
| `cua-perception` code | `crates/cua-perception` | MIT | `license.workspace = true` |
| `cua-perception` model bundle | `crates/cua-perception/models` | AGPL-3.0-only (OmniParser icon detector, Ultralytics snapshot), Apache-2.0, MIT (ONNX Runtime) | `models/THIRD_PARTY_NOTICES.md`; `models/licenses/AGPL-3.0-only.txt` |
| Cua Driver Bench | `libs/cua-driver-bench` | FSL-1.1-MIT (MIT before #4978) | LICENSING.md table |

The perception notices say redistributing the bundle, or letting users use
the detector over a network, brings AGPL obligations. The bundle is an
optional, separately installed extension; the default driver works without
it (`cua:libs/cua-driver/README.md`, lines 10-22).

There is also an AGPL-3.0-or-later Python package, `libs/python/som`
(`cua-som`). It is not part of the driver.

### The streaming protocol contradiction

- Root `README.md`, "Licensing": "The streaming wire protocol stays MIT."
- `legal/LICENSING.md`, "FSL-1.1-MIT": "The streaming protocol
  (`cua-media-protocol`) and transport (`cua-media-transport`) are FSL too."
  It adds that `cua-proto` (`cua.env.v1`, `cua.daemon.v1`, including
  `StreamService`) stays MIT.
- The files decide it. `libs/cua/crates/cua-media-protocol/LICENSE` and
  `libs/cua/crates/cua-media-transport/LICENSE` are FSL-1.1-MIT texts, and
  both `Cargo.toml` files say `license = "FSL-1.1-MIT"`.

**Resolution:** the RCDP media protocol and its QUIC transport are FSL-1.1-MIT.
Only the protobuf control contract `cua-proto` (stream tickets, targets,
preferences) is MIT. The README's sentence is wrong if "wire protocol" means
the media framing.

LICENSING.md also contradicts itself. Its "How the MIT parts reach Cua
Spaces" table lists `cua-media-protocol` and `cua-media-transport` on the MIT
side. The table of LICENSE files has a broken row there too: the
`cua-media-protocol` row runs into cells from the boundary table. The LICENSE
files and `Cargo.toml` are the binding statements.

FSL-1.1-MIT forbids a "Competing Use" (offering it, or something
substantially similar, as a commercial product or service). Each release
becomes MIT two years later. Porthole and Jackstay are close to "something
substantially similar" for streaming, so treat these crates as off limits.

## 2. What is worth taking

| Candidate | Size | Coupling | Verdict |
| --- | --- | --- | --- |
| `cua-cursor-motion` | about 2,850 lines | Only optional `serde`. `publish = false`: a git dependency or a vendored copy | Take or vendor. Keep the MIT notice. A TypeScript twin exists at `libs/typescript/cursor-motion` (MIT) |
| `cua-driver-core/src/policy.rs` | about 1,200 lines | `std`, `anyhow`, `serde_json`, `sha2`, `regex` (yaml feature), `regorus` (rego feature) | Vendor if porthole wants tool-call policy. Input shape is `{server, tool, arguments}`; Rego must expose `data.cua.policy.allow`. A path that is set but fails to load is a hard start-up error. There is a second, managed policy (`CUA_DRIVER_MANAGED_POLICY_FILE`) |
| `cursor-overlay` | about 12,000 lines | Depends on `cua-driver-core` (no default features) and `cua-driver-contract`, both `publish = false`. It holds config, themes, badge glyphs, pose streams and z-order. The drawing itself is per platform, e.g. `platform-windows/src/overlay.rs` (about 2,300 lines) | Read for ideas, or fork the parts we need. Not a clean drop-in |

Policy file shape (from `cua:libs/cua-driver/rust/README.md`, "Permission
Policies"): `allow.tools`, `allow.rules[].constraints` (numeric `min`/`max`,
`max_length`, `pattern`, `allowed` lists) and `deny.tools`. Note that
porthole's approvals already follow the GUI-crews map (porthole#163). This
evaluator is a per-call filter, not an approval model.

## 3. Windows background input

Main sources: `cua:libs/cua-driver/rust/crates/platform-windows/src/input/`
(`mod.rs`, `delivery.rs`, `inject.rs`, `mouse.rs`, `keyboard.rs`),
`.../src/uia/fg_bypass.rs`, and `.../src/tools/{click,type_text,scroll,hotkey,drag}.rs`.
Test evidence: `cua:libs/cua-driver/docs/action-support.md`.

### The model

- Every input tool takes `delivery_mode`: `background` (the default) or
  `foreground`. Unknown values mean `background`. An older `auto` mode that
  fell back to foreground silently was removed.
- `background` never raises the target. When the driver knows the route will
  be dropped silently, it refuses with `background_unavailable` before
  sending anything.
- `foreground` is a brief `SetForegroundWindow` swap plus `SendInput`. It
  restores the prior foreground afterwards. The tool schema tells the agent to
  use it only after a background refusal.

### The background routes

1. **UIA patterns** (when the target is an element from `get_window_state`).
   For click, it tries Invoke, then Toggle, then SelectionItem.Select, then
   ExpandCollapse.Expand. For text, `type_text` and `set_value` use
   ValuePattern.SetValue and read the value back. A pixel click can also be
   hit-tested to a UIA element and invoked.
2. **Window messages** to the target HWND with `PostMessageW`:
   - clicks: `WM_LBUTTONDOWN/UP` (and right/middle) with client coordinates;
   - text: `WM_CHAR` per character;
   - keys: `WM_KEYDOWN`/`WM_KEYUP`;
   - scroll: `WM_VSCROLL`/`WM_HSCROLL` with `SB_LINE*`/`SB_PAGE*`;
   - drag: `WM_MOUSEMOVE` steps (default 20).
3. **Synthetic pen injection** (`inject.rs`). For left-button taps (single,
   double, triple), it uses `CreateSyntheticPointerDevice(PT_PEN)` plus
   `InjectSyntheticPointerInput`. This goes through the system input queue, so
   Chromium and others accept it, without moving the real cursor. It needs the
   target to be visible at that point; otherwise it refuses with
   `background_occluded`. It was added because posted button messages are
   ignored by Chromium, Electron, GTK and WPF content.

### Tricks it uses to stay in the background

These touch other applications' window state. Porthole's adapter
deliberately does not do this.

- `NoActivateGuard` sets `WS_EX_NOACTIVATE` on the target's top-level window
  during pen injection, then puts the old style back.
- `fg_bypass.rs` calls `EnableWindow(host, FALSE)` around UIA pattern calls on
  XAML/UWP/WinUI and Chromium hosts. Those hosts call
  `SetForegroundWindow(self)` inside Invoke. Cua's own measurement: 91% of
  samples lost the user's foreground without it, 0 of 507 with it.
- `force_foreground_attached` uses `AttachThreadInput` to re-assert the
  user's foreground window, and to front the target in foreground mode.
- `ForegroundLockGuard` calls `LockSetForegroundWindow(LSFW_LOCK)` during
  background launches.

### Where background is refused

From `would_be_silently_dropped` in `input/delivery.rs`. These are refused
up front:

| Target (detected by window class) | Refused event kinds |
| --- | --- |
| Chromium top-level (`Chrome_WidgetWin_*`, incl. Electron) | all posted kinds: click, move, scroll, key, chord, text |
| Window with a Chromium child (WebView2 host) | move/drag, scroll, chords |
| WPF (`HwndWrapper*`) | click and move always; keys and chords when not foreground |
| Tk (`TkTopLevel`) | click, key, chord, text |
| GTK (`gdkWindow*`, `gdkSurface*`) | click, chords |
| VCL / LibreOffice (`SAL*`) | keys and chords (plain `WM_CHAR` text works) |
| Any other Win32 (Edit, RichEdit, WinForms, Qt, ...) | chords: posted `VK_CONTROL` does not update `GetKeyState`, so Ctrl+Z would land as `z` |

Other refusals:

- **UIPI.** `post_message_blocked_by_uipi` compares the integrity levels of
  the driver and the target process. If the target is higher (for example an
  elevated app), it refuses with `background_uipi_blocked`. The reason:
  `PostMessage` returns success but the message is dropped. The source notes
  that `SendInput` is blocked too from a non-UIAccess process. No elevated
  test fixture exists yet (`action-support.md`).
- **WinUI 3.** Its content island ignores both posted messages and pen
  injection, and pen injection activates the frame. Only UIA patterns work in
  the background. Right-click, double-click and drag are refused.
- **Occlusion.** Pen injection lands on whatever is visible at the point, so
  an occluded target is refused with `background_occluded`.
- **Drags with modifiers** and window move/resize drags are refused. They
  need real modifier state or the OS move loop.
- **XAML/UWP keys.** Posted keys are ignored. `hotkey` uses a UIA
  accelerator or `SendInput`.

### Evidence it works

Windows/Win32 run `29257963004`: 122 of 122 rows passed, 99 delivered and 23
exact refusals (`action-support.md`). Shared web harness results on Windows:

- **Electron, background:** left click delivered. Right/double click and drag
  were `background_occluded`. Type, key, hotkey and scroll were
  `background_unavailable`.
- **Tauri (WebView2), background:** left/right/double click, typing and keys
  delivered. Hotkey and pixel scroll were refused.
- **WPF:** UIA combo, click and value; PX left click through UIA hit-testing.
  F5 and drag refused.

### Games

The Windows input code has no handling for games: no raw input, DirectInput
or anti-cheat paths. Games only come up in the capture code (flip-model
fullscreen bypassing DWM). That background input does not reach games that
read raw input or DirectInput is **UNVERIFIED**. It is a reasonable
inference, but no cua source states it. The Linux section of
`action-support.md` does say that a PX pass "does not prove raw pixel
delivery to canvases or games."

### Against porthole's Windows adapter

Source: `crates/porthole-adapter-windows/src/native.rs` on porthole `main`
(`eee1144`).

- Porthole uses foreground only. `focus_window` restores a minimised window,
  calls `SetForegroundWindow`, and may send one empty mouse event first. It
  then polls for 500 ms. `send` refuses if the target lost foreground, then
  calls `SendInput`.
- Porthole moves the real cursor (`move_to` before clicks and wheel). Cua's
  background routes do not. Cua's foreground route does, then puts the
  foreground back.
- Porthole does not restore the previous foreground window. Cua does.
- Porthole checks that the click point belongs to the target's process
  (`press_point`). Cua checks the same for pen injection.
- Porthole refuses to touch other apps' input queues or window styles. The
  code comment says "never attach another application's input queue or
  change policy". Cua does both (see the tricks above).
- Both treat UIPI as a refusal. Porthole finds out after the fact, when
  `SendInput` is incomplete; cua checks integrity levels up front.

What this means for porthole:

- A background route on Windows is possible, but only per toolkit and per
  event kind. It needs a class-detection table like cua's, and UIA element
  access (xa11y) for most of its value.
- The pen-injection route is the one route that reaches Chromium without
  focus. It needs the target visible and costs a `WS_EX_NOACTIVATE` change on
  another app's window.

## 4. Result vocabulary

Sources: `cua:libs/cua-driver/docs/action-result-contract.md`,
`cua:libs/cua-driver/rust/crates/cua-driver-contract/src/outputs.rs`
(`ActionResult` and its enums), and
`cua:libs/cua-driver/rust/crates/cua-driver-core/src/action_record.rs`.

The survey described an older shape. The current contract (since driver
0.15, per the doc) is:

### `ActionResult` (closed: `deny_unknown_fields`)

| Field | Values | Notes |
| --- | --- | --- |
| `effect` (required) | `confirmed`, `partial`, `unverifiable`, `suspected_noop`, `refused` | See below |
| `route` (required) | `accessibility`, `synthetic_events`, `global_input`, `system_api`, `dom`, `trusted_input` | `system_api` is in the code but not in the doc's table |
| `delivery.mode` | `background`, `foreground`, `not_applicable`, `unknown` | `delivery.delivered_count` is required with `partial` |
| `evidence[].kind` | `value_readback`, `window_change` | `detail` is the readback text |
| `committed` | `committed`, `not_committed`, `unproven` | End-of-edit verdict; mainly macOS `set_value`. Web writes are always `unproven` |
| `escalation` | `{target, reason}` | See below |
| `error` | `{code, hint}` | Only with `refused` |
| `hint`, `next_call` | a sentence; `{tool, arguments}` | `next_call` is always safe to run (a read, or a call that does not move the user's window). Never a foreground retry |
| `summary` | prose | Repeats the text content |

### `effect`

- `confirmed`: there is readback or window-change evidence. The dispatch seam
  will not publish `confirmed` without it.
- `partial`: some of a multi-part action was delivered.
- `unverifiable`: the input reached an actuator but nothing was read back.
  This is "unknown", not failure. Screenshot change, an API returning OK and
  event receipt do not count as evidence.
- `suspected_noop`: a bounded readback stayed the same. Advisory only.
- `refused`: no input was sent. It carries `error.code`.

The text content follows the effect. Only `confirmed` may start with a check
mark. Other effects get words such as "Sent, effect not verified:".

### `verified`

The `verified` boolean is **removed** from the public contract. The doc calls
it "ambiguous". Platform code still sets `verified: false` internally; the
dispatch seam projects that into `effect`. Postconditions are now a separate
tool, `verify_state`, which answers `satisfied`, `unsatisfied` or `unknown`.
`unknown` must never count as success.

The survey said "verified comes only from accessibility read-back". The
current equivalent: `confirmed` needs `value_readback` or `window_change`
evidence.

### `escalation`

- Public shape: `escalation.target` is `pixel`, `foreground`, `page` or
  `session`. `escalation.reason` is `route_unavailable`, `delivery_failed`,
  `effect_unconfirmed`, `suspected_noop` or `permission_required`.
- The survey's `escalation.recommended` (`px`, `page`, `foreground`) is the
  legacy platform payload. `action_record.rs` still reads it and maps it to
  the new shape (`px` becomes `pixel`; `session` is new).
- Internally there are nine kinds, such as `ActivateTarget`,
  `RetryWithForegroundDelivery`, `RequestPermission`, `ElevateAccess` and
  `ExpandCaptureScope`. They collapse onto the four targets.
- Escalation is advice. The harness decides, and the driver never retries by
  itself. Doc: "Escalation belongs to the harness."

### Things porthole might copy

- Splitting "what the driver did" (`effect`, `route`, `delivery`) from "is
  the task's postcondition true" (`verify_state`).
- Refusing before sending when a route is known to drop silently, with a
  stable code (`background_unavailable`, `background_occluded`,
  `background_uipi_blocked`, `ambiguous_window_target`,
  `window_target_not_found`).
- `next_call` limited to safe calls, so a model can follow it without
  consent.

## Sources not consulted

- cua.ai/docs was not read. The repository holds the same contract docs and
  the source, which are the primary record. Whether the published docs match
  commit `fbd4ce5f` is **UNVERIFIED**.
- `docs/windows-background-input-re-plan.md`, cited by `inject.rs` for the
  claim that kernel pointer injection does not require foreground, is not in
  the repository at this commit. That claim is **UNVERIFIED** beyond cua's
  test runs.
