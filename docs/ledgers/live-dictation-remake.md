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

## Ticket #8 done (2026-12-11) - live draft tracer, awaiting hand-check

- Branch ticket-8-live-draft-tracer @ dcd2d6e (base f1e9c50 = integration
  tip; its own merge of the integration branch was a no-op). Clean tree,
  DCO signed, dist rebuilt + committed. Merged into the integration
  branch as bcfac53 (--no-ff).
- 12 new tests at the two confirmed pure seams (suite 44/44): live-session.ts
  (window: downsample-on-arrival, growing buffer + watermark, RMS gate vs
  SOUND_LEVEL, tick decisions, baseline+draft) and live-server.ts (main:
  frame encode/parse + minimal resident ws-server lifecycle). Test pins the
  frame: [u32 rate][u32 payload BYTE count = n*4][f32 samples] - the
  archaeology/spike "float32 count" note was wrong, verified against the
  official python example.
- Ipc +3 (id unchanged): startLiveServer / stopLiveServer (never throw) +
  transcribeUtterance (f32 LE samples -> String). Recorder tap only when
  onSamples is passed; toggle off = zero behavior change.
- Flags decided by throwaway probes (%TEMP%\opencode\ticket8-probe\):
  nemo_transducer (warm-disk A/B: ready ~1370 vs ~2500 ms OMIT, transcripts
  unchanged; help's values list incomplete), --num-threads=parakeetThreads()
  (intra-op for one stream, k2-fsa #289), --max-utterance-length=660
  (over-length REJECTS the connection).
- Glue e2e vs the real server + bundle: draft converges (1.0s "Looks to be
  fine." -> 2.0s "...for me."), 76-139 ms/utterance resident, silence -> "",
  pause gate steady, RAM 705-735 MB (spec est. ~650 MB-1 GB), zero orphans
  after stop. Probe caught a real bug: temp log-dir rmSync threw EPERM
  post-kill on Windows; fixed best-effort + removal on process close.
- Scope held: final pass UNCHANGED (insert-at-cursor); residency/idle/
  orphan/degradation = #10, draft replacement = #9.
- Setup-commit fmt miss (not #8): f1e9c50 committed GLOSSARY.md + this
  ledger pre-oxfmt (fmt:fix ran after staging); fixed in a8a7da0 before the
  merge. Lesson: stage AFTER fmt:fix - the hook checks the working tree,
  not the index.
- Remaining: user Desktop hand-check (toggle on/off, both triggers, pause
  steadiness); the formal hand-check gates the release (#12).

## Ticket #9 done (2026-12-11) - final pass rides the resident engine

- Branch ticket-9-final-pass @ dac1a5a (base a6d4b2d = integration tip; its
  own merge of the integration branch was a no-op). Clean tree, DCO signed,
  dist rebuilt + committed (6 files, +271/-40). Merged as b97c232 (--no-ff).
- trimTrailingSilence revived in src/wav.ts (behavior verbatim from 577826c:
  chunk scan, threshold + pad, undefined = no sound); rationale comment
  adapted (decode latency, not whisper hallucination). +5 tests in
  test/wav.test.ts: 3 revived pre-removal cases + pad-protects-word-ending +
  cuts-only-trail (both mutation-checked to bite). Suite 49/49.
- transcribeFinal (src/live-server.ts) is the new `transcribe` Ipc body: trim
  -> min-sample guard -> ride the resident server (waits out an in-progress
  start; drains an in-flight tick utterance, bounded) -> CLI fallback verbatim
  whenever the server is unavailable. "" = nothing to transcribe -> the
  window's "No speech detected" toast unchanged; silence-only -> "" in 1 ms
  with no engine call.
- Teardown evolved: endLive(keepServer) - finish() rides the server and stops
  it in a finally once the final decode settles; discard() stops immediately.
  Draft replacement: live session -> setText(baseline + final) on the session
  composer (no seam); non-live -> insert-at-cursor exactly as today.
- Probe evidence (%TEMP%\opencode\ticket9-probe\): post-stop wait median
  1695 ms (cold CLI) -> 104 ms (trim + ride), same transcript, 0 orphans;
  tail caught (last draft ended "...the sun sets.", final = full sentence,
  251 ms); server killed before stop -> transcript still arrived via CLI;
  stop-time race drained (healthy server not killed, both texts correct).
- Scope held: residency/idle/orphan-proofing = #10; cancel-restore/Enter =
  #11; existing final-pass guarantees unchanged (guards, quotes, timeouts).
- Pre-check OK, awaiting user Desktop hand-check: draft replaced in place,
  tail catching, faster post-stop wait, toggle-off behavior identical.

## Ticket #10 done (2026-12-11) - engine lifecycle: residency, orphan-proofing, degradation

- Branch ticket-10-engine-lifecycle @ 1d22488 (base 1864e4f = integration tip;
  its own merge was a no-op). Clean tree, DCO signed, dist rebuilt + committed
  with source (3 files, +428/-61). Merged as 643a3e6 (--no-ff). Suite 49/49
  (lifecycle glue is probe-covered per spec #7 Testing Decisions).
- Residency: transcribeFinal's finally arms a 120 s unref'd idle timer when
  the slot is alive (live-server.ts IDLE_TIMEOUT_MS/armIdleTimer), generation-
  captured so a stale timer cannot kill a taken slot; startLiveServer reuses a
  live slot instantly (probe: 0 ms, same pid - base respawned in 1642 ms).
  Cancel/discard keeps the immediate stop (recorded decision: an abandoned
  session does not hold ~750 MB); finish() no longer stops the server.
- Orphan-proofing: named-pipe liveness watchdog - main holds an unref'd
  \\.\pipe server, a powershell.exe child (-EncodedCommand, base64 UTF-16LE)
  blocks on Read; main's death (any cause) breaks the pipe -> watchdog kills
  the engine -> exits. Every engine-death path disarms (killSlot, start
  failure, stopped-mid-start, ws.onclose, proc close); late connect after
  disarm gets an immediate disarm (no recycled-pid kill). Not a job object:
  Node has no API + repo forbids native deps; not node-as-watchdog: a
  name-kill of all OpenCode.exe would take it down (powershell survives).
  PS 5.1 gotcha, probe-verified: the 5-arg NamedPipeClientStream ctor does
  not exist there (4-arg works) - using it crashed every watchdog.
- Guards + degradation: poison-once explicit (start failure, utterance
  failure, dead slot -> poisoned; reset at the next startLiveServer). Ipc
  start output -> { ok, reason? }; window warmServer toasts once + serverDown
  stops ticking (no retry spam); runUtterance catch toasts once + freezes
  the last good draft; shared `toasted` flag makes the start-vs-tick race
  exactly-one. ws.onclose now also kills the process (no leak on a dropped
  connection, e.g. over-length utterance).
- Probe evidence (%TEMP%\opencode\ticket10-probe\): base RED (6 failures).
  GREEN: idle kill at ~120 s + RAM released; respawn tick during warm-up
  waited 1652 ms, full transcript (no words lost); hard-kill of main ->
  engine gone +288 ms, 0 orphans/watchdogs (pipe-break proven in isolation,
  ~13 ms; harness caveat: it reclaims killed processes' descendants anyway -
  plain-child control); spawn failure: { ok:false, reason } in 2 ms, 5
  utterance calls fail in 0 ms, 0 spawns, CLI final delivered; mid-session
  taskkill: one readable failure, poison quoted x5, 0 respawns, CLI final
  delivered, new session retries; stop-mid-start: discarded, nothing left,
  later session works.
- RAM: engine 748 MB working set resident (spec ~650 MB-1 GB), watchdog
  +79 MB while resident; both released after idle/stop.
- Scope held: #11 (semantics) + #12 (docs) untouched; #8/#9 guarantees ride
  along (toggle-off byte-identical; guards/quotes/timeouts/trim/CLI fallback).
- Pre-check OK, awaiting user Desktop hand-check: instant second session,
  warm-up hidden after idle, no orphan after app close, RAM freed after ~2 min.

## Next

- Frontier: #11 (dictation session semantics: Enter-to-stop, cancel-restore,
  long recordings). Chain #11 -> #12; #12 gated on the user Desktop
  hand-check (spec #7 watch list).
- Integration branch live-dictation-remake @ 643a3e6 (merge #10). Worktrees:
  K:\wt\8-10 done (cleanup after the chain); K:\wt\11 next.
- Evidence + hand-check lists: implementer notes at
  %TEMP%\opencode\live-dictation-remake-notes\ticket-{8,9,10}-implementer-log.md.
