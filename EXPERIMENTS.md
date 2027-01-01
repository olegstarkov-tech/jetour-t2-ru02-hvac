# RU02-HVAC EXPERIMENTS

## E11 — User reports RU05 reinstall + full HU reboot, Fragrance button still absent (2027-01-01)

- User reports that, after the proven rollback to factory RU02 HVAC, they installed RU05 again and performed a full HU reboot. **Fragrance button remains absent**.
- This is new direct user-observed negative UI evidence. **No E11 postinstall output, active on-device SHA, or E11 boot log has yet been supplied**, so do not equate this new installation with a newly verified on-device hash or proof of the same process-local missing CarConfigUtil signature; E10 already established that failure signature for a previous SHA-confirmed RU05 installation.
- No more blind reinstall/reboot; next safe discriminator is a targeted read-only boot log from **this** run, plus active APK identity/PID, to see whether E10 missing CarConfigUtil.init/subscription recurs. Keep config and /product system files unchanged. E10 backend config had bit50=1, but this run has not yet measured it.


## PROVEN factory HVAC restored on HU — 2027-01-01

- Following the RU05 E10 negative reproduction, the user explicitly requested rollback to native HVAC. Direct read-only ADB confirmation returned `package:/product/app/SVHvac/SVHvac.apk` from `adb shell pm path com.desaysv.svhvac`.
- **PROVEN:** active Android package resolution now points to the built-in dealer RU02 HVAC, not the signed RU05 update under `/data/app`. Original RU02 version had previously been identified by `dumpsys package` as `Chery-8155_11_30e96fe2_2026-02-25_2604101629_R`.
- No fresh `dumpsys package` version verification, post-rollback HVAC functional test or Engineering Fragrance setting readback has yet been supplied; the rollback command output itself was not pasted. Do not claim new test evidence for those dimensions.
- **Current live state supersedes earlier RU05-active records.** Preserve native RU02; no reinstalls/reboots/writes unless explicitly requested.


This file records real runtime/A-B tests on the canonical RU02 bench.

## E1 — Engineering Fragrance toggle

Result: PROVEN.

Observed full vehicle config changes include byte12 transition:

- OFF: `0x85`
- ON: `0xC5`

Delta: `0x40` (bit6).

This matches the framework mapping for config ID 50.

## E2 — Framework mapping from vdbus_extra.jar

Result: PROVEN by decompile.

Relevant facts:

- `ID_CAR_CONFIG_FRAGRANCE = 50`
- `CarConfigUtil.getConfig(50)` delegates to `EolConfig.getJetourEolConfig(50)`
- mapping uses `(mCarConfig1[12] >> 6) & 1`
- config source key: `vehicle.persist.project.ext.configs`

## E3 — Current HVAC startup with Fragrance enabled

Result: PROVEN runtime evidence.

With Engineering Fragrance left ON, current HVAC startup triggered loading of `vehicle.persist.project.ext.configs` containing byte12=`C5`.

Interpretation: current HVAC/system path receives the correct configured Fragrance bit.

## E4 — Install older signed HVAC over current RU02 system

Result: PROVEN negative A/B test.

- Older signed HVAC package installed successfully.
- Package actually executed from `/data/app` rather than the stock `/product/app` copy.
- Fragrance still did not appear.

Interpretation:
- simple HVAC APK replacement is insufficient;
- the problem is not explained solely by the current HVAC APK version.

## E5 — Return to stock HVAC

Result: successful rollback.

After uninstalling the data-app override, package resolution returned to stock `/product/app/SVHvac/SVHvac.apk`.

## E6 — Current UI static inspection

Result: PROVEN static observation.

- current `bottom_layout.xml` sets `fragrance_btn` visibility to `gone`;
- investigated `view/b.java` and `BottomLayoutBindingImpl.executeBindings()` did not reveal a transition of this button to VISIBLE;
- click listener wiring exists.

Interpretation: relevant UI evidence, but not sufficient alone to explain why old HVAC also fails on the same system base.

## E7 — Signed RU05 HVAC: hot update vs full HU reboot (2026-11-12)

Result: **PROVEN positive Fragrance UI after full HU reboot**, negative after hot-update/day-night change.

- Both runs: official T1J/RU 00.00.02, exact signed RU05 HVAC SHA256 `f7dd31844be3fab910d191cca8545391d5cb213c416950707c3d75f184e13522`.
- **Hot-update PID13304, 16:20:53:** UI lacked Fragrance. Runtime logs showed `CarInfoProxy` and vehicle binding, but **no** HVAC process-local `VDB-EXTRA-CarConfigUtil.init`, `[onVDConnected]`, or own event918905 subscription. VehicleDevice's early get(e0006) read `vehicle.persist.project.pn`. Nonfatal Resources$NotFoundException 0x7f0f00a0 at 16:20:53.317. Genuine Android night-mode rebuild at 16:26 also did not expose button.
- **Full HU reboot PID7601, 17:05:35:** user directly observes Fragrance button VISIBLE. HVAC's own `CarConfigUtil.init` at .048, `onVDConnected` at .113, event918905 subscribe at .114 and backend subscription by PID7601 at .118, ext.configs C5 returned by VehicleDevice at .126. CarInfoProxy.init at .152. No resource exception in successful captured boot.
- Original RU02 HVAC remains preinstalled under `/product/app/SVHvac`; active code after reboot was RU05 `/data/app/.../base.apk` with matching SHA. No other device changes are part of this successful observation.
- **Inference/OPEN:** successful boot executes a full carconfig initialization path absent from the failed run's log; direct runtime verification of in-process static config and causal reason for hot-install discrepancy still open. Hardware Fragrance operation is not established by a visible menu.

Artifacts: user-uploaded `RU05_FRAGRANCE_CONFIG_LOG.txt` (failed) and `RU05_FRAGRANCE_SUCCESS_BOOT.txt` (success), checked in this investigation. Successful-state rollback remains the stock RU02 system APK, but **do not perform rollback while testing/using the working RU05 UI**.

## E8 — Fragrance cartridge enumeration and controls (2026-11-12)

Result: **PROVEN positive user-visible UI/control operation** on signed RU05 HVAC running on dealer RU02/T1J after HU reboot.

- User's direct live observation: "Картриджи видны, все управляется".
- The Fragrance interface not only appears but shows cartridges and permits normal control interactions.
- Physical scent emission, backend action confirmation, and persistence across future reboots are not independently tested/reported.
- No intervention or extra write was performed to achieve this observation beyond the previously recorded full HU reboot; preserve state.

## E9 — End-to-end fragrance emission verified (2026-11-13)

Result: **PROVEN user-observed positive physical operation**.

- Tested on the canonical official T1J dealer RU02/00.00.02 with exact signed RU05 HVAC SHA256 `f7dd31844be3fab910d191cca8545391d5cb213c416950707c3d75f184e13522`, active after a complete HU reboot.
- Previous operator observation: cartridge information displayed, controls functioning.
- New direct operator confirmation: "пахнет" — fragrance scent is physically noticeable during use.
- Distinguish confirmed physical/user-level result from unmeasured electrical telemetry, cartridge-level sensor protocol or consistency after future cold boots; those were not instrumented.
- Preserve stable working installation; no diagnostic action taken to obtain this confirmation.

## E10 retry full-boot log analyzed — 2027-01-01 direct evidence

- New complete `RU05_FRAGRANCE_RETRY_LOG.txt`: 198,797 lines, `adb logcat -d -v threadtime`; captures Android boot and active signed RU05 HVAC PID **3788**. User directly reports Fragrance button **absent** after complete reboot; verified active APK SHA256 remains `f7dd31844be3fab910d191cca8545391d5cb213c416950707c3d75f184e13522`.
- **PROVEN backend configuration:** VehicleDevice/property backend at `01-01 03:00:04.348` and again `01-01 20:32:01.913` reads `vehicle.persist.project.ext.configs=b50197b55012513034300000c50a0004800c0010000100050100e10800000000`. `config1[12]=0xC5`, `config50=(C5>>6)&1=1`. No `Fragrance OFF` regression in the persisted backend config.
- **PROVEN process startup:** `20:32:00.283` ActivityManager starts `com.desaysv.svhvac` PID3788; `20:32:00.635` PID3788 `VDB-EXTRA-CarInfoProxy: [init]`; at `20:32:00.859-0.863` its VDConnector connects to VehicleDevice and `CarInfoProxy [onVDConnected] VEHICLE_DEVICE`.
- **NOT OBSERVED:** any `VDB-EXTRA-CarConfigUtil: init` or `[onVDConnected]` from PID3788 in full available capture, nor `event=918905`/native `e0579` subscription attributed to PID3788. There are **44** `event=918905` log lines from other PIDs; native backend records for PID3788 show only empty subscriptions and event 0x207 (519), no e0579. No evidence that this HVAC process loaded `ext.configs`; a VehicleDevice ext-config read at `20:32:01.904` immediately follows another app's event-e0579 subscribe (scenarioengine PID3897), so do not wrongly attribute that read to HVAC PID3788.
- **Repeat anomaly:** `20:32:01.596` PID3788 prints `Resources$NotFoundException: String resource ID #0x7f0f00a0` from `view/b.y0 -> K0 -> O0 -> I0 -> HvacApplication.onCreate`. Exact same resource exception occurred in first failed hot-install PID13304 `11-12 16:20:53.317`; **absent** from successful full HU boot PID7601. This is correlated with failure (2 negative captures vs 1 positive capture), **NOT PROVEN causal** and apparently non-fatal (HVAC remains running). The class and method identity is known but the resource symbol has not been resolved to a concrete string.
- **Result:** this later full HU reboot reproduces the *same process-local initialization discrepancy* seen in failed hot-install despite correct framework C5 setting and identical signed RU05 APK. Earlier success after one full reboot remains true, but **reboot is NOT universally sufficient**. Replacing the HVAC APK again or rewriting the vehicle config without further evidence has no justification.
- **Next safe diagnostic:** off-device investigation of exact `HvacApplication.onCreate` code path vs system boot-class implementation and `view/b.y0` call around missing string ID; no live writes/restarts. A read-only live collection is only warranted if an offline discriminator is identified. Distinguish missing log evidence from proof method never called.

## E10 — RU05 same APK + reboot, button absent on a subsequent installation (2027-01-01 report)

Result: **PROVEN negative UI recurrence / APK SHA match**, root cause unresolved.

- User reports that after installing RU05 and fully rebooting the head unit, Fragrance button does not appear.
- Active `/data/app/.../base.apk` SHA256 `f7dd31844be3fab910d191cca8545391d5cb213c416950707c3d75f184e13522` matches the earlier successful RU05 exactly, versionName `Chery-8155_11_98bba4f_2024-12-19_2412202254_R`; PID `3788`. Stock RU02 still under `/product/app/SVHvac`.
- Contrasts with E7-E9 successful case after a complete reboot; do **not** claim reboot is universally sufficient. The current vehicle config50 and per-process CarConfigUtil state have not been captured.
- Next: read-only existing postboot logcat to compare current PID startup with E7 failed PID13304 and success PID7601. No blind changes.

## Experiment discipline

For future tests record:
- exact firmware/package version;
- command/test performed;
- before/after state;
- rollback;
- raw evidence location where practical;
- classification: PROVEN / NEGATIVE / INCONCLUSIVE.
