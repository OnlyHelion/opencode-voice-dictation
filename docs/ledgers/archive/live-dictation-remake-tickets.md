# Archive: live-dictation-remake finished ticket entries

Finished ticket execution records moved out of docs/ledgers/live-dictation-remake.md
by the ledger size guard. Unchanged; archived 2026-12-11.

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

## Code-review pass done (2026-12-11) - feature #8-#11 reviewed; fixes merged

- Ran the code-review skill on the integration branch (base main 18d73dc, HEAD
  a106904): Standards + Spec axes as two fresh subagents at once (step 7).
- STANDARDS: zero documented-standard violations (Ipc id, no-build-scripts,
  dist-with-source, Windows-only, engine lookup, setup/main split, GLOSSARY
  language all clean). Five baseline smells (judgement calls): (1) duplicated
  poison-once shape in gui.tsx; (2) Divergent Change - live-server.ts 841 lines
  changes for ~4 reasons; (3) duplicated "wait out in-progress start"; (4)
  utterance-shape data clump; (5) SOUND_LEVEL cross-boundary (main-half
  live-server.ts imports the window-half recorder.ts).
- SPEC: zero scope creep, zero wrong implementations (US1-14, 17-24 verified
  present; watermark / trim-gate / US16 / US21 candidates examined and cleared).
  Two findings: settings-row + README copy still say "placeholder" (US25/26) -
  that is ticket #12's planned work, gated on the hand-check, NOT a defect; and
  a stale comment (live-session.ts:116 "~19 MB at the 10-minute cap") the
  cap-fix missed.
- FIXED (code-review-fixes 059284b, merged d1497bf; gates 49/49 + check +
  bundle): the stale comment (buffer is Float32Array f32 -> ~19 MB at the 5-min
  cap, ~53-58 MB at mic rate); the poison-once duplication (extracted the
  poisonServer helper in gui.tsx); the in-progress-start duplication (extracted
  awaitInflightStart in live-server.ts). All behaviour-preserving - verified by
  diff re-read; the glue is not unit-covered, so the 49-test suite + careful
  reading + the user hand-check are the safety net.
- DEFERRED tech debt (judgement calls, not blocking the release): smell #2
  (split live-server.ts - high regression risk on probe-covered glue so close
  to release), #4 (utterance-shape clump - Schema-derivation awkward, marginal
  value), #5 (move SOUND_LEVEL to wav.ts - 5-file churn for a mild smell with
  no runtime issue). Notes: %TEMP%\opencode\live-dictation-remake-notes\
  code-review-{standards,spec}.md + code-review-fixes-log.md.

## Hand-check results round 1 (2026-12-11, user Desktop test @ 884ce0c)

- PASS: #2 hold-to-dictate live draft; #3 pause leaves the draft steady; #5
  Enter stops the session; #7 toggle-off "worked as usual" (no regression);
  #8 residency cycle ("waited two minutes and it went offline and now it's
  back"). #9 long recording: user skipped.
- Concerns A/B/C (draft churn + word loss; cancel undiscoverable; engine
  memory ~1 GB+) filed as issues #13/#14/#15; the code-grounded details and
  the clarifying Q&A are preserved in the fix-round entries below and the
  issue bodies/comments.
