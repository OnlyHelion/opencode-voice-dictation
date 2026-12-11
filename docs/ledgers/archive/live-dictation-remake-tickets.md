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

## Fix #14 done (2026-12-11) - discoverable cancel

- fix-14-cancel-discoverability 1af3586, merged 150df90 (--no-ff). Suite 57/57
  (+8 tests in test/keys.test.ts for the new pure predicates src/keys.ts),
  check + bundle green, dist committed with source.
- Shipped: bare Escape while recording cancels (capture-phase handler,
  symmetric with Enter); scoped to the recording window only - busy/final-pass
  passes through (the final write is unconditional, cancel would be an
  illusion), host keeps Escape everywhere else (dialogs/palette/panels),
  IME-safe (composing Escape = preedit cancel). Visible Cancel pill (id
  "cancel") while dictating; listening-pill title hints "Esc to cancel";
  palette command kept. Trade-off: not user-rebindable (command-bind syntax
  for a bare key unevidenced; a global bind would swallow the host's dismiss
  key) - mitigated by the visible pill.
- PTT: Escape cancels during a hold too; verified release() cannot resurrect
  (recording undefined after discard -> keyup no-ops, held clears, repeat
  guards restarts).
- Coordinator verified: diff re-read; pill-order claim checked against
  registries.d.ts:625 (order default 0, ties keep contribution order; status
  pill contributed first, intro order 1). Pre-check OK, awaiting user retest.

## Fix #13 resolved (2026-12-11) - analysis only, no code changes

- Subagent K:\wt\13: no source changes, tree clean @ cb13ee0, gates green.
  Notes: fix-13-investigation.md; probes fix13-probe\ (real TTS speech + CLI
  decodes).
- WORD LOSS root cause: not a pipeline bug, not a general model miss.
  Normal-volume trailing "Alright." kept 4/4 decodes. Parakeet misses
  trailing words below ~peak 0.010 (-40 dBFS) even in COMPLETE audio
  (sensitivity floor). trimTrailingSilence additionally cuts a trailing word
  whose every sample peaks <= SOUND_LEVEL (0.01), keeping lastLoud + 300 ms;
  bites only in a razor-thin ~0.011 band (pad 300->600 ms recovers that
  level). The recording -> WAV -> final-pass path traced clean (no gaps).
- USER CORRECTION (follow-up Q&A): the lost "alright" APPEARED in the live
  draft, then a later rewrite removed it a second later (final transcript
  lacked it too) - not "never heard"; marginal-word decode inconsistency
  across buffer contexts.
- CHURN quantified: 35 s passage, 4 s-step decodes: word change per tick 52%
  early -> 14% late; word count monotonic 11->81; head stable; changes =
  appended words + single-word tail self-corrections + punctuation.
  collectSamples verified whole-buffer from sample 0 (no bug). Designed
  wholesale re-decode; spec Further Notes 209-210: "the model settling -
  expected, not a bug." Option (ii) keep-if-shrinks is a NO-OP (transcript
  never shrinks) or harmful (freezes on revision); only real reducers are
  (iii) stitching (spec-rejected) or (iv) cadence (product trade-off).
- DECISIONS (coordinator, 2026-12-11): churn ACCEPT + DOCUMENT (spec stance).
  Word loss -> filed #16 (quiet-input gain/normalisation, post-v0.6.0,
  ready-for-agent; the spec's deferred evidence is in). Sensitivity floor
  (~peak 0.010 trailing) goes in #12's copy. No v0.6.0 code change for #13;
  pad bump rejected (the word was audible - decoded once - so trim was not
  the mechanism). #13 resolved + closed with a resolution comment.
- Also from the Q&A: user saw memory "rise to almost 7000mb there for a
  second while doing nothing" - process unconfirmed, possible probe
  contamination (investigator engines were running); forwarded to #15 as a
  hint (peak RSS during long decodes, idle-window check, multi-process check).

## Retest 1 (2026-12-11, user) - cancel PASS; churn decision reopened as #17

- Retest results: #2 cancel "works" (Escape/pill/PTT) -> #14 RESOLVED +
  CLOSED. #3 short dictation OK. #4 long recording was done (user dictated
  at length; no flow complaints).
- User REOPENED the churn decision: "i dont like how the text keeps getting
  replaced all the time" + cannot move the cursor and fix earlier text
  mid-dictation (whisper-era growth-only behaviour was better on this).
  -> filed #17 (growth-only draft, non-destructive writes). #13's
  "accept + document" stands reversed on user preference; #17 revises the
  spec's "wholesale replacement" (lines 101-105) and mid-dictation-edit
  "accepted limitation" (lines 134-135) decisions.
- API discovery: Composer.insert() exists - inserts at the user's last
  cursor (else end), non-destructive, focus stays; no cursor/range read
  (spec premise half-right). Archaeology: whisper-era draft was append-only
  via setText (same overwrite limitation existed, but pure growth).
- User decisions on #17: EDITS WIN (takeover -> dictation stops writing,
  recording continues, edited text kept at the end + notice); FIX #17 FIRST
  (v0.6.0 waits for it + retest).

## Fix #15 resolved (2026-12-11) - bounded arena high-water, no leak

- Subagent K:\wt\15 probed through the repo's own live-server glue on real
  speech (fix15-probe\; notes fix-15-memory-log.md). No code change; branch =
  integration, gates green.
- RSS (idle baseline 705 MB): scales with decode length - 30 s: 1043 / 60 s:
  1530 / 120 s: 2311 / 240 s: ~4000 / 300 s: 4611; two repeated 300 s
  decodes add deterministic ~+2956 MB steps then go DEAD FLAT (7566-7627 MB
  sustained, private peak 9235) = onnxruntime arena high-water from decode-
  length history; not returned until process exit. No idle growth/spikes
  (2 s + 500 ms sampling); no per-decode creep (20 x 5 s flat at 808); no
  our-side accumulation (log ring 64 KB cap, server log flat, temp dir
  cleaned, window buffer ~19 MB cap); no two-engine path (killSlot-before-
  spawn, generation guard, ws.onclose kill, watchdog); gates correct.
- 7000 MB sighting explained: single-process high-water on 240-300 s decodes
  (probe hit 7627 MB the same minute as the sighting; a long final-pass
  decode also holds 6.7-7.6 GB through the 120 s residency window).
- DECISION: ACCEPT + DOCUMENT - bounded engine-internal, no onnxruntime
  hacks; worst case ~25% of this 31 GB machine (paged on 16 GB), released on
  idle-stop (~2 min)/cancel/exit. Memory behaviour added to the #12 copy
  checklist (comment filed). #15 resolved + closed. Options not taken: lower
  cap / shorten idle window (functionality trade-offs).

## Fix #17 merged (2026-12-11) - growth-only non-destructive draft

- fix-17-growth-only-draft 310c62e, merged b95ca7d (--no-ff). Suite 63/63
  (+6 tests in test/live-session.test.ts), check + bundle green, dist
  committed with source.
- Design: three pure seams in live-session.ts - extendDraft (the rendered
  draft is never rewritten; a fresh decode extends only when it starts with
  the rendered text; a revision = skip the tick, the final pass repairs),
  planDraftWrite (yield/none/append), userEdited (the shared divergence
  predicate). gui.tsx write path: pre-write divergence check; FIRST placement
  setText(baseline+draft) (deterministic end; composer verified unchanged);
  later writes composer.insert(suffix) + verify text()===baseline+next,
  mismatch => yielded=true (leave the misplaced suffix - surgery could erase
  a concurrent edit; edits win). yielded survives to finish()/discard().
- Edits win: finish() gates on yielded || userEdited (catches an edit between
  the last tick and finish) -> notify "Your edits were kept; auto-repair was
  skipped", composer untouched. discard() restores the baseline ONLY while
  the composer === baseline+rendered (pure trace, story 22); diverged -> the
  user's text is kept.
- Coordinator verified: the finish() guard sits AFTER the final decode - that
  decode arms the 120 s idle timer main-side (ticket #10), so a yielded
  session still releases the engine; the "wasted" decode is lifecycle-
  load-bearing, not waste. GLOSSARY: "rendered draft" + "yield" added.
- Retest checkpoints (host behaviour the subagent could not drive): (1) TOP
  RISK - insert() must be reflected by an immediate text() read; if the host
  defers it, the post-write verify yields spuriously (draft stops growing
  after the first append - safe degradation, loud failure); (2) a bare click
  redirects the next insert (one suffix misplaced, then yield); (3) insert
  vs an active selection; (4) first-write setText -> cursor at end -> later
  inserts append at the end.
- Pre-check OK, awaiting user retest. Notes: fix-17-growth-only-log.md.

## Retest #17 findings (2026-12-11, user) - growth-only CONFIRMED; #18 filed

- Grow-only works: text grows at the end, nothing already rendered is
  replaced. Core ask met. #17 kept OPEN (retest not passed).
- NEW: "very slow with the live dictation now ... taken long time to add the
  things that I'm saying". Hypothesis: revision-skipping rejects ticks whose
  head differs by punctuation retro-fitting (52%->14% churn was word-change;
  punctuation-only diffs block pure extensions) -> early renders stall,
  catch up in bursts. FILED #18 (quantify + normalised-extension rule),
  dispatched -> K:\wt\18 fix-18-growth-rule.
- "I don't feel like I ever see a final repair at all" + "the final one just
  throws out anything I changed" (contradicts edits-win): clarifying with
  the user (notification seen? slowness shape? cursor test detail? what the
  final showed). #18 subagent runs a READ-ONLY guard-path trace in parallel.
- Cursor data point: user moved the cursor mid-draft; spoken words still "got
  added to the end" - host insert() may ignore bare-click cursor positions
  (good for yield over-sensitivity; pending user confirmation).

## Fix #17b merged (2026-12-11) - clipboard delivery on yield

- Q&A answers (user): notice WAS seen (yield path works as designed);
  slowness is "steady but delayed" (fed to #18); cursor test: host insert()
  IGNORES bare-click positions (words append at the end, verify passes) -
  the "misplaced suffix" gap does NOT occur; yield only fires on real
  edits. "Post-edit speech missing" = REAL delivery gap: speech after the
  takeover is recorded but delivered nowhere.
- FIX (coordinator direct, K:\wt\19 fix-17b-yield-clipboard e6e37dc, merged
  d4d6303): the finish() yield guard now ctx.system.copy(text) + notice
  "Your edits were kept. The full transcript - including words spoken after
  you started editing - is on the clipboard." Composer untouched.
  Auto-appending post-yield speech = follow-up option pending user feedback.
  Gates 63/63 + check + bundle green, dist committed.

## Fix #18 merged (2026-12-11) - growth rule: sig-prefix + single-word recovery

- fix-18-growth-rule 32e1d6e, merged aeb2ca2 (--no-ff). Suite 71/71 (+8
  tests), check + bundle green, dist committed. GLOSSARY updated.
- Quantification (fix18-probe, 72 s TTS, 2 s steps): the raw startsWith
  rule rendered 2x in 70 s (97/163 words never rendered) - a retro-fitted
  period locked the head and rejected EVERY later tick. 33 rejected ticks =
  12 punctuation/whitespace-only + 21 single-word flip-flops, zero rephrases.
- NEW RULE (extendDraft): (1) sig-prefix extension - head comparison on
  significant chars only (letters+digits, case-folded); suffix = the
  decode's raw tail after the mapped head; mid-word continuation only on
  genuine completion; rendered punctuation kept, one-space separation
  ("hello. world", never "hello., world"). (2) single-word-revision
  recovery - exactly one revised word, others align 1:1, decode grows in
  words, tail does not duplicate the revised word -> append the new words;
  the revised word keeps what was rendered. k>=2 recovery measured WORSE -
  rejected. Result: 13 renders, every tick renders @2-26 s (max gap 2 s),
  rate 0.19/s vs 0.03/s. Rendered words never rewritten; glue/yield/
  final-pass untouched (coordinator hand-traced the edge cases).
- RESIDUAL RISK: re-freeze if >=2 word revisions hit one decode (probe
  passage @28 s); final pass repairs. Watch in retest.
- Secondary read-only trace -> filed (needs-triage, #19): baseline captured
  from composer.text() which is empty until the stored draft loads (start-
  instant race could replace the stored draft or yield the session);
  composer handle resolves via screen routing at call time (mid-dictation
  session switch).

## Ticket #11 done (2026-12-11) - cancel-restore + 5-min cap (engine ~400 s ceiling resolved by user decision)

- Branch ticket-11-session-semantics. Cancel-restore merged as 7f268b8; the cap
  fix (27e3d68) merged as 3438b2e. Integration gates green: 49/49, check 0,
  bundle fresh (30.47 kB). #11 COMPLETE.
- Cancel-restore (#11's only code change, gui.tsx discard()): capture the live
  session before endLive, restore the composer to the baseline after endLive
  sets done (an in-flight decode never writes after it; runUtterance checks
  done), guarded text !== baseline, best-effort try/catch, cancel toasts
  nothing. Non-live + toggle-off unchanged (session undefined). Probe1 RED on
  base / GREEN with restore. #10 immediate-stop-on-cancel preserved.
- Enter-to-stop: no code - exists + safe. Capture-phase handler blocks a plain
  Enter during recording||busy and stops; finish() replaces the draft in place.
  autoSend edge: fires only when the composer is empty (baseline+draft) and
  sends the cleaned FINAL transcript, never the raw draft (probe2). Both
  triggers share toggle/start/finish/discard.
- Cadence observed (probe4, real-time 280 s): 65 sends / 74 busy-skips, max
  concurrent decodes 1 (no pile-up), update interval 2.0 s early -> 12.1 s late
  (max 14.1), event-loop drift <=25 ms: graceful + responsive INSIDE the
  decodable range. Adaptive cadence = spec #7 watch item, not built.
- CAP acceptance BLOCKED - engine hard ceiling ~400 s. The pinned engine
  (sherpa-onnx v2.0.4 + Parakeet TDT 0.6b v3 int8, nemo_transducer) decodes
  395 s OK (5964 chars) but 405/415/420/480/540/590 s FAIL (exit 0xC0000409,
  onnxruntime self_attn/Add_2 broadcast error - a shape/sequence-length
  ceiling, fast crash in the first forward pass, not timeout/OOM). COORDINATOR
  INDEPENDENTLY RE-RAN the bracket: 395 OK / 405 FAIL, reproduced. The resident
  ws-server dies at the 420 s tick. MAX_SECONDS=600 (wav.ts:2) exceeds the
  ceiling by ~200 s, so a ~400-600 s recording crashes the final pass AND kills
  the live server. This is a PRE-EXISTING engine limit (the pre-remake final
  pass fails past ~400 s too), surfaced by #11's acceptance - NOT caused by the
  live remake. It falsifies spec #7 user story 23 + "max-utterance-length must
  cover the 10-minute cap" + the "10-minute recordings" watch item. Scaling
  facts: RTF 0.028@60s -> 0.062@360s (superlinear); memory ~2.84 GB per 60 s
  decode, ~5 GB@280s, ~11 GB@360s (no per-utterance leak: 12x60s flat, probe3e)
  - the spec's ~650 MB-1 GB / RTF ~0.04 were SHORT-CLIP estimates. Beyond-cap
    assertWav backstop unchanged (probe5). Options (scope decision, none built):
    lower MAX_SECONDS below ~400 s / graceful guard past the ceiling + upstream
    model-fix issue / accept + document the limitation.
- CAP RESOLVED (user decision, 2026-12-11): LOWER the cap to ~5 min. MAX_SECONDS
  600 -> 300 (wav.ts:2) cascades to MAX_BYTES, the meter auto-stop, the "max 5
  min" message, and MAX_UTTERANCE_SECONDS (360, under the ceiling). Corrected the
  four now-false comments that assumed 600 s / RTF ~0.04 (live-server.ts
  UTTERANCE + MAX_UTTERANCE, parakeet.ts TIMEOUT + EXTRACTION). Tests derive from
  MAX_SECONDS (wav.test.ts uses MAX_SECONDS+60) so they adapt unchanged; 49/49
  green. Cap fix 27e3d68, merged 3438b2e. VERIFIED: a 300 s decode = OK in
  17.6 s (4523 chars), inside the bracketed safe range. Coordinator implemented
  directly (one constant + comments), not a subagent. Spec #7 + ticket #11 still
  carry the falsified 10-min claims - to be corrected when tickets resolve.
- Evidence: %TEMP%\opencode\ticket11-probe\ (probe1-5 + sweep/bracket outputs).

## #20 insert() DOES follow clicks (source-verified); decided, implemented, merged

- Source-verified (anomalyco/opencode v2.2.5 + dev): composer onPointerUp ->
  updateCursor -> store cursor; insert() = addText splices AT the stored
  cursor. setText always resets cursor to end. No cursor read in the plugin
  API. Notes + sources: %TEMP%\opencode\live-dictation-remake-notes\
  fix-20-cursor-insert.md (fetched upstream files in fix20-probe).
- RETEST-1 VERDICT OVERTURNED: "insert ignores bare-click positions" (archive
  #17b entry) is NOT supported by source. Why words landed at the end: the
  session's FIRST placement is setText(baseline+draft) -> cursor to end; a
  click before that tick (~2 s after speech onset) is erased. Click AFTER
  first placement would land mid-text -> post-write check yields.
- FEASIBLE design (layout-agnostic): rendered becomes a TEMPORAL record;
  per-tick change detection = text() !== lastText (clicks don't change text
  -> no yield; typing/deleting -> yield, edits-win kept); extendDraft rides
  unchanged (temporal); post-insert length accounting; linear flag tracks
  whether inserts land at the end. Cancel: setText(baseline) when not
  yielded - safe in both layouts. Spatial sessions CANNOT get in-place final
  repair (no delete API).
- DECISIONS (user, 2026-12-11): (1) FIRST PLACEMENT = INSERT (follows
  cursor from word one; the "stale cursor" risk is a FEATURE - the user
  wants dictation to start where the cursor is). (2) SPATIAL END = keep
  words in place + honest toast (auto-repair off in cursor mode); NO
  clipboard. (3) CONTRACT CONFIRMED: click = redirect, typing/deleting =
  yield (#21 auto-append unchanged). CLARIFICATION: the PRIMARY scenario
  is BETWEEN sessions - stop dictation, click mid-text, start a NEW
  dictation session; words must land at the cursor held when dictation
  started (host persists the click cursor per composer draft - covered).
- Empirical protocol delivered (optional; the post-implementation
  acceptance test is the real check); user has not reported running it.
- IMPLEMENTED + MERGED (fix-20-cursor-insert 2ce8ed3 + review fix c120ec3,
  merged 05edf47). State: lastText + linear flag; rendered = temporal record;
  tick: text() !== lastText -> yield (clicks don't change text); FIRST
  PLACEMENT = insert; post-insert insertOutcome accounting (race -> yield,
  mid-text -> spatial, no yield). finish(): linear -> setText repair;
  spatial -> keep + honest toast (no clipboard); yielded -> #21 auto-append.
  discard(): restore baseline only when !yielded AND current === lastText
  (COORDINATOR REVIEW FIX c120ec3: the old !yielded-only guard could erase
  an edit typed after the last tick - window up to ~12 s on busy decodes).
  userEdited REMOVED (lastText guard equivalent in linear mode by invariant,
  layout-agnostic in cursor mode; implementer D1 - accepted). planDraftWrite
  reshaped (yield decision -> glue). GLOSSARY: linear/cursor session entries.
  Suite 72/72 (2 out, 2 in), check + bundle green, dist committed. Impl
  notes: %TEMP%\opencode\live-dictation-remake-notes\fix-20-impl.md.

## #21 - MERGED (177412f): auto-append post-edit speech on yield

Replaces #17b's clipboard delivery (user: post-edit words "don't get
added"). spokenAfter pure seam + finish() yield branch appends at the
end, two-variant notice. Retest 3 B failed on seam duplication -> #22.

## Retest 3 (2026-12-11, user) - A core WORKS; B fails (#22); A notice (#23); C/D pass

- A (between-sessions gap fill): words land at the cursor - the core
  feature works. But the "cursor mode - corrections off" notice fired on
  the PRIMARY workflow: "this doesn't need to happen... Only maybe while
  you move the cursor while live speaking. Not while a dictation starts."
  -> #23: repair in place when the placed block is contiguous + uniquely
  locatable (no notice); scattered placements keep words + notice.
- A2 (mid-session click): report ambiguous ("You're now above"); asked.
- B (#21 auto-append): FAILED - "Looks like it all just got doubled up
  instead." Mechanism confirmed by simulation: spokenAfter's sig-LCP seam
  stops at the first revised word in the final decode and appends the
  whole tail - most of it already on screen. -> #22: LCS seam anchored on
  the rendered draft's END.
- C (normal end-dictation + repair): PASS. D (cancel restores): PASS.

## Retest 4 (2026-12-11, user) - A/A2/B PASS; freeze in pure dictation = #24

- A (between-sessions gap fill): PASS - words at cursor, NO notice (#23
  works). A2 (mid-session click): PASS. B (auto-append): PASS - no
  doubling (#22 works). C (normal repair): PASS. D (cancel): PASS.
- FREEZE during B (PURE dictation, no edit ever happened): live words
  stopped after "...I'm gonna edit out"; everything else appeared only
  at the final pass. Mechanism CONFIRMED by code-read:
  recoverSingleRevision aligns words POSITIONALLY - a word-count-
  changing head revision (gonna -> going to; numbers) shifts every
  following word -> "rephrase" guard -> permanent tick rejection. Same
  root cause as retest 2's speed wobble. -> #24 filed (ready-for-agent,
  dispatched -> K:\wt\24 fix-24-freeze): LCS head alignment with tuned
  coverage threshold; probe-first (fix18-probe harness + segmentation
  content); absorbs the wobble work item.
- User chose KEEP FILLING AT THE CURSOR for mid-dictation edits (keeps
  live words at the cursor; replaces #17 silent yield + #21 auto-append
  delivery) + CLEAR-EDGE DECISION: an empty composer STOPS dictation
  (deliberate silence beats refilling): -> #25 design COMPLETE
  (ready-for-agent, blocked-by #24 - serialized, both touch the tick
  flow). Design sketch in the issue body.
- #17/#18/#21/#22/#23 stay OPEN: features pass, but #24+#25 change
  delivery semantics again; resolve at the final retest.

## #24 MERGED (0221d42 via fix-24-freeze 58c9339) - freeze fix + review

- Probe (real engine, 71 s TTS: gonna/wanna + "5.0"): BASE reproduces
  the freeze - renders @2-14 s, stable number reformat "5." -> "5.0," @16 s
  kills all 27 remaining ticks. Fix replay: 35/35 ticks render, maxGap
  2 s. Outputs: %TEMP%\opencode\fix24-probe\.
- Fix: third recovery path recoverByWordAlignment - word-level LCS (shared
  alignWords helper extracted from #22's seamWord; spokenAfter rides it),
  coverage threshold LCS_COVERAGE = 0.75 (reject band 22-67%, accept band
  89.5-98.3%; asymmetric costs: wrong-reject = permanent freeze,
  wrong-accept = post-seam words only). #18's single-revision path KEPT
  (its seam skips the revised word; LCS raw tail would re-append it).
  Mid-word continuation at the LCS boundary is threshold-exempt
  (self-validating). boundarySuffix carries the #18 seam rules. Suite
  74 -> 79 (5 new blocks, none existing adapted). GLOSSARY updated.
- Coordinator review: code + GLOSSARY + tests verified; merge gates
  79/79 + check 0. Residual risks: (1) a revision at the rendered TAIL
  can transiently duplicate the revised word ("gonna going to") until
  the final pass repairs - accepted caveat, documented in code; the
  duplication does not cascade (rendered grows past it). (2) Theoretical
  deadlock: short rendered (< ~4 significant words) + >=2 stable
  revisions keeps coverage under threshold -> freeze; probe never hit
  it; WATCH in retest. (3) Probe never produced a literal gonna->
  going-to flip (same positional-shift mechanism exercised via the
  number reformat).

## #25 MERGED (3c4f5eb via fix-25-keep-filling ec45677) - keep filling

Coordinator review: full diff verified (tick/finish/discard + seams +
GLOSSARY + tests). yielded -> userEdited + stopped ("empty"|"switch"|
"race") + sessionKey identity guard (SessionRef.key; per-tick AND
finish-time - a post-last-tick switch would otherwise deliver into the
NEW session via the route-following composer handle). Text divergence
no longer yields: textObservation pure seam -> edited (keep filling at
cursor) | stop-empty (rendered words + empty box -> one-time notice,
never re-insert) | unchanged. Race -> stop + unrecorded. finish():
stopped-empty/switch/identity-mismatch deliver NOTHING; edited includes
a between-tick divergence term (the linear repair would erase it);
unedited-linear -> setText repair; everything else -> placeCorrection
(#23 unchanged). discard(): baseline restore only when !userEdited &&
stopped undefined. spokenAfter + wordsWithStart REMOVED (#21 delivery
superseded); alignWords/splitWords kept (#24). GLOSSARY: Yield +
Auto-append replaced by Keep filling + Stop-on-empty; Baseline/Final
pass/Cursor session updated. Suite 79 -> 81. Gates green, dist
committed. Noted for #12: the #23 notice wording ("cursor mode") now
also covers edited sessions with a broken block - reword.

## Branch cleanup after v0.6.0 (2026-12-11, user request)

Deleted local branches after the release. Merged (git branch -d):
live-dictation-remake @ 7cab265, parakeet-backend @ 18d73dc. Force-deleted
(-D, superseded port-era work; every feature re-implemented in main -
mic picker, silence trim, listening timer, recording cap, README rows -
the exact patches predate the Parakeet rewrite): windows-live-dictation
@ 6fad55c, windows-live-dictation-v2 @ dc1dbc5. Deleted on origin:
parakeet-backend, windows-live-dictation, windows-live-dictation-v2.
main's upstream repointed from fork/main (the archived old repo) to
origin/main. Hashes recorded here so any tip stays recoverable from the
object store. fork/* and upstream/* remote refs left untouched.
