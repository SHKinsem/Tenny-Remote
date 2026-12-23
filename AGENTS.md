# AGENTS.md — Tenny-Remote Engineering Guide

This repository hosts **Tenny-Remote**, a dedicated landscape Flutter BLE remote-control app for the Tenny wheel-leg robot. Follow every requirement below strictly. Do not invent undocumented visual effects, protocol indices, or silent retries.

---

## 1. Source-of-Truth Documents & Precedence

Read all three documents in `docs/` before writing code:

1. **`docs/design-spec.md`** — Authoritative specification for layout, color/typography tokens, interaction ergonomics, safety UX, accessibility, and Flutter module boundaries.
2. **`docs/tenny-remote-ui-prototype.html`** — Offline interactive visual and interaction reference. Use it to verify proportions, typography hierarchy, pose rendering geometry, tactile feedback, and edge-case states.
3. **`docs/ble-protocol.md`** — Authoritative **firmware v1 BLE contract** (GATT UUIDs, Object Dictionary indices/types/permissions/ranges, SDO/RPDO/TPDO byte layouts, error codes, and current firmware capability gates).

### Precedence Rule
- For **visual design, layout, controls, and UX state transitions**, follow `docs/design-spec.md` and `docs/tenny-remote-ui-prototype.html`.
- For **BLE UUIDs, Object Dictionary addresses, data types, access permissions, value bounds, and framing**, **`docs/ble-protocol.md` takes precedence** wherever `design-spec.md` notes unverified or placeholder details (for example: `0x2000.7` is `jump_cmd`; `0x2100.4` `pitch_trim` is `[-5, 5]°`; `0x2300.1–.2` are read-only `U16` in firmware v1; `0x2000.5` `home` requires mode 2).
- Never modify `docs/design-spec.md`, `docs/tenny-remote-ui-prototype.html`, or `docs/ble-protocol.md` unless explicitly requested.

---

## 2. Visual & Industrial HUD Spec (Strict)

Build a **DJI / Unitree style matte graphite-grey industrial HUD** with zero visual clutter:

- **Palette**:
  - Canvas `#12161A`, Top safety bar `#0D1013`, Right drawer `#191D21`.
  - Dividers: `1 px` `rgba(255, 255, 255, 0.07)` hairlines only at header, drawer edge, and form sections.
  - Text: Primary `#F2F4F7`, Secondary `#B1B7BD`, Quiet `#939DA6`, Connection/active steel `#ACBBC2`.
  - E-Stop red `#D63B3B` (latch banner `#371C1D`) — **reserved exclusively for E-Stop**.
  - Amber `#E2B366` — warnings, invalid drafts, jump charge readout & progress bar.
  - Controls: Joystick track `#535B62`, crosshair `#363C42`, cap `#363B40`; Slider groove `#050709`, thumb `#3A4046`, Jump cap `#30353A`.
- **Strictly Forbidden**:
  - No neon glows, drop-shadow halos, cyan/blue sci-fi stages, or gradients on buttons/controls.
  - No three-column boxed/card layouts or heavy panel frames around thumbs or telemetry.
  - No perspective ground grids; keep only subtle wheel contact shadow under the side-profile robot pose.
  - No scrolling on the main landscape cockpit (`844 × 390` and `728 × 336`, plus `SafeArea` insets). Only long event lists inside the right drawer may scroll.
- **Layout & Geometry**:
  - Full-bleed landscape `Stack`: full-width pose canvas at bottom layer, telemetry strip, left/right thumb controls, right slide-over drawer, and an **independent, always-exposed top safety bar** (E-Stop must remain reachable and fixed-position even when the drawer or dialogs are open).
  - Use `SafeArea` / `MediaQuery` insets (`max(designMargin, safeInset)`) and `LayoutBuilder` responsive sizing (narrow outer margins and joystick first on `801–833 px` widths). Portrait orientation must show a rotate-device prompt and pause motion output.
  - Pose canvas: side orthographic projection of the dual-link leg (`120 mm` upper + `120 mm` lower, interior angle `γ`), L/R wheels shown separately, `±10°` and `0°` reference lines on both sides, white pitch tick tracking body pitch, wheel marker integration by measured wheel `rpm`. Draw per-side leg pose when both sides are valid via `poseMask`.
  - Typography: monospace tabular numerals (`FontFeature.tabularFigures()`) with reserved sign/decimal width to eliminate jitter; invalid or stale values render as `—`.
  - Accessibility: primary touch targets ≥ `48 dp` on Android (≥ `44 pt` baseline), `Semantics` labels/values/actions on sliders, joystick, and safety controls, visible focus ring, reduced-motion support, and visible disabled reasons.

---

## 3. BLE Protocol & Object Dictionary Contract (`esp-ble-link`)

### Dependency & Transport
- Integrate `SHKinsem/esp-ble-link` (`packages/od_link`, branch `claude/od-link`, verified snapshot `8857a4ab75f8f196cd33fe2badfa18bb04d569cf` or newer compatible commit on that branch) with `universal_ble`.
- Scan filter: device name matching `Tenny-BLE-XXXX` (`XXXX` = uppercase hex last 2 bytes of BT MAC); identify devices by BLE device ID, never by name alone.
- Single connection; request MTU 247 while keeping full control/telemetry functional at default MTU 23.
- Subscribe to SDO & TPDO notifications; read Info and `0x1022.0` CRC32; cache `0x1021.0` descriptor JSON by CRC32 using segmented reads from offset `0` advancing by actual slice length.

### Exact GATT UUIDs
- Service: `b5f90001-7a4c-4e57-9c1d-48a7a3b4c0de`
- Info (Read): `b5f90005-7a4c-4e57-9c1d-48a7a3b4c0de`
- SDO (Write / Write Without Response, Notify): `b5f90006-7a4c-4e57-9c1d-48a7a3b4c0de`
- TPDO (Notify): `b5f90008-7a4c-4e57-9c1d-48a7a3b4c0de`
- RPDO (Write Without Response / Write): `b5f90009-7a4c-4e57-9c1d-48a7a3b4c0de`

### Object Dictionary Alignment (Little-Endian, IEEE 754 `F32`, 1-byte `Bool`)

| Index.Sub | Name | Type / Access | Contract & UI Behavior |
|---|---|---|---|
| `0x2000.1` | `takeover` | `U8 RW` | `1` request takeover, `0` stop & release. Wait for SDO ack before starting motion. |
| `0x2000.2` | `estop` | `U8 W` | Write `1` to latch & stop all axes; **must work without takeover** and bypass tuning queues. Confirm via fault bits; show unconfirmed state until device confirms. |
| `0x2000.3` | `clear` | `U8 W` | Write `1` only after user confirmation when online, controls centered, axes stopped/disabled, and faults clear; re-read state afterward. |
| `0x2000.4` | `mode` | `U8 RW` | `0` idle/release, `1` dual-wheel, `2` leg height, `3` RL (reserved & currently rejected by firmware v1). |
| `0x2000.5` | `home` | `U8 W` | Dual-leg CAN software homing (write `1` in mode 2 per `ble-protocol.md`); confirm exit from active motion before homing and surface firmware rejection reasons cleanly. |
| `0x2000.6` | `faults` | `U16 R` | Same bitmask as `0x2200.12`. |
| `0x2000.7` | `jump_cmd` | `U8 W` | Reserved one-shot trigger `1–100%` (`0` clears strength). Requires takeover, no estop, mode 3, `jumpReady==1`, and ≥ 2 s cooldown. Firmware v1 rejects all jump writes; keep JUMP visibly disabled with reason whenever `jumpReady==0` or capability unsupported. |
| `0x2100.1–.2` | `cmd_v`, `cmd_w` | `F32 RW / RPDO1` | Normalized `[-1.0, 1.0]`; `+v` forward, `+w` left turn. Apply 8% radial deadzone with `(r - 0.08) / 0.92` remapping. |
| `0x2100.3` | `cmd_h` | `F32 RW / RPDO1` | `γ` angle `15–175°` (mode 2 soft limits default `35–135°`). |
| `0x2100.4` | `pitch_trim` | `F32 RW / RPDO1` | `[-5.0, 5.0]°` reserved trim. |
| `0x2200.1–.2` | `rpmL`, `rpmR` | `F32 R / TPDO1` | Logical wheel speeds in `rpm` (12 B incl. 4 B header, 100 ms). |
| `0x2200.3–.6` | `uL`, `gammaL`, `uR`, `gammaR` | `F32 R / TPDO2` | Leg angles in `°` (20 B incl. 4 B header, 100 ms); gate per side using `poseMask`. |
| `0x2200.7–.10` | `roll`, `pitch`, `yaw`, `imuValid` | `F32×3, Bool R / TPDO3` | Attitude in `°` (17 B incl. 4 B header, 100 ms); when `imuValid == 0`, freeze pose indicator and render `—`. |
| `0x2200.11–.17` | `mode`, `faults`, `freeHeap`, `poseMask`, `jumpReady`, `jumpState`, `takeover` | `U8, U16, U16, U8, Bool, U8, Bool R / TPDO4` | Status packet (13 B incl. 4 B header, 100 ms). `faults` bits: `bit0` BLE estop, `bit1` global safety lock, `bit2` wheel estop unconfirmed, `bit3` actuator rollback fault, `bit4` invalid mapping. `poseMask`: `bit0` left known, `bit1` right known. `freeHeap`: internal 8-bit heap in `KiB`. |
| `0x2300.1–.2` | `runCurrentMa`, `homeCurrentMa` | `U16 R` | `mA`, **read-only in firmware v1**. Display readback clearly and keep write/Flash-save (`0x1010.1`) strictly disabled unless the device descriptor explicitly advertises writable attributes and save support. |

### Framing, Session & Safety Invariants
- **RPDO1** is fixed **18 bytes**: `01 seq:u8 v:f32 w:f32 h:f32 trim:f32` (incrementing `seq` wrapping `0..255`). Immediately after `0x2000.1 = 1` SDO ack, start sending **20 Hz** neutral RPDO1 frames `(0, 0, 90, 0)` to keep the 500 ms motion lease alive. First frame entering wheel control MUST have `v = 0, w = 0`. Wait for TPDO4 to confirm `takeover == true` and active `mode` before enabling joystick output.
- **TPDO1–4** begin with 4-byte header `pdo:u8 seq:u8 millis_lo16:u16`, followed by packed little-endian fields in ascending subindex order (12, 20, 17, 13 bytes total).
- **SDO Abort Codes**: handle `0x08000022` (state rejected), `0x06090030` (out of range), `0x06070010` (length error) cleanly in UI/event log. **Never auto-retry action commands or replay stale commands after reconnect.**
- **Zero-on-Interrupt**: immediately zero `cmd_v`/`cmd_w` and cancel jump charge on pointer release/cancel/lost, drawer open, mode switch (go to mode 0 and release takeover first), app lifecycle pause/background, E-Stop, or disconnect.
- **Session Isolation**: track monotonic session epoch/sequence IDs so late responses from a previous BLE session can never re-enable output. Keep `DemoSession` strictly isolated behind an abstract session interface so simulation logic cannot bleed into hardware sessions.
- **Jump Gesture Contract (Ready for Future RL Firmware)**: tap `< 280 ms` = short jump; hold `≥ 280 ms` = 1 s amber charge bar (does not auto-fire at 100%, fires once on release after re-checking gates); slide out, E-Stop, mode change, focus loss, or disconnect cancels immediately. Always disabled with explicit reason while `jumpReady == 0`.

---

## 4. Architecture & File Layout

Follow the modular layout from `docs/design-spec.md`:

```text
lib/
  app/tenny_theme.dart
  link/od_session.dart            # Scan, connect, MTU, heartbeat/lease, disconnect
  link/tenny_dictionary.dart      # Descriptor parsing, OD addresses, RPDO/TPDO codecs, capability flags
  features/remote/
    remote_screen.dart            # SafeArea, landscape Stack, persistent SafetyBar, right drawer
    remote_controller.dart        # Pure Dart state machine, session epochs, command zeroing
    jump_controller.dart          # Gesture timing, hold/cancel, readiness gating, cooldown
    widgets/                      # SafetyBar, DrivePad, PosePainter, TelemetryStrip,
                                  # TrimRails, JumpButton, SdoDrawer, EventList
  simulation/demo_session.dart    # Demo-only session implementation (isolated from real BLE)
```

Keep business logic and protocol codecs in pure Dart so they are exhaustively unit-testable without BLE hardware.

---

## 5. Required Tests & Verification Gates

Every implementation PR/iteration must include and pass automated tests:

1. **Protocol & Codec Unit Tests**:
   - RPDO1 18-byte encoding (verify exact neutral frame bytes `01 00 00 00 00 00 00 00 00 00 00 00 B4 42 00 00 00 00`, sequence wrap `255 -> 0`, IEEE 754 little-endian floats).
   - TPDO1–4 binary decoding (12/20/17/13 bytes, malformed length rejection, `poseMask` bit decoding, `imuValid == 0` handling, `faults` bits 0–4, `jumpReady`/`jumpState`/`takeover`).
   - SDO error/abort code decoding (`0x08000022`, `0x06090030`, `0x06070010`) and read-only `0x2300` capability detection.
2. **State Machine Unit Tests (`RemoteController` & `JumpController`)**:
   - Takeover -> 20 Hz neutral RPDO1 -> TPDO4 confirmation -> active output gating.
   - Joystick 8% deadzone + `(r - 0.08) / 0.92` remapping, pointer release/cancel zeroing, background/disconnect zeroing, stale session response rejection.
   - Mode switching forces zeroing and idle release; E-Stop bypasses takeover and latches until clear preconditions pass; no automatic retry on rejected commands.
   - Jump tap (< 280 ms), long-press charge (280 ms..1280 ms, no auto-fire at full), slide-out/E-Stop/disconnect cancel, and disabled gating when `jumpReady == 0`.
3. **Widget Tests**:
   - Render at `844 × 390` and `728 × 336` (and with simulated `SafeArea` padding): zero `RenderFlex` overflow, no main-screen scrolling, persistent E-Stop visible while drawer is open.
   - Portrait viewport shows rotate prompt and suppresses motion input.
   - `imuValid == 0` renders `—`; `jumpReady == 0` disables JUMP with visible reason; read-only `0x2300` keeps Flash save disabled.
4. **Mandatory Commands Before Completion**:
   - `flutter analyze` — must exit `0` with zero errors/warnings.
   - `flutter test` — must exit `0` with all unit and widget tests passing.
