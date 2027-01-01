# RU02-HVAC NEXT

## E11 — User reports RU05 reinstall + full HU reboot, Fragrance button still absent (2027-01-01)

- User reports that, after the proven rollback to factory RU02 HVAC, they installed RU05 again and performed a full HU reboot. **Fragrance button remains absent**.
- This is new direct user-observed negative UI evidence. **No E11 postinstall output, active on-device SHA, or E11 boot log has yet been supplied**, so do not equate this new installation with a newly verified on-device hash or proof of the same process-local missing CarConfigUtil signature; E10 already established that failure signature for a previous SHA-confirmed RU05 installation.
- No more blind reinstall/reboot; next safe discriminator is a targeted read-only boot log from **this** run, plus active APK identity/PID, to see whether E10 missing CarConfigUtil.init/subscription recurs. Keep config and /product system files unchanged. E10 backend config had bit50=1, but this run has not yet measured it.


## E11 planned — guarded RU05 reinstall + runtime CarConfigUtil activation diagnosis

- User explicitly requests another signed RU05 HVAC installation after the verified native RU02 rollback, with goal **activating Fragrance button**. This request is for current official RU02/00.00.02 bench; do not infer firmware RU01 from colloquial mention of "01".
- **NOT EXECUTED YET:** first do guarded install of pre-audited exact signed RU05 `SVHvac_RU05.apk` (SHA256 `f7dd31844be3fab910d191cca8545391d5cb213c416950707c3d75f184e13522`) only if `pm path` still reports native `/product/app/SVHvac/SVHvac.apk`; capture installed path/hash/PID and existing immediate logcat **before any HU reboot**.
- **Test rationale:** Existing positive and two negative runs show identical RU05 APK but only the positive process recorded `CarConfigUtil.init`, `onVDConnected`, `918905` subscribe, and ext-config=C5. A plain reinstall or reboot without instrumentation is not a demonstrated activation method. Physical backend config bit50=1 in latest E10 data.
- **Safety:** No config/property writes, system APK patches, guessed VDBus transactions, or indiscriminate repeated reboots; preserve stock system APK. Rollback: `adb shell cmd package uninstall-system-updates com.desaysv.svhvac`, then confirm `pm path` returns the factory `/product/app/SVHvac/SVHvac.apk`.
- After confirming install and observing logs, choose one runtime-safe discriminator. Avoid conflating resource `@string/theme` (night-only and error seen in failures) with proven Fragrance root cause.


## PROVEN factory HVAC restored on HU — 2027-01-01

- Following the RU05 E10 negative reproduction, the user explicitly requested rollback to native HVAC. Direct read-only ADB confirmation returned `package:/product/app/SVHvac/SVHvac.apk` from `adb shell pm path com.desaysv.svhvac`.
- **PROVEN:** active Android package resolution now points to the built-in dealer RU02 HVAC, not the signed RU05 update under `/data/app`. Original RU02 version had previously been identified by `dumpsys package` as `Chery-8155_11_30e96fe2_2026-02-25_2604101629_R`.
- No fresh `dumpsys package` version verification, post-rollback HVAC functional test or Engineering Fragrance setting readback has yet been supplied; the rollback command output itself was not pasted. Do not claim new test evidence for those dimensions.
- **Current live state supersedes earlier RU05-active records.** Preserve native RU02; no reinstalls/reboots/writes unless explicitly requested.


## Offline artifact validation + exact missing resource — 2027-01-01

- User uploaded original `SVHvac_RU05.apk` into current conversation. Exact local artifact hash measured from full bytes: SHA256 `f7dd31844be3fab910d191cca8545391d5cb213c416950707c3d75f184e13522`, identical to both the historical successful and current unsuccessful device-active RU05 APK. APK archive integrity test PASS, 1,966 ZIP entries, signed `META-INF/CERT.RSA` exists. This does **not** prove rollback to factory RU02 was executed (no corresponding ADB verification output yet).
- **New PROVEN resource mapping from binary `resources.arsc`:** exception `Resources$NotFoundException: String resource ID #0x7f0f00a0` refers to APK resource **`@string/theme` (0x7f0f00a0)**. Entry exists **only for `uiMode=0x20` (night configuration)**, value is string **`night`**. The baseline/default string table has this entry **absent**, and no day entry supplies it. Therefore looking up this resource under day UI mode can cause this exact missing-string exception. This explains the *resource exception* without proving any causal influence on missing `CarConfigUtil.init` or Fragrance UI.
- **HYPOTHESIS:** failed and successful runs may have different effective `uiMode` at moment of `view/b.y0()` resource lookup; inspect existing logs and resource-use site to test this before any live UI toggles. The earlier failed day/night test already establishes that blindly switching the visual theme does not always make Fragrance appear.
- Physical restore remains pending user output. Do not equate attached RU05 APK with executing a device rollback.


## E10 retry full-boot log analyzed — 2027-01-01 direct evidence

- New complete `RU05_FRAGRANCE_RETRY_LOG.txt`: 198,797 lines, `adb logcat -d -v threadtime`; captures Android boot and active signed RU05 HVAC PID **3788**. User directly reports Fragrance button **absent** after complete reboot; verified active APK SHA256 remains `f7dd31844be3fab910d191cca8545391d5cb213c416950707c3d75f184e13522`.
- **PROVEN backend configuration:** VehicleDevice/property backend at `01-01 03:00:04.348` and again `01-01 20:32:01.913` reads `vehicle.persist.project.ext.configs=b50197b55012513034300000c50a0004800c0010000100050100e10800000000`. `config1[12]=0xC5`, `config50=(C5>>6)&1=1`. No `Fragrance OFF` regression in the persisted backend config.
- **PROVEN process startup:** `20:32:00.283` ActivityManager starts `com.desaysv.svhvac` PID3788; `20:32:00.635` PID3788 `VDB-EXTRA-CarInfoProxy: [init]`; at `20:32:00.859-0.863` its VDConnector connects to VehicleDevice and `CarInfoProxy [onVDConnected] VEHICLE_DEVICE`.
- **NOT OBSERVED:** any `VDB-EXTRA-CarConfigUtil: init` or `[onVDConnected]` from PID3788 in full available capture, nor `event=918905`/native `e0579` subscription attributed to PID3788. There are **44** `event=918905` log lines from other PIDs; native backend records for PID3788 show only empty subscriptions and event 0x207 (519), no e0579. No evidence that this HVAC process loaded `ext.configs`; a VehicleDevice ext-config read at `20:32:01.904` immediately follows another app's event-e0579 subscribe (scenarioengine PID3897), so do not wrongly attribute that read to HVAC PID3788.
- **Repeat anomaly:** `20:32:01.596` PID3788 prints `Resources$NotFoundException: String resource ID #0x7f0f00a0` from `view/b.y0 -> K0 -> O0 -> I0 -> HvacApplication.onCreate`. Exact same resource exception occurred in first failed hot-install PID13304 `11-12 16:20:53.317`; **absent** from successful full HU boot PID7601. This is correlated with failure (2 negative captures vs 1 positive capture), **NOT PROVEN causal** and apparently non-fatal (HVAC remains running). The class and method identity is known but the resource symbol has not been resolved to a concrete string.
- **Result:** this later full HU reboot reproduces the *same process-local initialization discrepancy* seen in failed hot-install despite correct framework C5 setting and identical signed RU05 APK. Earlier success after one full reboot remains true, but **reboot is NOT universally sufficient**. Replacing the HVAC APK again or rewriting the vehicle config without further evidence has no justification.
- **Next safe diagnostic:** off-device investigation of exact `HvacApplication.onCreate` code path vs system boot-class implementation and `view/b.y0` call around missing string ID; no live writes/restarts. A read-only live collection is only warranted if an offline discriminator is identified. Distinguish missing log evidence from proof method never called.

## Current recurrence — 2027-01-01, E10

- **CURRENT:** The exact previously successful signed RU05 HVAC SHA `f7dd31844be3fab910d191cca8545391d5cb213c416950707c3d75f184e13522` is active from `/data/app` (PID snapshot 3788) after reinstall and full reboot; Fragrance button is **absent** this time.
- The previous successful physical Fragrance operation remains PROVEN for that historical live run, but does **not** imply RU05+reboot is repeatably sufficient.
- **Next one safe step:** capture `adb logcat -d -v threadtime` preserving existing buffer, identify HVAC PID3788 `VDB-EXTRA-CarConfigUtil` / `onVDConnected` / event918905, inspect current backend ext.configs byte12. If no startup logs remain, absence alone is inconclusive; further step must be chosen without guessing.
- Avoid writes, reboots, repeated installers or night-mode toggles until this read-only comparison.

## End-to-end operation confirmed — 2026-11-13

- **SUCCESS / PROVEN:** Signed RU05 HVAC on the canonical dealer RU `00.00.02` T1J, after full HU reboot, reveals Fragrance. User confirms populated cartridge UI, functioning controls **and actual physical scent ("пахнет")**.
- **NO MORE LIVE OPERATOR STEP REQUIRED FOR FUNCTIONAL VALIDATION.** Avoid unnecessary reboot, reinstall, uiMode change or VDBus/config writes; preserve the working configuration and logs.
- Remaining optional technical research (offline) is exact causal divergence between hot-install failure (no HVAC-PID CarConfigUtil init log) and successful cold boot (init/subscribe/C5), and whether a native RU02-specific backend mechanism can expose Fragrance without RU05. Do not overstate the reboot as universally sufficient.

## Live operator confirmation: cartridges and Fragrance controls — 2026-11-12

- **PROVEN:** After full HU reboot with verified signed RU05 HVAC, user directly confirms `Картриджи видны, все управляется`. This verifies the displayed cartridge interface and responsiveness of controls, beyond simply making the Fragrance button visible.
- **OPEN:** Whether physical scent is emitted; user has not explicitly confirmed that, nor the repeatability of this result on subsequent boots.
- Preserve the working installation. No reinstall, reboot, blind VDBus writes or more night-mode toggles.
- **One optional natural next step:** confirm whether scent actually comes from the diffuser during standard UI operation. Otherwise pursue only offline root-cause comparison between failed hot-install and successful cold-boot CarConfigUtil initialization.

## Updated priority after SUCCESS log analysis — 2026-11-12

- **COMPLETE/PROVEN:** RU05 confirmed running by SHA and PID7601 after full HU reboot; Fragrance button appears.
- **COMPLETE/PROVEN:** Successful boot captured and compared with hot-install failure. At 17:05:35.048 RU05 PID7601 logged `CarConfigUtil.init`; at .113 `onVDConnected`; at .114 subscribed to 918905; at .123–.126 VehicleDevice read `vehicle.persist.project.ext.configs` ending in C5 at byte12 (config50=1). `CarInfoProxy.init` happened at .152.
- Failed PID13304 launched UI and `CarInfoProxy` but did not log CarConfigUtil init, onVDConnected or own 918905 subscription; its early vehicle `get(e0006)` at 16:20:53.233 read `vehicle.persist.project.pn` only. A post-install `Resources$NotFoundException` was absent from success boot.
- **LIKELY:** config initialization ordering/path explains visible/hidden difference. **OPEN:** exact reason hot-install run lacked CarConfigUtil init trace even though static onCreate calls it; no direct measurement of in-process `mCarConfig1[12]`; no proof of actual fragrance hardware operation.
- **ONE NEXT SAFE STEP:** preserve the successful state; when the user is ready, verify from the existing exposed Fragrance panel whether it opens/responds, without additional reboots, installs, VDBus writes or configuration changes. Treat any test of fragrance hardware separately and avoid assuming equipment is fitted.

## Current objective

SUCCESS UI exposure is proven after HU reboot with signed RU05. Narrow the remaining open question to initialization-path causality and actual fragrance hardware behavior; preserve working state.

## Current state

- Current RU02-generation T1J UI has no proven Fragrance visibility activation path; static HVAC-targeting RRO is absent.
- RU05 T1J has a valid visibility path: `OfflineConfigManager.e()` -> `getConfig(50)==1` -> `VISIBLE(0)` / `INVISIBLE(4)`.
- RU05 maps config50 exactly as `(mCarConfig1[12] >> 6) & 1` and loads the project ext-config through its embedded VDBus stack.
- Late config update does not automatically refresh the existing BottomLayout binding.
- RU05 `view/b.t1()` rebuilds the main/bottom DataBinding tree in the same process.
- Exact configuration-change path is proven:
  `onConfigurationChanged()` -> private `b()` -> if shown `d1(false)` -> handler message -> `I0(context)` -> `L0()` -> `t1()` -> fresh BottomLayout binding.
- `onConfigurationChanged()` enters this rebuild when language changes or `(uiMode & 0x30)` changes.
- Historical direct live evidence: while signed RU05 HVAC was installed on the running canonical vehicle, the user manually switched HU quick-shade day/night/auto modes and Fragrance did not appear.
- That historical test did not capture whether the shade switch actually changed Android `uiMode & 0x30`, triggered the exact rebuild, preserved the same PID, or occurred after RU05 `getConfig(50)` became `1`.

### Updated live state, 2026-11-12

- DONE: exact RU05 APK identity (SHA), PID 13304, backend ext config byte12=C5/ID50=1; 297,718-line logcat analyzed.
- DONE: at 16:26:00 Android night-mode changed from 16 to 32; same RU05 PID ran `HvacApplication.onConfigurationChanged -> b()` and its Handler branch. Repeating an uninstrumented night toggle is unnecessary.
- NOT YET PROVEN: RU05's own in-process `mCarConfig1[12]` / `OfflineConfigManager.e()=true`. C5 backend request at 16:20:59 belongs to unrelated log uploader process PID 13373.
- NOT YET OBSERVED: UI Fragrance visibility after the 16:26 refresh. Ask for a direct visual observation first; do not assume it stayed hidden or appeared from log alone.
- If hidden, shift next targeted diagnostic toward RU05 `CarConfigUtil/EolConfig` class-loading and actual getConfig(50) runtime path before any additional UI/theme tests. Static source says init should happen; `VDB-EXTRA-CarConfigUtil` lines absent specifically from PID 13304 while other clients log them, but absence is inconclusive.
- Also record nonfatal RU05 `Resources$NotFoundException` 0x7f0f00a0 in `view/b.I0` as separate runtime anomaly; do not assign root cause yet.

### Live result update — 2026-11-12

- Operator confirms **Fragrance still absent** after the real 16:26:00 Android day/night event handled by signed RU05 HVAC PID13304. No more blind uiMode toggling; it did not solve the problem.
- Most promising new distinction: exact RU05 APK `CarConfigUtil.init` unconditionally logs tag `VDB-EXTRA-CarConfigUtil`, but PID13304 did not emit it at startup, whereas CarInfoProxy and other VDBus logs are present. Investigate shared framework class loading rather than assuming process-local config50=1.
- **One next read-only step:** retrieve `BOOTCLASSPATH` and `dumpsys package com.desaysv.svhvac` library details to assess whether framework `vdbus_extra.jar` can supersede APK-embedded classes. Then decide any next probe based on evidence; no writes/reboots/config mutations.

### Next distinction — duplicate-class collision PROVEN 2026-11-12

- Pulled live boot JAR and parsed 74 DEX class definitions. `CarConfigUtil`, `EolConfig`, `CarInfoProxy`, and related classes duplicate RU05 APK FQCNs; under standard Android boot-class resolution the framework implementation wins.
- Both available RU02 decompile and RU05 smali begin `CarConfigUtil.init` with the same info log and keep config50 byte12 bit6; class overlap alone is not the cause of missing log or missing UI.
- **NEXT:** offline inspect the exact application init and class-resolution path, and seek a safe process-local config50 read; do not repeat night-mode/reinstall experiments.

### 2026-11-12 direct offline analysis: live RU02 `vdbus_extra.jar` — PROVEN

- Live pull `/system/framework/vdbus_extra.jar` has 111,020 bytes, SHA256 `48c9eae627c738a08ff06086d2784162ae3859ad644d6e9a401f42c266356bea`; archive contains `classes.dex` with 74 class definitions.
- Actual parsed class-def table (not merely incidental strings) contains `Lcom/desaysv/ivi/extra/project/carconfig/CarConfigUtil;`, `EolConfig;`, `Constants;`, `ReserveConfigConstants;`, plus `Lcom/desaysv/ivi/extra/project/carinfo/proxy/CarInfoProxy;`. RU05 HVAC packaged the same fully qualified class definitions.
- The device's BOOTCLASSPATH includes this JAR. Under normal Android parent-first PathClassLoader delegation, the boot classes win over same-name RU05 APK classes, so replacing the HVAC APK by RU05 does not replace those carconfig implementations. This is a **PROVEN class-identity collision / boot precedence**, not proof of a different ID50 result.
- Previously retrieved RU02 framework decompile and the RU05 embedded smali both show `CarConfigUtil.init(Context)` begins with `Log.i("VDB-EXTRA-CarConfigUtil","init")`; their `getConfig(50)` paths retain `EolConfig` byte12 bit6. Therefore simply finding shadowed classes does **not** explain the missing HVAC PID13304 CarConfigUtil init log or prove config50=0.
- Cross-check of full 2026-11-12 live log: HVAC PID13304 has `VDB-EXTRA-CarInfoProxy [init]` and successful VDBus vehicle-device binding, but **no** `VDB-EXTRA-CarConfigUtil` info log or `addSubscribe event=918905` attributable to that PID. This supports a still-OPEN discrepancy in HVAC application config initialization; do not turn log absence into proof of no calls.
- A separate nonfatal `Resources$NotFoundException` occurs at RU05 `view/b.y0` after its Application onCreate began; its connection to Fragrance remains unproven.
- **Next approach:** offline compare runtime-relevant call path and system JAR method bodies against RU05/HvacApplication startup and decide a safe *read-only* discriminator. No blind in-car writes, APK patching, or repeat uiMode toggles.

## Next step

Vehicle is now available. As of 2026-11-12 live evidence, exact RU05 signed APK SHA matches `f7dd31844be3fab910d191cca8545391d5cb213c416950707c3d75f184e13522`, active `/data/app/.../base.apk`, PID snapshot `13304`. Stock 2026 HVAC stays at `/product/app/SVHvac`. **Identity/PID step complete.**

Current one read-only step: capture existing `adb logcat -d -v time` without clearing buffers, killing process, or changing uiMode. Filter `VDB-EXTRA-EolConfig`, `[loadConfig] carConfig1`, `VDB-EXTRA-CarConfigUtil`, `isFragranceExist`, `PROJECT_VEHICLE_PROPERTY_CONFIG_UPDATE`, and `onVDConnected`; then interpret RU05 `config1[12]` bit6 if present. Missing historical log lines are inconclusive.

After confirming config, capture current Android night/uiMode state and focused logcat filters for `onConfigurationChanged`, `destoryAndReshow`, `destroyHvac`, `HvacContentView init`, and `isFragranceExist`.

Only after that evidence is live, toggle Android night mode once through ADB and observe:

- whether PID remains unchanged;
- whether the exact configuration rebuild chain runs;
- whether fresh binding logs `isFragranceExist=true`;
- whether the Fragrance entry becomes visible.

Interpretation:

- rebuild executes + same PID + `isFragranceExist=true` + button appears -> no-patch RU05 workaround proven;
- rebuild executes + same PID + `isFragranceExist=true` + button absent -> stale-binding workaround disproven; reopen only RU05 runtime binding/UI path;
- rebuild executes but `isFragranceExist=false` -> investigate RU05 runtime config/class-loading path;
- shade control does not produce the same Android configuration-change logs -> prior manual day/night/auto observation does not test this mechanism.

Do not install additional RU05 components, patch Desay APKs, or blind-write VDBus/properties.
