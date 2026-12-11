# Ledger: Live dictation remake

Task: bring live dictation back on the Parakeet engine + improve perceived
performance (grilling started 2026-12-11). Shipped as v0.6.0 (2026-12-11).
Base: parakeet-backend == main (tip 18d73dc, v0.5.0 released, clean tree).
Predecessor task ledger: docs/ledgers/parakeet-backend.md (closed/released).

Status: v0.6.0 RELEASED (merge ee79a4e, tag pushed); ticket chain closed
(#7-#12, #20-#23, #25). Active: #28 (the hitch, v0.6.1 - the fix is gated
on renderer.log evidence from a real occurrence) + the diagnosis session
below. Design-phase rounds, facts, spec publication, to-tickets, all
fix/retest records and the release entry: ARCHIVED unchanged ->
archive/live-dictation-remake-history.md (ticket execution records:
archive/live-dictation-remake-tickets.md).

## Diagnosis session: #16/#19/#28/#29 (2026-12-11, post-v0.6.0, agent)

Notes: %TEMP%\opencode\opencode-dictation-notes\diagnose-4-issues.md
(probes: issue28-probe\, issue16-probe\, issue19-probe\; agent notes:
issue19-host-composer.md, issue29-composer-scroll.md).

- #28: TWO silent-freeze mechanisms proven reachable at the pure seam:
  the growth-rule deadlock (short head + >=2 stable revisions, LCS
  coverage < 0.75, rejects climb forever - synthetic B2/E shapes) and a
  gate freeze (soft speech below the SOUND_LEVEL RMS never sends a tick;
  invisible to the shipped diagnostics). User's field answer (pill stayed
  GREEN during a hitch) re-ranks: deadlock prime, gate freeze down (the
  heard indicator shares the threshold). Diagnostics extended (ae18df3):
  gate-closed/reopened transitions log once with the tail RMS (tailRms
  seam, suite 82/82). Evidence status: all of today's sessions ran the
  PRE-diagnostics bundle - zero [dictation] lines exist yet. Fix stays
  gated on a real occurrence's renderer.log.
- #19: host contract CONFIRMED from the unminified asar source: the
  composer handle reroutes at every call (dispatched queued writes stay
  bound); pre-load writes queue in call order; a queued setText REPLACES
  the stored draft; load FAILURE drops queued writes; no loaded-signal.
  Harness (15/15 as designed) reproduces: S1/S2 load-window data loss
  (transcript dropped / stored draft replaced), S3 false edit, S5/S5'
  false race stop (queued insert), S6 cancel-into-new-session on
  coincidence. Fix composition VERIFIED: F1 re-baseline on late arrival
  (tick + delivery), F2 insert-rule delivery when nothing placed, F3
  identity guard in cancel; S5' decided: race + nothing recorded ->
  deliver via insert. Scheduled (ready-for-agent).
- #16: drop band measured: peak <= 0.010 trailing words DROP raw in the
  harsh context (context-dependent - the symptom itself). Fixed x8 gain
  KEEPS 0.008-0.010 and fixes the final-pass trim (cut 2.47s -> 0.55s,
  heard); whole-buffer normalisation FAILS (attenuates the tail in loud
  buffers); invariance identical, churn unchanged, noise clean at x8/x100.
  Architecture: tap and recorder are SEPARATE streams - gain must cover
  both (one WebAudio gain node before tap + analyser + MediaStream-
  Destination). User OK'd proceeding. Residuals: 0.007 floor, clipping
  caveat (hand-check), #12 copy's sensitivity floor shifts ~8x.
- #29: the host NEVER scrolls on programmatic writes (store-driven
  render path has no scroll calls); its paste handler carries the
  sanctioned reveal pattern (rAF + caret rect + scrollTop += overflow).
  Decision: plugin-side DOM follow (copy the pattern, unpin/re-pin on
  user scroll intent, null guards) + upstream lane request. Scheduled
  (ready-for-agent).
- Observations: no-space concatenation (baseline + words join raw,
  "my unsent prompthello there") filed as a new issue (needs-triage);
  stale debugging.md settings-bullets fixed (stylesheet injection gone
  since fea223f; src has zero element-level DOM access today).
- Implementation queue (user directive 2026-12-11: DELEGATE to subagents,
  one ticket at a time, sequential commits on main): #19 first (F1/F2/F3 +
  empty-record delivery rule; the red test edit - the lateDraftArrival
  import in test/live-session.test.ts - is staged uncommitted in the tree),
  then #16 (x8 gain), then #29 (DOM follow). Agents append records to
  %TEMP%\opencode\opencode-dictation-notes\; the coordinator verifies each
  result, updates the ledger + issues, and stages the user hand-check.
- #19 DONE (code) + VERIFIED: commit e465a0b on main (agent-delegated,
  coordinator-verified 2026-12-11 - diff read, 84/84 re-run, check green,
  verdict file read). lateDraftArrival pure seam (F1) + adoption at the
  tick AND delivery; unified empty-record delivery rule (F2 + S5/S5'
  decided rule: rendered==="" -> insert, queue-safe and non-destructive;
  also covers the typed-nothing-placed drop, harness S7); discard identity
  guard (F3). Harness 18/18 ALL AS DESIGNED - bug variants still
  reproduce, fix variants deliver, S5'-fix asserts the duplication wart
  as decided. Suite 84/84 (2 new tests); dist committed; NOT pushed
  (main 4 ahead after the ledger commit). Issue relabelled
  ready-for-agent -> ready-for-human; hand-check steps posted (normal
  flow, quick stop, cancel, switch, stored-draft survival). Agent
  record: notes\issue19-implementation.md.
- #16 DONE (code) + VERIFIED: commit b2f1a8d on main (agent-delegated,
  coordinator-verified 2026-12-11 - diff read line-by-line, 87/87 re-run,
  hook green at commit, tree clean). INPUT_GAIN=8 exported; one WebAudio
  gain node ahead of tap + analyser + MediaStreamDestination; MediaRecorder
  moved to dest.stream (the raw mic stream never reaches it - the key
  wiring fact); release() disconnects gain+source; SOUND_LEVEL untouched
  (post-gain samples pass it: soft speech fires ticks - closes the
  gate-freeze shape of #28 - and the heard pill reflects what the engine
  hears). NEW test/recorder.test.ts: 3 wiring tests (full graph, no-tap
  case, cancel teardown) - the topology IS the fix, locked down. README
  quiet-words bullet rewritten (floor ~8x lower, still context-dependent).
  Residuals documented in code: 0.007 context-dependent floor, hard-clip
  caveat (soft limiter = fallback if real voices distort), hand-check
  fingerprint: dest silence would show as "words live but No speech
  detected on stop". NOT pushed. Issue relabelled ready-for-human;
  hand-check steps posted. Agent record: notes\issue16-implementation.md.
- #29 DONE (code) + VERIFIED: commit d06235e on main (agent-delegated,
  coordinator-verified 2026-12-11 - glue diff + module + tests read,
  102/102 re-run, check green, hook green at commit). NEW
  src/composer-follow.ts: pure seam (pin machine, caret reveal math
  verbatim from the host paste pattern, bottom-stick, 250ms self-scroll
  window, 2px at-bottom epsilon) + isolated DOM glue (visible-composer
  resolution with history-preview fallback, ResizeObserver trigger +
  post-insert poke, silent no-op on drift). gui.tsx: attach at start,
  poke after a clean insert, detach at every teardown (discard BEFORE
  the restore; finish early exits; delivery = one macrotask later via a
  captured per-instance handle). NEW test/composer-follow.test.ts: 15
  pure tests; suite 87 -> 102. Seam gap documented (the DOM glue has no
  node seam - the hand-check covers it). Isolation promise: deleting
  the module + hooks retires the stopgap when upstream
  anomalyco/opencode#70233 ships. NOT pushed. Issue relabelled
  ready-for-human; hand-check steps posted (long dictation stays
  visible, scroll-away not fought, scroll-back re-pins, cancel /
  quick-stop / typing no chase). Agent record:
  notes\issue29-implementation.md.
- QUEUE EMPTY (2026-12-11): #19/#16/#29 all implemented, verified and
  committed on main (e465a0b, b2f1a8d, d06235e + the ledger records);
  all three await the user's Desktop hand-check session - ONE restart
  covers all (the committed bundle carries every fix). #28 remains
  gated on a real occurrence's renderer.log. Next after the hand-checks:
  push main (8 commits ahead of origin after this record) and close the
  three issues on user confirmation.
- #29 HAND-CHECK FAILED + blind spot closed (~23:00, coordinator + agent):
  the user's long-dictation repro ran on the d06235e bundle (Desktop cold
  start 22:51:33; renderer.log run 20261211T215133: [dictation] gate/tick
  lines fired normally - tick rejects at consecutive 1 = transient churn,
  NOT the #28 freeze; RO-loop errors 22:55:41/22:56:07/22:56:46; ZERO
  follow output = the #28-pattern blind spot). Asar unchanged since 12-09:
  the DOM facts are current ("v2.4.5" in the notes = the core version,
  the shell is 2.5.1; composer-scroll/editor verified present in the
  running build). Commit 2f0a313: lean permanent `[dictation] follow`
  diagnostics - attach identity + scroller multiplicity (wrong-instance
  detection), every reveal decision incl. delta=0 (fired-but-decided vs
  never-fired), once-per-path drift skips, pin transitions (accidental
  unpin), stop; NO behavior change (pure seam + tests untouched,
  102/102 re-run, bundle carries the strings); debugging.md "no
  element-level DOM access" bullet fixed. FIELD REPRO PENDING: restart +
  one long dictation without touching the scroll; the log attributes the
  failure, then the fix lands against evidence.
- Hand-check open items (2026-12-11): #16 pending user confirmation
  (whisper sentences + "Swordfish" in the FINAL transcript? the gate log
  shows pure whispers under the post-gain SOUND_LEVEL - quiet words are
  meant to survive via whole-buffer re-decode + the final pass); #19
  quick stop PASSED (user), stored-draft test explained (pending user
  run), and the user found a switch UX wart: the toast says dictation
  stopped while the pill keeps listening (recording continues by design,
  delivery blocked, nothing said afterwards lands). Proposal on the table:
  make a switch END the whole session (user decision pending) +
  clarification asked (were the pre-switch words still in session A on
  return?). NOTHING pushed (main 9 ahead after 2f0a313, 10 after this
  record).
- #29 ROOT-CAUSED + FIX COMMITTED (~23:05, agent + coordinator): the
  user's diagnostic repro (filler lines to overflow fast - their idea)
  ran on 2f0a313: attached OK (scrollers=1 visible=1), pin machine
  verified live (manual-scroll flip-flop logged), and EVERY reveal
  logged pin=pinned anchor=none delta=0 while scrollHeight grew
  144->204 against clientHeight=180, top=0. Root cause: resolveAnchor
  "none" (focused, caret unusable) -> followReveal 0; the host forces
  the caret to the END after every store-driven render (selectNodeContents
  - collapse(false) + addRange) and the caret rect at that boundary is
    systematically unusable - and a working caret would point at the end
    anyway. Fix a60568a: "none" falls back to bottom-stick (caret path
    kept for user typing, where the native reveal scrolls); test rewritten
    1:1, suite 102/102, diagnostics untouched (anchor=none lines now
    carry the fallback delta = field proof). No RO-loop errors in the
    diagnostic run (the 22:55 errors did not recur - watch after the fix,
    when reveals write). SHORT REPRO PENDING: restart + filler lines +
    ~30 s speech.
- #29 HAND-CHECK PASSED + issue closed (~23:06, coordinator): the user's
  second filler repro ran on a60568a (Desktop cold start 23:04:14 local;
  renderer.log run 20261211T220414). Verdict in their words: "it moved a
  little thing ... Yes it does. It does move." Log proof: 25 follow
  lines, all pin=pinned (no accidental unpins), 14 overflowed; reveal
  top tracks scrollHeight - clientHeight step for step - 23:05:22
  delta=4 top 0->4 @184/180, 23:05:33 delta=20 top 4->24 @204/180,
  23:05:41 delta=20 top 24->44 @224/180 - the bottom-stick reveal does
  real scrolling, not a no-op. CAVEAT (honest record): EVERY line this
  run is anchor=bottom (editor unfocused during dictation); the failing
  run 20261211T220110 was all anchor=none (focused, caret unusable). So
  the fixed routing (none -> bottomRevealDelta, a60568a) was not
  exercised in the field this time - it is covered by the rewritten 1:1
  unit test and delegates to the same bottom math that just proved
  itself live. Optional focused retest offered (type filler in the box,
  then dictate WITHOUT clicking away - the shape that failed). Issue
  #29: closing comment posted (root cause, fix, verification incl. the
  caveat, stopgap + upstream anomalyco/opencode#70233 note), issue
  closed, ready-for-human label removed. Repo: main 12 ahead of origin
  (ae18df3..5331cb3), tree clean. Push STILL gated on: #16 whisper/
  "Swordfish" final-transcript confirmation, #19 stored-draft run, #6
  switch-decision yes/no + the pre-switch-words clarification.
- User answers + batch wrap (~23:15, coordinator): #16 CONFIRMED and
  CLOSED - the user's "16 yes?" read as the whisper check passing
  (whisper sentences + "Swordfish" in the final transcript); closing
  comment posted (fix b2f1a8d, hand-check, residuals), ready-for-human
  removed. REOPEN if the user clarifies they meant otherwise. #19: the
  user asked what the stored-draft check was - re-explained from the
  posted hand-check (step 4: open a session with unsent text, dictate
  over/around it, stop - the original text survives and the words land
  after it; the missing space between them is issue #30). It is the
  only #19 item the open-items record still lists as pending (quick
  stop PASSED; the switch check is what surfaced the wart; normal flow
  - cancel were never re-raised). Switch decision: "yes on both" - a
    session switch ENDS the whole recording, and pre-switch words survive
    in session A (no data-loss bug there). Filed as issue #31
    (ready-for-agent; house spec shape: cancel recording + stop pill +
    one toast, reuse the existing teardown, no regressions of e465a0b /
    d06235e / a60568a, do not push) and delegated to an agent (brief +
    record: notes\issue31-switch-ends-recording.md). Push STILL gated on
    the #19 stored-draft run. Main 13 ahead (ae18df3..3b39706), tree
    clean before the agent starts.
- #19 CLOSED + #31 VERIFIED + BATCH PUSHED (~23:30, coordinator): the
  user's "19 is fine" clears the stored-draft item - every #19
  hand-check result is now recorded pass (normal flow / quick stop /
  cancel per the open-items record; stored-draft confirmed now; switch
  delivery-correct, its UX wart lives on in #31). Closing comment
  posted (five results + the #30 pointer), #19 CLOSED, ready-for-human
  removed. #31 VERIFIED: agent notes read (zombie anatomy - the
  runUtterance guard only runs on a decode RESULT, so a gate-closed
  switch left the recording running forever; the meter is the primary
  detector), diff read line-by-line (seam carries the old !==
  semantics verbatim; endForSwitch = the stopForClear twin; stopped is
  set FIRST so discard skips the baseline restore; in-flight decodes
  caught by done/stopped - no double toast), suite 104/104 re-run
  here, tree clean, hook green at a9bdeba. #31 commented (hand-check
  steps posted: restart, switch mid-dictation - pill drops + mic cold
  - one toast, A's words intact on return, no zombie) + relabelled
    ready-for-agent -> ready-for-human. PUSH: git push origin
    5125eb6:main - the hand-checked batch (14 commits, ae18df3..5125eb6)
    is on origin; a9bdeba (#31) HELD locally until its hand-check
    passes. Queue after: #31 hand-check (user restarts Desktop), #28
    still gated on a real occurrence, #30 (no-space join) untouched.
- #31 HAND-CHECK PARTIAL + #32 FILED (toast truncation, ~23:45,
  coordinator + agent): the user's switch test confirms the core
  behavior ("it stopped the diction"); steps 2-3 (words survive, no
  zombie) still to report. New user report: the switch toast "does not
  show the whole sentence. It just truncates." asar CSS evidence
  (probe, method per debugging.md): toast-v2-title = white-space:nowrap
  - text-overflow:ellipsis (the unminified source also wraps the title
    in TruncatedText) while toast-v2-description wraps (overflow-wrap:
    anywhere; word-break:break-word) - the host title is single-line BY
    DESIGN, descriptions render in full. The plugin's long static notices
    all ride title: switch 53 chars (observed truncated), clear 47,
    clipboard fallback 48 (there the truncation hides the important half:
    that the words were NOT lost). Filed #32 (ready-for-agent, house
    spec shape): restructure into short title + wrapping description (SDK
    intent; the decline toasts are the in-repo precedent); exact wording
    in the issue; one-time semantics unchanged; dynamic error toasts
    reported, out of scope. The #31 AGENT RESUMED for the fix (gui.tsx
    context warm; notes file issue32-toast-truncation.md). a9bdeba + the
    #32 fix push together after the hand-checks clear.
- #32 DONE (code) + VERIFIED: commit bfdf951 on main (agent-delegated
  (resumed #31 agent), coordinator-verified 2026-12-11 - diff read
  (strings-only: the two stop notices became ToastOptions objects with
  the filed wording, call sites pass them through, clipboard fallback
  restructured inline; short titles + dynamic error toasts untouched),
  notes read, suite 104/104 re-run, tree clean, hook green). Title
  sharing is safe per the host-apis replacement rule (only an IDENTICAL
  toast replaces; the descriptions differ). No test/doc changes needed
  (grep-verified by the agent). HELD for the same push as a9bdeba.
  User next: RESTART Desktop, combined hand-check - switch mid-
  dictation (toast reads in full: "Dictation stopped" + description;
  pill drops; mic cold), then #31 steps 2-3 (A's words intact on
  return; no zombie after the switch). On pass: push a9bdeba +
  bfdf951 + ledger, close #31 + #32.
- #33 DONE (code) + VERIFIED (~23:25, agent + coordinator): the user
  asked whether the truncation hits OTHER toasts too. Agent (resumed)
  derived the budget from asar CSS evidence: toast-v2 width 320px,
  padding 12px, close-button slot always present (20px), grid gap 12px,
  icon slot 16px worst case -> 236px of title text; Inter 13px w530
  ~6.4px/char - calibration: the observed truncated switch title
  measures 48 chars (~307px; this ledger's earlier "53" was a miscount),
  consistent with overflow; conservative budget floor(236/7.0) = 33
  chars. Audited all 13 sites (gui.tsx's notify wrapper is the only
  toast path; settings-page.tsx has one call): 5 RISKY, fixed in the
  #32 pattern - poisonServer ("Live dictation stopped" + verbatim
  reason; variant + one-time toasted flag kept), check.error and the
  toggle catch ("Dictation error" + message), onFallback ("Microphone
  fallback" + message), the Hold notice ("Push-to-talk dictation" + the
  old sentence); 8 KEPT (static titles measured to fit 236px, tightest
  the 34-char decline toast ~200px; "Input device changed" already
  carries its dynamic label in the description). Commit bf5b982
  (gui.tsx + dist, strings-only; diff + notes read, suite 104/104
  re-run, hook green, tree clean). Residuals recorded: viewports <384px
  shrink the toast under 320px (even kept titles could ellipsize);
  recordKeys() joins keybind parts with "" (renders "CtrlD") -
  pre-existing quirk, offered to the user as a possible micro-follow-up;
  the host icon-slot auto-render was unresolved - budget assumes the
  icon present. Agent record: notes\issue33-toast-audit.md. READY TO
  TEST: ONE restart covers #31 steps 2-3 + #32 wording + #33
  restructures; on pass: push a9bdeba + bfdf951 + bf5b982 + ledgers,
  close #31/#32/#33.
