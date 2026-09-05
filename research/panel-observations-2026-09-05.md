# Panel observations — 2026-09-05

Reader: Format researchers and show authors. Question: What did the panel edits and output checks establish, and what remains untested?

[Repository README](../README.md) · [Evidence ledger](evidence.md) · [Specification](../SPEC.md#preset-pad-color)

## Scope and provenance

W1 Mk1, firmware **2.0.19**, macOS; serial withheld. Project reads and managed
writes used the local USB client, not WTOOLS. The later show was manually
reopened by the operator before the live-output tests. Four 16-channel moving
heads occupied addresses 1, 17, 33 and 49 in group A. Twelve 10-channel PARs
occupied addresses 100 through 210 in steps of ten, six in B and six in C.
The initial bench observations were made without fixtures connected. Later
venue sections include operator reports with the fixtures installed; USB-DMX
measurements and optical reports remain separate evidence.

This is a **retrospective record of interactive show work**, not a claim that
its measurements had committed predictions beforehand. Preserve that limitation.
The isolated RED-to-AUTO pair supports a single-field attribution; native batch
edits and compound show deployments do not become single-variable experiments
because they are documented together. The tempo-control prediction below was
committed before its follow-up capture; the requested panel settings still
need confirmation because that capture did not isolate the intended change.

The original projects, profiles, photos, full USB output and session details
remain local and ignored. A neutral, hash-indexed copy is frozen under
`.wolfmix-state/research/2026-09-05-panel/`; its private manifest maps artifact
names to original paths. Attached photos were copied out of temporary storage.
No real show, group, profile or device identifier is published here.

## PANEL-01 — preset field 4 is the button color

The operator first changed the existing preset with id 4 from CYAN to RED,
then RED to AUTO, capturing and saving on the panel. The second pair is clean:
`red.wpj` versus `auto.wpj` changes record 165 only, and the only decoded
preset-field difference is `(id 4, field 4, 1, 254)`. Other records and the
other preset fields are identical. Container version and integrity bytes are
not counted as independent payload changes.

**Validated attribution:** `165.f4` stores PRESET EDIT's matrix-button COLOR.
RED is 1 and AUTO is 254 in the isolated pair; the earlier CYAN observation is
8. The old permission-mask interpretation of F4-03 is retracted. Its exported
mapping is retained only for compatibility; the implication assertion had
already been withdrawn after EXP-06. The codec's existing key
`engine_permissions` is a legacy misnomer and is not renamed in this change.

Generated projects containing AUTO and then fixed button colors were stored and
read back through the managed path. The operator reported AUTO cycling between
scene colors and found it unreadable for navigation. That is an operator
preference, not a firmware defect. It matches the manual's AUTO behavior and
must not be confused with Color FX output.

Recheck locally with the existing tools:

```bash
python3 tools/wpj_diff.py .wolfmix-state/research/2026-09-05-panel/red.wpj .wolfmix-state/research/2026-09-05-panel/auto.wpj
```

## PANEL-02 — the native named-color batch

The operator assigned the twenty available named colors in order to the first
twenty preset pads and supplied both a photograph and the UI list. In
`color-enum.wpj`, id 0 omits field 4; ids 1 through 19 explicitly contain
values 1 through 19. The full mapping is in [SPEC](../SPEC.md#preset-pad-color).
The operator's list numbered the dash first, so **its list numbers are not wire
values**. Native Amber is absent in this save; do not manufacture an explicit
zero or collapse absence in a decoder. A separate PRESET EDIT photograph shows
the dash against field value 255.

Status: **observed native enum**, one batch on one controller. The twenty
assignments are not twenty independent differentials. Unknown enum values remain
unnamed. The dash does not mean AUTO: AUTO is the isolated value 254.

## PANEL-03 — static color labels are not fixed by slot

The PAR palette photograph shows Amber at both the first pad and pad 16, the
upper-right pad. Pad 16 contained `R255 G105 B8 W64`; a copied donor slot had
been incorrectly described as Coral. Other historical palettes contained
`R255 G127 B80` at that slot. This refutes SPEC's claim that the labels are
firmware constants **tied to the slot index**. Record 140 still has no name
field; how the firmware chooses a label from a custom mixture is not established.

Both PAR groups' pad 16 were restored by copying the complete historical
`R255 G127 B80` pad, preserving the first Amber pad. Subsequent output is recorded
in PANEL-04. A donor slot index alone is not evidence of its current color, and
an RGB mixture must not be inferred from a displayed name alone.

## PANEL-04 — warm filter, Amber and PAR Coral output

An existing direct override had used moving-head color channel 9 value 43 for
the operator's warm-white filter and 93 for Amber. The revised embedded profile
maps Coral to 40-47 and Amber to 88-95. These ranges contain the historical
overrides. After manual reopen and operator cue selection, USB captures gave:

| Selection | All four head CH9 | Other relevant output |
|---|---|---|
| Coral / warm filter | 40 | All twelve PARs: RGB 76/37/23 at the cue's reduced level; head shutter 241, dimmer 100 |
| Amber | 88 | Same color byte on all four heads; head shutter 241, dimmer 153 |

These observations corroborate use of the same wheel **band**, not equality
with the previous midpoint byte. The firmware's chosen start-of-band value
must not be misdiagnosed as the wrong filter. The PAR capture is consistent
with the restored Coral mix scaled by the group level; it does not measure the
physical shade or color calibration.

The operator's earlier first-head-only blackout symptom was not reproduced in
these snapshots. This does **not** prove firmware 2.0.19 fixes the reported
2.0.18 bug: there was no controlled version comparison, patch-mutation
reproduction or connected-fixture test. The four heads shared shutter and
dimmer output in the samples, which is the narrower result retained here.

## PANEL-05 — native Move Sequence and bottom placement

The operator selected Move FX1's Sequence and bottom placement together on
preset id 5, then recaptured it and saved. `native-move.wpj` contains:

```text
bpm_division: 3
effect_position: [5]
effect: 7
speed: 40
```

Prior effect 3 and placement [1] changed, while other properties were reset or
omitted as well.
**Observed:** Sequence corresponds to effect 7 and bottom placement to [5] in
this capture. It is not an isolated validation of either enum, nor evidence for
the names of the other eight framing positions. The native omission of other
properties must not be read as proof they are zero.

## PANEL-06 — generated movement and engine-bank acceptance

A private generated project changed only record 165, group A's record-150
palette and record 155. It retained all fixture/profile records, static colors,
gobos and unknown records. It passed 24 structural identities, an identical
patch rebuild and the 22 hardware-free checks, including 88 boundary tests.
Managed upload/readback passed before and after restart; the operator then
manually reopened it and selected preset id 15.

The project assigned A to Move FX2 and B/C to Color FX1/FX2. Its one shared
Move sequence used eight position indexes `[15,16,17,18,15,19,17,15]`; three
Beam segment sequences were stored too. In **91 sampled DMX frames over about
18 seconds**, all four heads changed pan and tilt. Tilt stayed between 2621
and 6510 in 16-bit output, consistent with the low path. Every sampled head
shutter was 241, dimmer 220, color wheel 0 and reset channel 0.

This is **observed compound downstream acceptance** of a generated Move FX2
cue. It does not independently validate size, phase, fan, position framing,
every step or every bank selector. Beam-sequence playback was not measured.
Head dimmer stability during one running cue does not prove every transition
or manual override is free of mechanical movement.

The Color FX portion **failed runtime acceptance**: each responding PAR had
only two RGB states (one dark), and two PARs stayed dark across the sample.
Do not describe both Color banks as verified merely because their selectors
were stored. PANEL-07 records the unresolved cause and next control.

## PANEL-07 — unresolved tempo and Music Break control

The generated Color/Beam settings use the inherited `speed_source = 2`
Audio/BPM label. The stalled color trace admits multiple explanations:

- the enum labels may identify the wrong sync source;
- the internal/external BPM clock may be paused or not advancing;
- Music Break may pause the effects in the silent bench environment;
- another active state or an FX setting may be responsible.

The operator was asked to select the **musical-note BPM** mode on Color FX1,
set internal BPM to 120, turn **Music Break OFF**, recapture preset id 15 and
save. After requesting clarification between microphone and musical-note
modes, the operator reported completion. The saved project was downloaded and
a second 91-frame series was captured over about 18 seconds.

Prediction to test: a changed `speed_source` would challenge the inherited
enum; an unchanged value with progressing output would leave that reading
standing and shift attention to the clock or Music Break. Multiple controls
are being changed, so resumed output alone cannot isolate the root cause.
The native save leaves **both Color FX submessages unchanged**, including
`speed_source = 2`. The only added nonzero FX property is instead
`move_fx1.speed_source = 2` on preset id 15; that cue assigns group A to
Move FX2. Record 150 and record 165 also omit previously explicit zero values,
and reorder some FX fields. The fixture records and other records are unchanged.
These omissions are recorded as omissions, not a new general default rule.

The new series still fails Color FX runtime acceptance. PAR addresses 110 and
200 have zero RGB throughout; each other PAR has only two RGB states, including
zero. All twelve PAR dimmer channels remain 255. Their white, amber and UV
channels are also zero throughout. All four heads continue moving, with
shutter 241, dimmer 220, color wheel 0 and reset 0 throughout the samples.

This does **not** establish a corrected Color sync enum or prove the requested
120 BPM / Music Break OFF state was applied at capture time. In a subsequent
panel read, the operator reported **musical note, 120, Internal, Music Break
OFF**. This is an operator-reported current state, not a synchronized screen
capture of the earlier series. Preserve the failed acceptance result; no
further project revision was deployed. PANEL-09 records the next control.

The official manual distinguishes Clock, BPM and Audio Pulse, allows a manually
set/tapped BPM, and says Music Break pauses effects when the microphone or line
input detects a break. The musical-note mode does not require an external
Ableton connection. These are documentation facts, not measurements of the
controller's currently selected settings.

## PANEL-08 — fixture constraints and historical correction context

The operator confirmed CH7 strobe start **75** and CH8 dimmer start **61** for
one owned moving-head profile. Supplied profiles used 75/69; an older operator
DMX sheet had used 1/61. The operator explicitly retained 75 and corrected 61.
The dimmer is reported to be a mechanical beam-obscuring plate. These are
**operator-reported constraints**, not new threshold measurements from this
session. The supplied corrected profile was explicitly untested.

A private revision aligned the mode/global dimmer and strobe definitions and
the corresponding prism definitions while preserving unknown content. The
embedded show's patch was rebuilt and checked. Standalone SSL2 import and
physical behavior remain untested. The private fixture files are retained by
hash below, not committed.

A historical assistant conversation inspected during this task had itself
retracted a prism diagnosis after discovering that its DMX comparison used the
wrong loaded project. Its claimed encoder-rounding explanation must not be
reintroduced as a result of this session. This is historical context, not a
new prism experiment. The existing dot motif remains gobo palette index 9,
image id 345, physical channel 11 range 70-76, consistent with the previously
measured palette mapping.

## PANEL-09 — prospective single-bank Clock control

After the PANEL-07 panel report, the operator was asked to change only Color
FX1 on preset id 15 to Clock at 30 percent, leaving Color FX2 unchanged,
recapture the preset and save. This prediction is recorded before measurement.

Compare both native Color FX envelopes and all other changed fields with
`native-bpm.wpj`, then capture a time series. If only B progresses while C
remains stalled, the result supports a sync-dependent difference. If neither
progresses, the cause remains outside this simple sync comparison. If both
progress, inspect other changes and global state rather than attributing both
walls to the one-bank edit. A changed submessage in a different engine would
prevent the intended single-bank attribution. No enum or project change is
accepted before those observations.

**Outcome:** the operator reported completion. Relative to `native-bpm.wpj`,
`native-clock.wpj` again leaves both Color FX envelopes unchanged. Preset id
15's Move FX1 instead loses `speed_source = 2`, leaving that field absent.
All sixteen fixture entries in record 115 also gain `f6 = 15`; this observation
does not assign that field a meaning. Other records are unchanged.

The third 91-frame series still shows only zero plus one nonzero RGB state on
each responding PAR; addresses 120 and 190 remain RGB zero. All four heads
move with shutter 241, dimmer 220, color wheel 0 and reset 0 throughout.
The planned Color FX1 Clock versus Color FX2 BPM comparison was therefore
**not realized** in the saved envelopes. Neither a sync enum correction nor a
Color runtime acceptance follows. A Color FX1 screen photograph was requested
to reconcile the reported panel operation with the decoded engine.

**Operator correction:** the operator then explicitly confirmed having made
all previous sync edits on **Move FX**, not Color FX. This resolves the
reported-operation mismatch without changing the codec schema. It does not
explain the stalled Color output.

The operator subsequently selected Color FX1's musical-note mode and speed
1/2, recaptured preset id 15 and saved. `native-color-bpm.wpj` has the same
record payloads as `native-clock.wpj`: both Color FX envelopes still carry
source 2 and division 4. The active mask is `[6]`, with bank selectors
`[0,0,1,0,0,0,0,0]`: B uses FX1, C uses FX2, A has no Color FX enabled.
The subsequent 90-frame series again has two RGB-zero PARs (110 and 200),
with only zero plus one nonzero RGB on every other PAR. The four head shutter
and dimmer channels remain 241 and 220 throughout while pan/tilt change.
This supplies an operator-reported Color BPM observation, not an isolated
sync differential or successful Color playback acceptance.

**Prospective repeat:** the operator was asked to repeat the Clock/30-percent
control on the actual **Color FX page 1**, retaining B alone on FX1 and C on
unchanged FX2, then recapture and save. The original one-bank predictions
above remain in force. Compare against `native-color-bpm.wpj`; record any
additional changes before assigning the output difference to the sync mode.

**Actual Color Clock outcome:** `native-color-clock.wpj` changes only record
165, preset id 15, Color FX1: `speed_source = 2` becomes absent. Every other
record payload and preset property is unchanged. The operator-selected
musical-note / Clock transition therefore has a clean native differential;
absence is retained rather than converted to an explicit zero.

In the following 91-frame series, all six B PARs have 12-14 distinct RGB
states, each reaching a total RGB level of 230. C retains only 2-3 RGB states
per PAR, including zero. All heads move with shutter 241, dimmer 220, wheel 0
and reset 0 throughout. This supports a sync-dependent progression difference
in the tested state, with successful B Color FX1 progression in Clock mode;
it does not establish the cause of the stalled BPM path or accept every cue.
A subsequent settings read reports engine enabled, external sync disabled,
USB DMX initially disabled and no unsaved project change. These settings do
not expose the BPM value or Music Break state.

## PANEL-10 — prospective TAP control

Keep the current preset active with B Color FX1 in Clock and C Color FX2 in
the unchanged musical-note mode. Ask the operator to tap BPM TAP four times
at roughly half-second intervals, then leave the effects running. The manual
says repeated taps calculate BPM and a new tap can resynchronize phase.

Prediction: if C starts progressing after tapping while B keeps progressing,
the clock state is implicated, without establishing why it was previously
stalled. If C remains stalled, do not change the sync enum or declare BPM
broken from this test alone. Capture the next series after operator completion;
no preset rewrite is requested for this control.

**Outcome:** after reported completion, the spaced 89-frame capture shows
12-14 RGB states per B PAR and 6-24 on five C PARs, but C address 200 stays
RGB zero. A justified follow-up uses the existing `dmx_envelope` reader,
enabling USB output once for a continuous 20-second window. It receives
500 frames over 19.952 seconds (25.01 fps). Every PAR's R, G and B channels
varies from 0 to 115; no PAR remains dark throughout this continuous window.
All four head shutters and dimmers remain 241 and 220 while pan/tilt move.
This accepts Color progression on B/Clock and C/BPM in that running state.

The capture methods differ: the earlier private sampler enables and restores
USB output for each sample, with a 150 ms sleep, whereas the envelope reader
keeps streaming enabled. The continuous reader also reports panel mode 0;
the earlier settings read had reported 16. Capture timing and panel state
were not held constant. Consequently, do not attribute the recovery solely
to TAP, diagnose a firmware BPM defect, or treat earlier sparse captures as
proof of sustained physical blackouts. They remain exact descriptions of
their samples. Use continuous capture for subsequent animated-output checks.

## PANEL-11 — prospective native Audio Pulse control

The operator prefers microphone-driven accents on energetic cues. Keep preset
id 15 and B/Color FX1 in Clock, switch only C's Color FX2 to the microphone
Audio Pulse icon, recapture and save, then play rhythmic audio near the
controller during the requested continuous capture.

Compare against `native-color-clock.wpj`. The inherited table predicts source
1 for Audio Pulse, replacing 2 on Color FX2; the native result must decide,
with all collateral changes recorded. Progress with audio supports operation
in that state but does not prove beat detection or synchronization accuracy
without an audio reference and silence control. Retain BPM source 2 and Clock
absence observations independently; do not infer cross-engine encoding solely
from this Color edit.

The operator later prioritized an on-site bulk Audio conversion. The isolated
native Audio probe was not completed before that request. The private generated
revision uses inherited source 1 at its existing correlated status; a generated
save cannot promote that value to native validation. PANEL-12 preserves this
distinction and the new deployment scope.

## PANEL-12 — native venue limits and generated Audio revision

The operator reports four upright heads, displays toward the audience, ordered
by increasing address from right to left. Addresses 1 and 49 are low and should
mostly aim upward; 17 and 33 are high and should mostly aim downward. The
operator calibrated the limits on site and reported satisfaction. The native
save has PAN bounds 139..192 on all four, TILT 38..165 on 1/49 and an absent
lower bound with upper 128 on 17/33. The latter reads as zero under the existing
COV-35 finding; the original omission remains preserved in the file.

These are **native stored values plus operator-reported aiming**, not an
independent geometric proof that every point in the rectangle faces forward.
The mounting report alone would not justify guessing these motor values.

The requested private revision preserves record 106 and every fixture/patch
record byte for byte. It changes only group A's record 150 and record 165:
29 source-2 FX envelopes become source 1, and the earlier temporary Clock
control on preset id 15 Color FX1 becomes source 1 too. Both banks of all
three FX engines are scanned; no source 2 remains. Other Clock effects remain.
Selected moving presets use fan values below 50; two existing reverse-fan
position pads use 38 percent. This is selective horizontal reversal within
the native travel bounds, not a global axis inversion or vertical reversal.

The generated file passes 24 identities and all nine patch rebuild checks.
Native source SHA-256: `78ef992e3f477d8fa4f8b7b909b979fe610282a9e2b9bac7300828362d3f496b`.
Generated SHA-256: `e0668473936b7d6bf3378788ddbbf09a98021193c63c2ecd3c1b88c49bb429d7`.
Managed transfer/readback passed before and after restart. The stored file's
SHA-256 is `58c11782d04944934aec3810935e4ae5cab8635250581be44c4b2843dd89cd2c`;
the container version changes while the transaction verifies record equality.
The operator subsequently confirmed manual reopen, preset id 13 selection and
the requested Color FX1/2 Audio display. This is generated write/read/display
acceptance, not the unperformed native single-variable Audio differential.

A continuous 20-second window receives 495 frames at 24.76 fps. Conservative
16-bit envelopes formed from coarse/fine extrema stay inside every native
PAN/TILT bound. All four heads move and retain dimmer 220; all twelve PARs
show color-channel variation. Shutters range from **240 to 241** on all four
heads, so this run does not establish a constant open shutter. The operator
subsequently confirmed using controls during capture. This is not an isolated
idle-preset test and does not establish a new shutter defect. Front-only
optical coverage and the physical crossing
shape still rely on the on-site operator observation.
Prediction: stored records should survive the managed transaction exactly;
the operator should see Audio on the changed banks after manually reopening.
Continuous output can check motor bounds, but cannot establish optical
front/back coverage without the operator's sweep observation.

## PANEL-13 — beam look and operator-reported prism semantics

The operator reports that nonadjacent color-wheel jumps look poor on the
installed beam heads, and requests mostly open beams, with the original waltz
dot motif and a limited drop accent retained. The current show already has no
Color FX active on group A and exactly one static head color per preset. No
wheel-adjacency enum is inferred from palette order, and no new head Color FX
is introduced. This does not constrain arbitrary static preset changes.

The operator specifically reports the GOBO page's Prism parameter as **0=off,
1=static prism, above1=increasing rotation speed** on this rig. This is an
operator report, not a new native differential or a statement about every
fixture profile. Previous values 30/45/25 must not be described as static
prism strength; they request rotation under this reported behavior.

A private revision changes record165 only: 22 gobo selections become open,
six waltz presets retain the existing dot motif, and one drop retains its gobo.
All six waltz presets use prism1, as do the two remaining prism accents.
The operator also requested more movement: 22 additional presets receive
native-derived Clock Move FX envelopes, taking the animated count from11 to33.
The existing eleven moving cues are preserved, including their custom sequence.
Four display names are updated to
reflect removed motifs, preserving their ids and pad colors. Fixtures, limits,
positions, colors, Audio sources and dimmers remain byte-identical. All24
identities and nine patch checks pass. Generated SHA-256:
`77c222ce50d482538b657e39f0c93f681cb2f19677943e85046f619be08d9661`.

Managed transfer/readback passed before and after restart. Stored SHA-256:
`5378474003ae88efec9fd10655915a3d6882436f31c5cf53d5118ecd701ee99b`.
Post-reopen acceptance is pending. Prediction for preset
id4: the retained dots, inserted prism and stopped rotation should accompany
slow movement within the native travel limits. For id28, the gobo should be
open with the prism inserted and rotation stopped at the profile's stop band.
Compare the emitted physical channels after manual reopen.
Optical acceptance of the static prism still belongs to the operator.

## PANEL-14 — selective head Beam FX and stored Flash accents

The venue operator requests fewer waltz variations, a reusable fallback based
on earlier projects, stored Flash accents, and selective Beam FX to reduce the
amount of simultaneous light from the four powerful heads. This supersedes
the earlier design preference to keep Beam FX entirely off group A; the
mechanical blade and nonadjacent color-wheel constraints still apply.

The latest native save has SHA-256
`bd426539ca30ff683b029f3e93eac090709eb38d6aa1c57f38f565bcdb8bfef4`.
No preset carries a latched Flash slice. Record102 excludes B/C from STROBE
and BLINDER, with strobe speed100. Two native movement envelopes changed,
and record161 item1 gained neutral field `f2=1`. There is no record160.
Do not relabel the new field from this compound save. The operator reports
enabling a fixed focus Live Edit; a subsequent continuous125-frame observation
reads CH13=183 on all four heads. This establishes current output, not where
the encoder value is serialized. Record161 is preserved verbatim.

The private candidate changes records102,155,165 only. It retains two waltz
looks, supplies the earlier fallback movement with a static head filter and
wall Color FX, and assigns hard-cut head Beam FX in19 presets, including two
copies of the fallback. Seven affected wall cues share Beam FX2 on B/C because
Beam FX1 is allocated to A: the controller has two banks, not three. Existing
wall sequence columns and the Move sequence remain unchanged. Three head
segment patterns are added to the existing Beam sequences:

- Sequence1: `1,2,4,8,4,2,1,0`.
- Sequence2: `9,6,9,6`.
- Sequence3: `5,10,5,10,0,5,10,0`.

These are segment masks, not a newly measured fixture-selection schema. Each
active A envelope uses Dimmer, Fade0, Size100 and Phase0. Expected output is
endpoint switching with no programmed intermediate blade positions. Whether
the minimum physically closes the blade, and which head occupies each segment,
must be checked on this rig. A lower simultaneous beam count does not reduce
the peak brightness of an individual beam.

The candidate uses the established five Flash slices: id9 WOLF, id25 STROBE
and SPEED, id27 STROBE, id32 BLINDER, id39 BLACKOUT. Other cues explicitly clear
those slices. STROBE remains head-only at55%; WOLF and BLINDER exclude A,
BLINDER fade-out is index2, SPEED is2x, and physical release modes stay FLASH.
The controller's Include Flash buttons in Preset setting must be enabled.
There is no claim that a stored latched Flash automatically times out; a
preset hold time controls playlist dwell, not manual Flash duration. No SMOKE
state is invented, and no speed ramp is encoded in the global strobe setting.

Focus72% is added as a base fallback to all presets, predicting CH13=183 with
the current profile. Limits, patch, profiles, position offsets and the native
record161 remain byte-identical. Head Color FX stays off; no note/BPM source2
is retained. The two native movement edits are retained on their corresponding
ids, even though one cue is repurposed. Candidate SHA-256:
`f35931cb8db9141f629bea91581432a5d2140b3678608bcf7cde4f196ac2bdcf`.
All24 identities and nine patch checks pass.

**Prospective acceptance, before transfer:** managed store/readback must match
the candidate records. After manual reopen, first recall id3 with controls
untouched and continuously capture DMX. Expect changing head positions inside
the retained limits, alternating dimmer endpoints, stable focus183 and no
strobe. Check the segment membership and dark phases from complete frames,
not independent min/max values alone. Then test a STROBE cue and a clean exit;
confirm group exclusions and that no Flash survives the exit. If the global
setting is disabled, enable it on the panel before judging the preset bytes.
An optical report is still required for the blade's dark state and prism.

Managed transfer subsequently passed, including record readback before and
after restart. Stored SHA-256:
`5c30895e887654990d7b38b56db8a9f6e176837138ec456f011248f6b6e3029e`.
The saved source was re-read unchanged immediately before transfer, with no
unsaved edits. Manual reopen and the prospective output checks remain pending.
The local delivery includes the current project, cue table, operating guide,
source review, unchanged profile and limits, hashes, and this scoped status.

### Beam synchronization follow-up

The operator subsequently requested microphone synchronization for Beam FX.
A minimal follow-up starts from the saved revision above, with no unsaved
device edits. Both Beam bank envelopes in all40 presets use source1, including
inactive banks:60 envelopes change,20 already have that value. Only record165
changes, and a decoded comparison allowing only these source fields is exact.
All24 identities and nine patch checks pass. Candidate SHA-256:
`9a4cff5cdfc4f99ef498ee63db3daebafe284331f7801e2787fdaec0343ab9dc`.

This supersedes the previous Beam Clock choices, preserving movement timing,
patterns, levels, Flash states, focus and venue limits. The manual's Beam FX
page26 describes Audio Pulse from microphone/line input. The source1 mapping
retains its inherited correlated status; this generated change is not an
isolated native measurement. Beam stepping now depends on audio pulses;
continuous movement does not imply continuous intensity stepping in silence.

Before transfer, predict exact managed record readback. After manual reopen
with music present, check the Beam Audio indication and pulse-driven sequence
changes, then the previously pending segment, focus, bounds and Flash checks.
Stored bytes alone cannot establish microphone response or optical closure.

The follow-up managed transfer passed record readback before and after restart.
Stored SHA-256:
`b0e3ec9fee22c6856d3480f209c408bda8ec5f7fd9d3fb65e4adbae66d5a3908`.
The saved source was unchanged immediately before transfer and the device
reported no unsaved edits. Manual reopen and music-pulse acceptance remain
pending. The local delivery and verified archive include the revised sync
description; the previous Clock revision is retained separately.

### Operator-saved texture-page extension

During performance, the operator requested more gobo/prism combinations and
explicitly required the latest native save as the base. The running local
recorder captured that save at21:42:21 UTC, with projectChanged=false and SHA-256
`4264600578bb7586724a54d2ccd70d40e5538aadb0a3babc7b0e36be6d1076a5`.
It includes operator edits to palette/live state and several presets; these
must not be replaced by the earlier generated revision.

An additive candidate preserves the forty native preset entries byte-for-byte
and every record outside165. It appends sixteen cues at ids40–55 using seven
existing named gobo palette slots with prism1, fixed head colors, slower
ambient movement or existing Audio Beam patterns. Original cues, including
operator color-effect choices, remain intact. The names are the saved palette's
labels; they do not add optical evidence. Patterned/prism output is an artistic
response to the operator's harshness report, not a measured intensity limit.
All24 identities and nine patch checks pass. Candidate SHA-256:
`7570bce9d891ca1a011170ecd4bb69ac8a8b87854b99224efed401ea003e7ec0`.

Before any transfer, require a new source comparison and a clear performance
window: the managed deploy restarts the controller and recording currently
owns its USB port. Do not silently interrupt either. Prospective acceptance
is exact native-entry preservation after readback and manual page3 recall,
followed by optical checks of texture, static prism and retained room focus.
The candidate is offline verified; transfer and optical acceptance are pending.

The operator authorized a transfer window and saved again after the dirty-state
guard refused two attempts. No transfer was made on either refusal. The final
native source, now reporting projectChanged=false, has SHA-256
`b53625c3f16d4461d2650bfe19e02d7a18a9ee16870ee4dcdbe69efade31bfb5`.
The same additive recipe was rebuilt from that source; the original forty
entries and every nonpreset record remain byte exact. All structural and patch
checks pass. The final candidate supersedes the earlier offline candidate:
`9623ceda98dd7e30ee3949c8904268c3852d8dbb76e57a6801e66575c7d11013`.
The prospective readback and manual/optical acceptance checks remain unchanged.

Managed transfer of the final candidate passed, including record readback before
and after restart. Stored SHA-256:
`dc717a42cae54caabe6d350d7208ddb712ce0716bffe53c88c9e57d23a15f963`.
The final saved source matched immediately before transfer, with no unsaved
edits reported. The local recorder was resumed in a new segment with its
original scheduled end; earlier segments and the intentional transfer gaps
are retained. Manual reopening and optical acceptance remain pending.

### Texture-page movement-speed follow-up

After the transferred page was tried, the operator found the movement too slow
and explicitly identified travel through the room, not prism rotation. A
minimal follow-up changes only the active group-A Move FX speed in ids40–55:
ambient cues become24–28%, pulse cues34–38%, and dance cues42–46%. Clock sync,
paths, movement size, fan, focus, static prism and all other fields remain
unchanged; the first forty native entries remain byte exact. These are control
settings, not measured angular speeds or a claimed proportional speed ratio.

Source is the preceding stored revision, SHA-256
`dc717a42cae54caabe6d350d7208ddb712ce0716bffe53c88c9e57d23a15f963`.
Candidate SHA-256:
`be58fa22f7adba69a674093fac9ec85770a032ebb6df97a1fcee977356144ebe`.
All24 structural identities and nine patch checks pass. Before transfer,
recheck the saved source and dirty state. Predict only those sixteen speed
changes after managed readback; room movement and comfort remain an optical
acceptance question after manual reopen. Recording must resume after the
transfer with its interruption retained.

The source matched immediately before transfer and projectChanged was false.
Managed record readback passed before and after restart. Stored SHA-256:
`c40c655fc2dc337c813fe3bc0e748d2dd5c5f25b76a1ac3a23a8487c842dd953`.
Recording resumed in another retained segment with the same scheduled end.
Manual reopen and the operator's appraisal of the faster movement remain
pending; stored speed values do not establish the optical result.

## Artifact hashes

Files remain local; these hashes identify the frozen evidence. Photos and
operator reports are separate evidence from generated project bytes.

| Local neutral artifact | SHA-256 |
|---|---|
| `red.wpj` | `a712d6b6793a43da54a54d7fe0f3d62393a04f0d740383bd72be159584e38ca8` |
| `auto.wpj` | `0d15728110288894526d56cb8777657eee16c1e16a8d80f708680e70a746ba43` |
| `color-enum.wpj` | `f6ebf4d79024673302bf0efac9bf4d98fc63d17c06064e422b0633e194ec8955` |
| `palette-before.wpj` | `ad1701c6cc141fd58b23f831ca8e3e9f176ce69f968867c6e9d9211f98fd2614` |
| `palette-after.wpj` | `602bcc39e9545f6383f36e42a069202ed444b58ac073100ee1d77781a6ed7d12` |
| `native-move.wpj` | `4e41e9900422ba7028dea117c59dd1c2f151a45158a3baed11f820c5f942926f` |
| `generated-fx.wpj` | `829462d1092102ff4d7322235d32571bb481be2ed221a3e88dece0b94aa2f184` |
| `native-bpm.wpj` | `3f18db8cd9d6b7217ebbd08af548dbdbe78fa1afed3dcbecb71f56cba159dfd9` |
| `native-clock.wpj` | `c87181877eb44059908d67e5f47cda58051f4eca17547f01ff209eeb9d762d44` |
| `native-color-bpm.wpj` | `ee768e3a2215d00641884aacc8d168cb8436540e790049573f70a0138dc9b0ad` |
| `native-color-clock.wpj` | `7f5b99159c62ab7a77c1c371cc810f76729a95f8b196e1a3fba7ba979b118dbb` |
| `bpm-series.dmx` | `5f315b4e4c8cf7782e3024997d2d080aae6e7fc2f56dcbbfc8ca9949a1be3823` |
| `coral.dmx` | `0ef3baeb49f825e3b0110a85c0be877b30dd37e9241935d54a2c5354488e004c` |
| `amber.dmx` | `39daa463079ee8d71e560344d624ca9d84759f771d925f0e7fbf565e2598bd6b` |
| `move-series.dmx` | `1cc9634e54cea1307cd3d87dd3deed91523004a44f9d309c5e01dc99306a0745` |
| `series-analysis.json` | `6605b7772a166d53e0f0e56bae2fbb663b17d16ffbf8b195abd123265122dfd3` |
| `head-profile-source.ssl2` | `8b991326cce331aa00cbb046dc04629e5d20713b143fe6d6143370abf91fcec1` |
| `head-profile-untested.ssl2` | `902e3c898ab366d3b78356a51cd8ccf18f336bffc78c0f67b354856d638354bf` |
| `head-profile-revised.ssl2` | `f751f75c2d698f0c188cc3ccea93bd56415bb434ba550a7d849d36607b538744` |
| `preset-pads.jpg` | `00c56c066c933ca7d4843cc8cbab7099cb5f391a7de3e4d3cbf9ea9d85924147` |
| `preset-dash.jpg` | `819153a5cbd034667be07034058d0ea8559496c62a608141492cd9cd6de99cff` |
| `par-palette.jpg` | `32ec2b9cbbe5c9340bf2ac9aa77c7142dd00a8c8f9fdab0653ca8335be7688b8` |
| `enum-pads.jpg` | `2dfa6183dccbef1e69f6a62c10971639f64853b9c0184f4c1aa54da7f6144f13` |

## Official references

- [W1 reference manual 2.0](https://eu-litterature.n-g.co/Release/wolfmix_w1_reference_manual_en.pdf): PRESET EDIT p.44, Move FX and sequence pp.23-25, Beam FX and sequence pp.26-28, BPM/Music Break p.46.
- [Public toolkit Color FX notes](https://github.com/gitfeber/wpj-toolkit/blob/main/docs/color-fx.md): provenance of the inherited sync labels; an external table is not a local native measurement.

The private creative review also consulted original English video transcripts:
[Christian Jackson's Echostage commentary](https://www.youtube.com/watch?v=XoJF-2ugu2U)
(3:46-5:46: dark preparation and reveal),
[his effects tutorial](https://www.youtube.com/watch?v=rZlOplxwNEs)
(7:37-12:35: selection, phase and grouping), and
[Jefferson Waful with Luke Stratton](https://www.youtube.com/watch?v=bPf1svox900)
(8:17-8:54: held accents; 15:54-16:05: mechanical wheel latency).
These support artistic adaptations, not numeric WPJ mappings. The transcripts
are automatic captions; no frame-by-frame optical analysis is claimed.
[Rob Sayer's minimal busking study](https://www.onstagelighting.co.uk/console-programming/essential-busking-page-lighting-control/)
provides a practitioner reference for distinct system roles and usable returns.

The private show documentation retains the cue design, calibration instructions
and operator preferences. This notebook records transferable observations and
their limits rather than publishing the show itself.
