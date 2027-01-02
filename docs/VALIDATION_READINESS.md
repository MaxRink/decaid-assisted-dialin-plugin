# What is ready, and what still needs validation

The software can be tested without coffee hardware. That does not establish a
physical grinder’s calibration or prove that a recommendation improves a drink.

| Work | Current evidence | What completes it |
|---|---|---|
| Plugin packaging and installation | Minimal ZIP, manifest parser and real pinned host runtime in CI | A matching GitHub release with one tested ZIP |
| Beginner and expert UI | Chromium, Firefox, WebKit and mobile synthetic journeys | Retain the browser matrix on every release |
| Live grinder observation and provenance display | Read-only opaque observation endpoint is implemented and covered with available/unavailable/stale mock cases. Upstream immutable shot capture/provenance [#974](https://github.com/decentespresso/decaid/issues/974) is completed; the plugin reads the saved shot workflow snapshot first and labels plugin-local links separately | Physical trials below; plugin-local save-time links remain supplemental, not host-attested device identity |
| Streamline navigation and history actions | Native extension URL is available and upstream [PR #100](https://github.com/decentespresso/streamline-js/pull/100) has landed | Retain the browser matrix and verify the installed extension contract on each release |
| Old shots with incomplete context | Explicit per-shot confirmation or abstention | Owner confirmation of the actual historical facts; never copy today’s setup backwards |
| Grinder-specific response | Owner-confirmed native units and bounded suggestions | Individual grinder/burr/zero calibration and controlled physical shots |
| Optional mechanical estimates | Manufacturer dial references and clearly marked sensitivity assumptions; explicit owner step and bounds | Individual physical mapping validation; never convert an estimate into owner calibration |
| Research collection | Minimized local archive, opt-in HTTPS sending, private retained records and corrections | Deploy a collector you control; validate its DNS/TLS and retention operationally |
| Manufacturer photographs | Links to original sources; original packaged schematics | Exact reusable licence for each image, attribution and model verification |

## A hardware-free release check

Run the required CI matrix: Node 22/24/26, package regression tests, deterministic
algorithm replay and graphs, all browser journeys, the collector deployment-image
smoke test, and the upstream Decaid main package
parser plus QuickJS/API/storage tests. Missing taste, native clocks, calibration,
bean context or matched settings must produce a visible abstention. Changing a
current setting cannot change the meaning of a saved shot. The simulation uses
the shipped algorithms; fictional practice observations are labelled and cannot
be presented as calibration measurements.

E64’s separate CI uses a grinder mock and the actual Linux app/host. Skale’s
separate CI uses fake GATT and the host/settings browser. These cover protocol,
instance/session lifecycle, errors and credential redaction without real devices.
They do not prove a particular device firmware or Bluetooth environment works.

## A physical validation session

1. Identify the individual grinder, burr set and replacement/calibration epoch.
   Record its actual native units, usable limits and the owner-confirmed finer
   direction. DF54/DF64 marks and E64 micrometres are different coordinates;
   micrometres of adjustment do not establish coffee particle size.
2. Record the bean and batch, roast date/level when known, recipe/profile,
   basket, dose, measured output, brew temperature and tasting conditions.
   Keep these comparable across the shots used to estimate grind response.
3. Measure repeated shots at safe small owner-selected changes. Retain the
   saved traces, explicit timing clock, feedback and actual setting used. Record
   puck preparation or other changes as possible confounders. Do not diagnose
   channeling from a flow feature alone.
4. Hold out later shots when checking the recommendation. Report the setting
   suggested, observed time/flow/yield and the user’s sensory result, including
   failures and abstentions. A useful software replay is not a physical trial.
5. Store evidence with a grinder/burr/epoch identity and source. Do not transfer
   that calibration to another grinder, replace unknown observations with
   targets, or assign a recovered firmware algorithm to a model without evidence.

There is no universal minimum sample count or transferable dial response claimed
here. Until a physical trial exists, the UI describes a conditional experiment
and uses owner-confirmed bounds; it does not advertise validated efficacy.

## Live observation versus immutable shot evidence

The plugin may display the current read-only grinder observation from [#973](https://github.com/decentespresso/decaid/issues/973) when the host reports a validated opaque setting. The value is labelled as live provenance and is never used to rewrite an older shot or converted into micrometres.

Upstream [#974](https://github.com/decentespresso/decaid/issues/974) is completed: when a shot is stored, Decaid detaches the active workflow into the shot record, including `grinderId`, `grinderModel`, `grinderBurrs`, `grinderSetting`, optional `grinderRpm` and namespaced `extras`. The plugin treats that saved workflow snapshot as the primary grinder record (`grinderSettingSource: "workflow-snapshot"` and the snapshot's `lastGrind`). It reads `grinderRpm` only from the saved workflow, never from a live connection.

The plugin also keeps supplemental plugin-local provenance in plugin storage (`grinderObservations.v1`, at most 500 shots): a live setting observed at `shotStored`, and a grind linked by timestamp from the connected grinder plugin's read-only `grind-events`. These are labelled `recorded-live-observation` or `linkedGrind`, are used only to fill missing values on older shots, and are never presented as host-attested proof that the connected grinder prepared the dose. They are bounded, may be absent after reinstall or on another device, and are not part of Decaid's own shot export/import. A shot's own snapshot values and operator confirmations always win.

Existing plugin tests cover available/unavailable/stale observations, snapshot precedence over plugin links, failed-grind rejection, one-grind-per-shot linking, late grind-log refresh, and legacy record restoration (`test/live-grinder.test.js`, `test/grinder-link.test.js`, `test/grinder-instances.test.js`). Export/import and backup/restore of the workflow snapshot, including `grinderRpm` and `extras`, are upstream Decaid acceptance tests; the plugin writes only its namespaced `context.extras` keys and never rewrites stored shots.

## Remaining acceptance work

This checklist mirrors the tracker issue. Only the software parts are testable
without hardware; the rest are listed so they are not mistaken for validated.

| Item | Status | What is still needed |
| --- | --- | --- |
| Upstream immutable shot capture/provenance [#974](https://github.com/decentespresso/decaid/issues/974) and plugin adaptation | Software complete for the plugin: reads the saved workflow snapshot first, plus bounded labelled fallbacks | Upstream Decaid export/import round-trip acceptance; physical trials below |
| Self-signed TLS trust support [#979](https://github.com/decentespresso/decaid/issues/979) | Upstream proposal, planned for 0.10.0; E64 plugin uses per-instance `certSha256` pinning meanwhile | Upstream host contract and physical-device validation; plugins must not bypass platform certificate validation |
| Reliable plugin KV acknowledgments and bounded lifecycle handling [#994](https://github.com/decentespresso/decaid/issues/994) | Open upstream; Skale bounds its own waits and fails closed | Upstream host storage contract; an unresolved host KV operation can still block host reload |
| Stable releases published from validated main | v0.8.4 is published with matching archive | None for this item; keep release archives recorded |
| Physical grinder/burr/owner-zero trials and profile-specific efficacy checks | **Not performed** | Manual hardware trials following the session below on each individual grinder and burr set |
| Grinder motor RPM protocol evidence before publishing RPM | **Not established** | Hardware protocol capture or manufacturer evidence; existing fan telemetry is not grinder RPM and live `observedRpm` is display-only |
| Exact photograph reuse licences before packaging manufacturer images | **Unresolved** for manufacturer photographs | Manual licence verification, attribution and model check; keep using the original offline schematics |
| Monitoring image advisory applicability before production | Documented and tracked in [#20](https://github.com/MaxRink/decaid-assisted-dialin-plugin/issues/20); residual upstream findings remain | Upstream image rebuilds or an explicitly accepted deployment decision; see [RESEARCH_METRICS.md](RESEARCH_METRICS.md) |

## When the upstream shot-evidence contract changes

If the #974 contract changes, update the plugin adapter in one reviewed change.
Keep tests for absent/old records, intended versus observed values, units and
provenance, unavailable/stale device state, explicit manual confirmation,
same-ID reconnect, changed selected grinder, delayed callbacks, calibration
changes and export/import round trips. The dose-to-shot capture association
must follow the accepted contract; querying whichever live grinder happens to be
connected at shot-save time is not sufficient.
