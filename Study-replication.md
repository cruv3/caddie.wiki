# Study replication

The thesis protocol compares C1, C2, and C3 on the same planned tasks and
controlled error variants. The six measured tasks use predefined native
execution, rather than model-selected actions. Free normal-mode practice
separately depends on the configured model service.

## Prepare the apparatus

Use the explicit study distribution, seven resettable task apps, and Training
Sandbox. The ordinary installer only installs normal Caddie.

```powershell
./scripts/install-study-fixtures.ps1 -IncludeStudyFixtures
adb install -r app/build/outputs/apk/study/debug/app-study-debug.apk
```

The helper builds the study APK and installs the fixtures; install the study
APK separately as shown. For multiple devices, add `-Serial <serial>` to the
helper and `-s <serial>` to ADB. Enable required Android permissions and
**Study-Portal hosten** on the study phone. Restrict port 8787 to the investigator
and study phone through Tailscale ACLs before opening the displayed address.
The deployed portal has no moderator PIN; network access conveys investigator
access. Do not expose it to an unrestricted tailnet or the public internet.

## Repeat the protocol

1. Prepare and reset the device, fixtures, portal, permissions, and network.
   Check the external Google Maps surface separately.
2. Complete a synthetic **Test** rehearsal covering consent, all six tasks,
   all three conditions, questionnaires, reset, and separate exports. Keep its
   records out of the participant dataset. Use physical touch to verify C3;
   an ADB-injected tap is not evidence of participant touch intervention.
3. Create pseudonymous **Live** sessions, obtain consent, and fill one complete
   18-slot allocation block without changing assigned orders or errors. The
   final thesis cohort was P02–P19; the current parser accepts positive P-numbers
   beyond P18 and repeats the balanced block.
4. Run free normal-mode practice, then prepare, reset, arm, brief, and execute
   each of the six assigned measured trials. Complete each task questionnaire
   and the required reset before advancing.
5. Complete post-block instruments, rankings, final questions, interview, and
   debrief according to the study workflow.
6. Export research records separately from consent and course-bonus identity
   records. Hand them off for analysis through an access-controlled process.

## Reproduction boundaries

The repository contains the task specs, allocation code, native portal
instruments, fixture reset code, and export implementation. It contains no
participant dataset. The thesis package separately supplies the analysis files
and RQ2 codebook. Document the Android, fixture, Maps, and normal-mode model
configuration for each replication.

- [Current operator guide](https://github.com/cruv3/caddie/blob/main/docs/study-control-operator-guide.md)
- [Research build and artifact guide](https://github.com/cruv3/caddie/blob/main/research/README.md)
- [Operator guide at the thesis-linked commit](https://github.com/cruv3/caddie/blob/ea2341c13432a97b24bcf9003b381a0835fdcaa2/docs/study-control-operator-guide.md)

The immutable thesis-linked guide preserves historical provenance. Its older
installation and participant-ID wording must be interpreted alongside the
thesis and current guide.
