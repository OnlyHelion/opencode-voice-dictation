# Ledger: Live dictation remake (design phase)

Task: bring live dictation back on the Parakeet engine + improve perceived
performance (grilling started 2026-12-11). Design phase only - no
implementation until the user confirms shared understanding.
Base: parakeet-backend == main (tip 18d73dc, v0.5.0 released, clean tree).
Predecessor task ledger: docs/ledgers/parakeet-backend.md (closed/released).

## Settled (user answers, round 1 - 2026-12-11)

- Performance target = the perceived wait for the final transcript AFTER
  stopping (option A). User also floated "cut out the silences to shorten
  the decode speed" - challenged with numbers in round 2 (RTF ~0.04 makes
  silence cheap to decode).
- Trigger modes: live drafts in BOTH shortcut-tap and hold-to-dictate.
- Process: full repo flow - spec issue on OnlyHelion/opencode-voice-dictation,
  tickets, implement-spec workflow (worktrees, DCO commits, pre-commit hook).
- NEW code base: fresh implementation, NOT dependent on the old whisper-era
  live work. Old chunks.ts/server.ts/LiveSession are reference-only (pitfall
  map in git history), not ports. User suspects a Parakeet-specific angle
  makes this easier/better - round 2 Q5 addresses it.
- Live contract (how good drafts must be before a separate final revision is
  needed): user's rule = depends on measured draft quality ("if rough, final
  revision cleans it up; if indistinguishable, maybe skip"). Under the
  chosen architecture drafts come from a different model - evidence needed.

## Settled (round 2 - 2026-12-11)

- Q5 ENGINE APPROACH = option C: TRUE STREAMING (word-by-word) via a
  second model, downloaded ONLY when the user enables live dictation.
  [SUPERSEDED round 3 (Q9): user reverted to option B - streaming models
  are English/zh-en only, Parakeet covers 25 languages.]
  User's rule reinterpretation: fixed bundles stay fixed; live dictation
  is an opt-in second bundle. User explicitly did NOT want the old
  whisper-era chunking design as the basis ("new code base, not dependent
  on the old work"); suspects a Parakeet-specific angle makes it easier.
- Q7 SILENCE = A + B approved. Under C the mapping changes: A (gate ticks)
  dissolves - true streaming has no ticks; the online server does endpoint
  detection (auto-segmentation on pauses) instead. B (trailing trim) KEPT:
  trim trailing silence from the recorded WAV before the final Parakeet
  decode. Told user; they may correct.
- Q6: user asked "does this depend on question five?" - YES; re-asked
  under C in round 3.
- Q8: user did not understand it; re-asked plainly (with diagram) in
  round 3.

## Facts (sources)

- Archaeology notes (subagent, 352 lines, sources cited):
  %TEMP%\opencode\opencode-dictation-notes\live-dictation-archaeology.md.
  Old architecture + removal rationale (scope decision, not a bug; Parakeet
  is offline-only, per-chunk CLI spawn reloads ~1.3 s) + current seams.
- Spike proof (%TEMP%\opencode\parakeet-spike\, ws-test.mjs):
  sherpa-onnx-offline-websocket-server.exe + Parakeet bundle: ready 2.6 s;
  62-336 ms per utterance resident (no reload); protocol = binary frames
  [u32 LE rate][u32 LE float32 count][f32 samples in -1..1], ONE JSON reply
  per utterance on one connection, text "Done" to close. A growing-buffer
  design (re-send whole recording per tick) is protocol-compatible.
  WS server flags: --port --num-work-threads --num-threads --max-batch-size
  (5) --max-utterance-length (300 s default; NOTE: recordings cap at 600 s -
  ticket must raise or cap) --log-file; --key=value form required.
- Parakeet has NO online/streaming variant. True word-streaming would need a
  second model bundle (streaming zipformer family; binaries ship in the same
  tarball but need different models).
- Engine numbers: RTF ~0.037-0.04 (spike); nemo_transducer single-load
  ~1.3 s (cold CLI); today's perceived post-stop wait ~1.3 s load + decode.
- Current seams: Ipc opencode-dictation.parakeet has 4 methods (check/
  downloadRuntime/downloadModel/transcribe); recorder tap is GONE
  (recorder.ts:17 comment); ScriptProcessorNode tap is the only
  bundle-compatible live tap (AudioWorklet needs a loadable module file;
  single bundled cjs constraint); liveDictation setting inert
  (settings.ts:8-24, settings-page.tsx:229-239); README live section is an
  honest placeholder. Current final pass INSERTS at cursor (user-confirmed,
  parakeet-backend ledger 231-233); old live draft used setText(baseline+
  draft) which clobbers mid-dictation edits.
- Draft-surface census (docs/ledgers/proto-variants.md): NO plugin surface
  can draw inside/over the composer. Available: ComposerPill (host-drawn
  capsule; label + popover rows; ships as "Listening m:ss"), window.bottom
  SlotMap slot (full-width strip, window bottom edge, below composer, above
  toasts), toasts/dialogs/storage/commands. Upstream lane request filed:
  anomalyco/opencode#68797 (unscheduled).
- Runtime for C is ALREADY DOWNLOADED: the installed v2.0.4 runtime bin\
  ships sherpa-onnx-online-websocket-server.exe (3.4 MB) - verified in
  %LOCALAPPDATA%\opencode-dictation\sherpa\bin. No runtime change needed
  for C; only the streaming model. v2.0.4 released 2026-12-09 (gh api).
- Online ws-server flags (from --help on the installed binary): model
  types conformer/lstm/zipformer/zipformer2/wenet_ctc/nemo_ctc; endpoint
  rules 1-3 configurable (defaults: rule2 min trailing silence 1.2 s,
  rule3 min utterance length 20 s); --enable-endpoint default true;
  --decoding-method greedy_search|modified_beam_search.
- Streaming model candidates for ENGLISH (asr-models release, sizes =
  tarball): zipformer-en-kroko-2025 57 MB; zipformer-en-20M 128 MB;
  nemo-streaming-fast-conformer-{ctc,transducer}-en int8 ~100-106 MB
  (80/480/1040 ms latency variants); x-asr streaming zipformer transducer
  zh-en PUNCT int8 134 MB (2026-06, punctuation in-stream);
  zipformer-en-2023-06-26 310 MB; nemotron-speech-streaming-en-0.6b
  int8 ~464 MB (2026-01/04, 80-1120 ms variants; same 0.6B class as
  Parakeet). ALL are English or zh-en only - NONE covers Parakeet's 25
  European languages. Newest models may postdate runtime support - a
  probe spike must verify compatibility on the pinned v2.0.4 runtime
  (runtime bump otherwise). Model choice deferred to round 4 (language
  answer first).
- Old warts to decide about carrying: isolated-chunk mishearings ("check in
  it" -> "chicken it"); setText clobbering user edits; ~115 MB whole-
  recording PCM buffer in the window (48 kHz f32 - fresh design should
  downsample to 16 kHz on arrival: ~19 MB int16); orphaned server if main is
  killed; idle-server auto-stop policy.

## Settled (round 3 - 2026-12-11)

- Q5/Q9 ENGINE = option B (growing buffer), superseding the round-2 pick of
  C. Deciding fact: streaming models are English/zh-en only; the plugin is
  for everyone and Parakeet covers 25 languages, so the draft must be
  Parakeet. B = single model, NO second download (runtime already ships
  sherpa-onnx-offline-websocket-server.exe - verified in the installed
  bin\ - and the Parakeet model is already downloaded). This is also the
  "Parakeet-specific" angle from round 1: the growing buffer works because
  Parakeet decodes ~25x faster than realtime.
- Q6 FINAL PASS = "build it and observe." v1 runs one closing full-WAV
  decode on stop (catches the post-last-tick tail, authoritative recording);
  at hand-check, compare draft-vs-final and decide from evidence whether a
  separate final revision earns its keep.
- Q7 SILENCE = A + B, both valid under B (ticks exist again): A = gate each
  tick on new speech (RMS gate on the new tail); B = trim trailing silence
  from the recorded WAV before the closing decode.
- Q8 DRAFT SURFACE = IN-COMPOSER. User rejected the strip/pill and called
  the mid-dictation-typing caveat an overreaction (agreed - dropped).
  In-composer = the proven old behavior: baseline = composer.text() at
  start, setText(baseline + draft) each tick. Recorded behavior note: the
  draft sits after the baseline (end of existing text); a mid-text cursor
  would misplace it, but that is not the user's habit and matches the
  hand-checked old design.
- Q10 SERVER RESIDENCY = spawn the offline ws-server at dictation start,
  keep it resident, ~120 s idle auto-stop, die with the window (no
  orphans). RAM ~650 MB-1 GB held only while dictating.

## Frontier: EMPTY

Every branch visited; nothing silently assumed. Remaining items are agent
implementation recommendations for the spec, not user decisions. Awaiting
the user's confirmation of shared understanding before writing spec +
tickets (grilling gate).

## Spec published (2026-12-11)

- Grilling closed: user confirmed shared understanding by loading to-spec;
  test seams confirmed ("yes" to the 2-new + 1-revived shape; the
  consolidated-one-seam option was declined).
- Spec published: https://github.com/OnlyHelion/opencode-voice-dictation/
  issues/7 - "Live dictation remake: growing-buffer drafts in the composer
  on the Parakeet engine", label ready-for-agent. Template sections:
  problem / solution / 26 user stories / implementation decisions /
  testing decisions / out of scope / further notes. Body source copy:
  %TEMP%\opencode\spec-live-dictation-remake.md.
- GLOSSARY.md created at the repo root (dictation session, live draft,
  baseline, final pass); AGENTS.md's stale reference now resolves.
- ADR: not created (user did not opt in); the B-over-C rationale lives in
  the spec's Implementation Decisions instead.
- Working tree: GLOSSARY.md + this ledger are uncommitted; they ride the
  first commit of the new task's integration branch (branch shape decided
  at implement-spec setup).

## To-tickets (2026-12-11) - PUBLISHED (#8-#12)

- Breakdown approved by user ("good"). Bodies drafted under
  %TEMP%\opencode\opencode-dictation-notes\ticket-live-{1-tracer,
  2-final-pass,3-lifecycle,4-semantics,5-release}.md (style mirrors the
  2026-12-10 tickets: Parent line, user-perspective bullets, gates-first
  acceptance criteria, no Blocked-by section - native edges used).
- Published in dependency order via gh (2.102: --parent 7 + --blocked-by,
  --label ready-for-agent), verified after publish:
  - #8 Live draft tracer: words in the composer while you speak - OPEN, no
    blockers (FRONTIER).
  - #9 Final pass rides the resident engine, trailing silence trimmed -
    blocked by #8.
  - #10 Engine lifecycle: residency, orphan-proofing, graceful degradation -
    blocked by #9.
  - #11 Dictation session semantics: Enter-to-stop, cancel-restore, long
    recordings - blocked by #10.
  - #12 Docs and copy go live; release hygiene (v0.6.0) - blocked by #11;
    GATED on the user Desktop hand-check (spec #7 watch list), mirroring
    the #3->#4 pattern.
    All five are native sub-issues of #7; parent #7 untouched (OPEN,
    ready-for-agent).
- Serialization rationale (approved): T2/T3/T4 all edit the window + main
  live modules; parallel worktrees would collide at integration; the linear
  chain keeps merges clean. No prefactor identified (seams are clean
  additions; the trim revival rides T2).

Finished entries #8 (tracer), #9 (final pass), #10 (lifecycle) archived
unchanged -> docs/ledgers/archive/live-dictation-remake-tickets.md.

## Ticket #11 done - ARCHIVED (cancel-restore + 5-min cap; ~400 s engine ceiling resolved by user decision)

Details in archive/live-dictation-remake-tickets.md. #11 COMPLETE; spec #7 +
ticket #11 still carry the falsified 10-min claims - to be corrected when
tickets resolve.

## Code-review pass - ARCHIVED (finished): see archive/live-dictation-remake-tickets.md

Fixes merged d1497bf (poisonServer + awaitInflightStart helpers, cap-size
comment). Deferred tech debt: live-server.ts split, utterance-shape clump,
SOUND_LEVEL move.

## Hand-check results (2026-12-11, user Desktop test @ 884ce0c) - loop step 1

- PASS: #2 PTT live draft; #3 pause steadiness; #5 Enter stops; #7 toggle-off
  normal; #8 residency cycle. #9 skipped. Concerns filed as #13 (churn + real
  word loss - "alright" missing from the final transcript too), #14 (cancel
  undiscoverable), #15 (engine memory ~1 GB+). Full grounding archived with
  the code-review entry.

## Fix #13 - RESOLVED + CLOSED (details archived)

Churn accept + document (spec stance: "the model settling - expected, not a
bug"; 52% -> 14% per-tick change, head stable, word count grows). Word loss
-> #16 filed (quiet-input gain/normalisation, post-v0.6.0); user correction
on record (the word appeared, then a rewrite removed it - marginal-word
decode inconsistency); sensitivity floor (~peak 0.010 trailing) goes in #12's
copy. No v0.6.0 code change. Details: archive/live-dictation-remake-tickets.md.

## Fix #14 - MERGED 150df90 (details archived)

Discoverable cancel: bare Escape while recording + visible Cancel pill +
hinted listening-pill title; new src/keys.ts pure predicates + 8 tests,
suite 57/57. Details: archive/live-dictation-remake-tickets.md.

## Fix #15 - RESOLVED + CLOSED (details archived)

Bounded onnxruntime arena high-water (no leak): RSS scales with decode length
(worst ~7.6 GB peak at 300 s, dead flat after), released on idle-stop/cancel/
exit. The 7000 MB sighting = a single long decode. ACCEPT + DOCUMENT; memory
behaviour is in #12's copy checklist. Details: archive/live-dictation-remake-tickets.md.

## Retest 1 - ARCHIVED (cancel PASS -> #14 closed; churn reopened as #17)

Details in archive/live-dictation-remake-tickets.md. #17 decisions: EDITS
WIN; FIX #17 FIRST (v0.6.0 waits).

## Fix #17 - MERGED b95ca7d (details archived)

Growth-only non-destructive draft: extendDraft/planDraftWrite/userEdited pure
seams, first-write setText + insert-and-verify writes, yield-on-takeover,
edits-win guards in finish()/discard(). Suite 63/63. Retest: growth-only
CONFIRMED; slowness -> #18. Details: archive/live-dictation-remake-tickets.md.

## Retest #17 + fix #17b - ARCHIVED (growth-only confirmed; clipboard on yield)

Details in archive/live-dictation-remake-tickets.md. #17 stays OPEN (retest);
#17b merged d4d6303; slowness -> #18.

## Fix #18 - MERGED aeb2ca2 (details archived)

Growth rule: sig-prefix extension (punctuation/whitespace/case never block)

- single-word-revision recovery. Probe: 2 renders/70 s -> every tick renders,
  max gap 2 s. Residual: >=2 simultaneous word revisions can still stall.
  Suite 71/71. Details: archive/live-dictation-remake-tickets.md.

## Retest 2 (2026-12-11, user) - #3/#4/#6 PASS; cursor-position requirement = #20

- #3 growth-only PASS ("text grows at the end"). #4 clean-session repair PASS
  ("much better, the text isnt always visually changed"). #6 cancel PASS.
- #5: yield + notice + clipboard all work (screenshot), but "anything i say
  after doesnt get added" - the clipboard delivery did not read as "added";
  user decision pending: keep clipboard (clearer notice?) vs auto-append
  post-edit speech at the end.
- #2 speed: better but INTERMITTENT ("some things goes very fast and some
  things goes very slow... stopped... back") - residual multi-word-revision
  stalls (+ possible warm-up). HOLD: the cursor-position model (#20) may
  reshape rendering; fixing speed in isolation could be wasted.
- NEW REQUIREMENT (#20 filed, dispatched -> K:\wt\20 fix-20-cursor-insert):
  user wants speech to FILL TEXT AT THE CURSOR ("speak in test two by moving
  the cursor" - words landed at the end instead). Crux: does host insert()
  follow CLICK-set cursor positions? Retest-1 said no but may be confounded
  by the first-placement setText path. DESIGN-first task (upstream source
  reading + empirical protocol if inconclusive); no implementation without
  sign-off.

## #20 + #21 - MERGED (05edf47, 177412f) - details archived

#20: cursor-following placement (host insert() follows click-set cursors,
source-verified; first placement = INSERT; lastText + linear flag; review
fix c120ec3 guards the cancel restore). #21: auto-append post-edit speech
on yield - SUPERSEDED by #25's keep-filling (spokenAfter removed). Details:
archive/live-dictation-remake-tickets.md.

## Retest 3 + Retest 4 - ARCHIVED (A/A2/B/C/D pass; freeze -> #24; keep-filling -> #25)

Details in archive/live-dictation-remake-tickets.md.

## #24 + #25 - MERGED (0221d42, 3c4f5eb) - details archived

#24: LCS head alignment kills the freeze (probe-verified: base froze 27
ticks, fix rendered 35/35, maxGap 2 s). #25: keep filling at the cursor
(yielded -> userEdited + stopped + sessionKey guard; textObservation
seam; spokenAfter removed; finish = linear repair else placeCorrection;
edit-aware cancel). Details + review notes:
archive/live-dictation-remake-tickets.md.

## Retest 5 (2026-12-11, user) - 1/3/5/6 PASS; test 2 descope; test 4 -> #26

- 1 (freeze): PASS both directions after a transient drop window
  ("stopped at maybe 20% more and then came back") = the accepted
  tail-revision transient. Note: composer does not auto-scroll during
  long dictation (UX item, out of scope). -> #24 CLOSED (verified).
- 2 (delete mid-word): user could not delete cleanly mid-stream
  ("it just kind of splits it in half"); DESCOPED by user decision:
  cursor moves DURING live dictation are not a thing - between sessions
  (move cursor, start new dictation) is the wanted flow. No code
  change. -> #25 CLOSED as specified.
- 3 (type mid-dictation): PASS - words continued after the typed text.
- 4 (clear): toast fired but recording continued and nothing was added:
  "it should just stop completely" -> #26: the stop-on-empty tick now
  tears the WHOLE session down (recording cancelled, meter off, no
  final pass; cleared box left as-is; notice first). implemented
  fix-26-clear-stop 5dc0bc7, merged 266f075, gates 81/81. NOTE: the
  first completion claim for #26 was false (branch never existed);
  found by the user's retest, implemented for real.
- 5 (cancel): PASS both ways (untouched -> baseline restored; after
  edit -> edit + placed words kept).
- 6 (A/C regression): PASS.

## #26 + #27 - MERGED (266f075, 5fad34d) - clear = full session stop, immediate

- #26: the stop-on-empty tick tore down the WHOLE session (recording
  cancelled, meter off, no final pass; cleared box left as-is; notice
  first). The first completion claim was FALSE (branch never existed) -
  caught by the user's retest ("still recording"); implemented for real
  on fix-26-clear-stop 5dc0bc7 + correction comment on #26. LESSON:
  never report a commit that git log cannot show.
- User retest of #26: "it stopped but it took roughly 2-3 seconds" -
  detection rode the 2 s decode tick. -> #27: the 100 ms recording meter
  is now the primary clear detector (same textObservation check +
  session-identity guard); tick branch kept as backstop; one shared
  stopForClear teardown. Accepted consequence (GLOSSARY): clear-then-
  retype does NOT revive the session. fix-27-immediate-clear-stop
  28f5664. Gates 81/81 both merges, dist committed.

## RELEASED v0.6.0 (2026-12-11) - ticket chain closed

- Clear-stop retest PASS ("it works"); the 2-3 s tick latency -> #27
  (meter detection, 5fad34d). User toast reword = their own commit
  1928dc8 (a stale worktree revert was discarded; mystery author = the
  user). #12 copy 843c103 (README/settings/GLOSSARY per the checklist).
  "Dictation finished" notice REMOVED by user decision (422376c):
  unrepairable blocks stay placed, silently.
- New user report: live words stop mid-session (server alive, no toast,
  final pass delivers everything, correlates with a prior idle). -> #28
  rewritten: prime suspect the growth-rule deadlock (#24 residual risk
  2: short rendered head + stable revisions keep LCS coverage < 0.75 ->
  every tick silently rejected); secondary suspect the silent race stop.
  The window side logged NOTHING per tick, so tick-decision diagnostics
  shipped IN 0.6.0 (7cab265: consecutive-reject counter + lengths, race
  lengths, empty-decode and server-death reasons -> renderer.log).
  Fix targeted at v0.6.1 with that evidence.
- Release mechanics: merge ee79a4e, bump fe3ac00 (0.6.0 + description),
  annotated tag v0.6.0, pushed origin main + tag. Chain closed: #7-#12,
  #20-#23, #25 (plus #17/#18/#24/#26/#27 earlier). Open BY DESIGN: #16
  (quiet-input gain, post-release), #19 (switch delivery, needs-triage),
  #28 (the hitch, v0.6.1).
- Worktrees K:\wt\* removed; merged fix-_/ticket-_ branches deleted.
  Working tree on main.
