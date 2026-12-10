# Ledger: Parakeet backend (branch parakeet-backend)

Task: replace whisper.cpp with Parakeet (sherpa-onnx) as the native engine
(2026-12-10). Branch `parakeet-backend` from main (4f35bd7, v0.4.2).
Grilled (2 rounds), PRD confirmed by user, spec published (issue #1),
tickets published (#2-#4). Execution under the implement-spec skill; see
RESUME below.

## RESUME (fresh sessions; updated 2026-12-11)

- State: #2 done + closed on the tracker (repo infra; origin = the new repo
  now). #3 implemented + merged into parakeet-backend (8536b7e, 25/25 tests,
  gates green) - awaits the user's Desktop hand-check; #3 closes on that
  confirmation comment, which gates #4 (docs/release/cleanup). Next: the
  code-review pass on the integration branch, then the hand-check test list.
- Spec: https://github.com/OnlyHelion/opencode-voice-dictation/issues/1 ;
  tickets are its sub-issues: #2 infra (CLOSED), #3 tracer slice, #4
  docs/hygiene/commit/push/cleanup.
- Tracker: always pass `--repo OnlyHelion/opencode-voice-dictation`
  explicitly. Conventions: docs/agents/issue-tracker.md (retargeted
  2026-12-10; the retarget edits are uncommitted - #4 scope).
- This checkout: branch `parakeet-backend`; worktrees K:\wt\2
  (ticket-2-repo-infra) + K:\wt\3 (ticket-3-parakeet-engine), both merged,
  removal pending. Tree dirty with the tracker-retarget edits (AGENTS.md /
  docs/agents/*) - uncommitted until the release commit after hand-check.
- Canonical design record: the PRD section below + the execution entries at
  the end. The finished 2026-12-10 research/spike/draft sections are
  archived: docs/ledgers/archive/parakeet-backend-archive-2026-12-11.md
  (grep it; the superseded "Rewrite design (draft)" is there too).
- Subagent rules: global AGENTS.md (never two subagents in one worktree;
  notes files under %TEMP%\opencode\opencode-dictation-notes\). Spike
  artifacts (runtime, model, clips, ws-test.mjs) in %TEMP%\opencode\parakeet-spike\.

## PRD (destination doc, 2026-12-10)

Problem: whisper.cpp engine - hallucination classes (silence tails, ghost
repeats), slower decode, model-picker complexity users must understand.
Parakeet TDT 0.6b v3 tests better (clean silence, no repeats, RTF ~0.04).

Solution: Windows-only plugin; engine = sherpa-onnx + Parakeet TDT 0.6b v3
int8 bundle. Final pass = sherpa-onnx-offline.exe CLI spawn (JSON .text).
Live dictation ripped out; the liveDictation SETTING stays as a placeholder
for a future remake. Trailing-silence trim + no-speech gate dropped. One
fixed model bundle, auto-downloaded with confirm dialogs (runtime ~27 MB +
model ~465 MB tarballs, size+sha256 verified via GitHub API digest).

User stories:

- Dictate: record, wait briefly, final transcript replaces composer text.
- First use: two confirm dialogs (runtime, model), progress pills, then ready.
- Silent/glitch recording: empty transcript -> "No speech detected" toast
  (Parakeet returns empty text on digital silence - verified in spike).
- Settings show only what works: shortcut, push-to-talk, auto-send, live
  toggle (placeholder, currently inert), input device.

Implementation decisions (settled by grilling rounds 1-2):

- Engine facts: sherpa-onnx v2.0.4 release tarballs (win-x64/arm64
  shared-MD-Release-no-tts; no macOS - dropped); model = asr-models tag
  sherpa-onnx-nemo-parakeet-tdt-0.6b-v3-int8.tar.bz2 (487,211,443 B).
  CLI flags: --print-args=false --tokens --encoder --decoder --joiner
  --model-type=nemo_transducer --num-threads=N <wav>. "transducer" CRASHES
  (vocab_size metadata); nemo_transducer single-loads (~1.3 s). Output:
  JSON line, use .text. Threads: keep physical-core cap (PowerShell CIM;
  darwin path dropped). TIMEOUT 120 s kept; MAX_SECONDS 600 kept (10-min
  worst case ~25-30 s final pass - accepted, no live drafts).
- Dirs (Windows-only now): runtime %LOCALAPPDATA%\opencode-dictation\sherpa,
  models %LOCALAPPDATA%\opencode-dictation\models. MUST differ from the old
  whisper runtime dir (... \bin) so post-hand-check cleanup cannot touch it.
- Live machinery ripped out: chunks.ts, server.ts, recorder tap/chunk(),
  LiveSession/draft UI, transcribeChunk/startChunkServer/stopChunkServer
  Ipc. liveDictation setting + settings row KEPT (inert, honest description).
- Trim/gate dropped: trimTrailingSilence + its tests deleted; SOUND_LEVEL
  stays (meter pill). Watch items for hand-check: zero-sample WAV (mic
  glitch) may surface a decode error instead of the toast; very quiet real
  speech could decode stray text (sherpa #4024 family) - normalisation
  DEFERRED until hand-check evidence.
- macOS dropped entirely: os gate -> ["windows"], darwin code paths
  (sysctl, BINARY_DIRS, mac dirs) deleted.
- Repo: standalone OnlyHelion/opencode-voice-dictation (PUBLIC), full
  history + branches pushed. Fork OnlyHelion/opencode-dictation STAYS ALIVE
  (PR #2/#3 heads live there); old origin remote renamed "fork", upstream
  (qonto) kept. package.json repository/homepage/bugs + README + AGENTS.md
  issue-tracker section point at the new repo. Local dir stays
  K:\OpenCode Dictation (opencode.jsonc plugin path keeps working).
- Release hygiene: Ipc id -> opencode-dictation.parakeet; version 0.5.0;
  package description -> Parakeet/sherpa-onnx; commits DCO signed; dist
  bundle committed with source (repo invariant). NO commits until the user
  hand-check passes; after it passes: commit, push, then delete the old
  whisper artifacts (%LOCALAPPDATA%\opencode-dictation\bin 23 MB +
  ~/.local/share/whisper-cpp 1,153 MB) on user confirmation.
- Old stored settings: effect Schema ignores excess keys (verified) - the
  dead model/language values need no migration.

Testing decisions: node --test unit tests (parseSherpaOutput, clampThreads,
writeVerified, formatSize, hasModelFiles, settings shape) first (red-green);
gates = npm run test + npm run check (oxlint/oxfmt/tsc) + npm run bundle;
acceptance = user hand-check in Desktop (working-tree plugin path).

Out of scope: live dictation remake, quiet-input normalisation, macOS,
CUDA/GPU provider, whisper fallback engine, upstream PRs.

## Tickets (GitHub issues on the new repo)

PUBLISHED 2026-12-10 (to-tickets skill; breakdown approved by user with
"yes"; gh 2.102 native sub-issues + blocking edges; bodies from
%TEMP%\opencode\opencode-dictation-notes\ticket-{1-infra,2-tracer,3-docs}.md):

- #2 Repo infra: migrate to opencode-voice-dictation (history, branches,
  remotes). Blocked by: none. Sub-issue of #1. ready-for-agent.
- #3 Parakeet dictation end-to-end (tracer slice). Blocked by: none
  (implementation is local; push happens in #4). Sub-issue of #1.
  ready-for-agent. Closing requires the user Desktop hand-check, recorded
  as a comment; that confirmation gates #4.
- #4 Docs, release hygiene, commit, push, legacy cleanup. Native blocked-by
  #2,#3 (verified OPEN). Sub-issue of #1. ready-for-agent.
- Frontier (2026-12-11): #2 CLOSED; #3 merged, closing on the hand-check;
  #4 blocked by #3. #1 (spec/parent) never modified.
- (Pre-publication draft list removed 2026-12-10; the published issues
  #2-#4 above are canonical.)

## implement-spec execution (started 2026-12-11)

- User loaded the implement-spec skill: execution follows the skill's model
  (integration branch + per-ticket worktrees + coordinator merges), which
  supersedes the sequential single-worktree plan above. Reconciliation with
  the "no commits until hand-check" convention: that convention gated the
  RELEASE (version bump, DCO commits, push, legacy cleanup = #4, still
  gated on the hand-check confirmation that closes #3). Under the skill,
  ticket branches carry their own commits and the coordinator merges them
  (--no-ff) into the integration branch as tickets land; those local merge
  and ledger commits are development history, not the release. No remote
  receives the release before hand-check; #2's history/branch push is its
  sanctioned scope (tickets approved 2026-12-10).
- Integration branch: parakeet-backend (at main 4f35bd7). Worktrees:
  K:\wt\2 -> ticket-2-repo-infra (#2), K:\wt\3 -> ticket-3-parakeet-engine
  (#3). Two fresh implementer subagents (general, tdd) dispatched 2026-12-11.
- #4 waits: native blockers #2/#3 not closed yet, and its commits are gated
  on the hand-check confirmation comment on #3.
- Pre-commit hook enabled (core.hooksPath=.githooks): rebuilds and fails
  when dist/ is unstaged - ticket branches stage the rebuilt bundle with
  source (repo invariant); #4 re-verifies at release time.
- Working notes per ticket: %TEMP%\opencode\opencode-dictation-notes\
  (ticket-2-infra-work.md, ticket-3-parakeet-work.md). Spike artifacts:
  %TEMP%\opencode\parakeet-spike\.

## Ticket #2 execution (2026-12-11, done)

- Remotes switched (repo-global): origin -> OnlyHelion/opencode-voice-dictation,
  old origin renamed "fork", upstream (qonto) kept. Ticket-2 branch (K:\wt\2)
  stayed at 4f35bd7, no commits (coordinator merge was a no-op).
- Pushed to the new repo: main + parakeet-backend (4f35bd7), windows-live-dictation
  (6fad55c), windows-live-dictation-v2 (dc1dbc5), tags v0.3.1-v0.4.2. Default
  branch = main, repo PUBLIC. ticket-2/ticket-3 WIP branches intentionally not pushed.
- Fork verified untouched (ls-remote identical); upstream PRs #2/#3 OPEN on
  qonto with head branches windows-live-dictation / -v2 intact. NOTE: PR checks
  must target qonto/opencode-dictation - the fork never hosted PRs, so
  `gh pr view --repo <fork>` cannot resolve them (the #2 brief's command was
  mis-specified; verified against qonto instead).
- Side effect for #4 to consider: `git remote rename` re-pointed branch tracking of
  main / windows-live-dictation / windows-live-dictation-v2 at fork/*; left unchanged
  (outside #2's instructed scope).
- #2 closed on the tracker 2026-12-11 (evidence comment posted).

## Ticket #3 execution (2026-12-11, done - hand-check pending)

- Branch ticket-3-parakeet-engine: 3ecfcf6 (engine module + seam tests) and
  fea223f (end-to-end swap + dist); integration tip a38de77 merged clean;
  coordinator merge 8536b7e (--no-ff, DCO-signed, hook green: 25/25 tests,
  check + bundle pass on the merged tree).
- New src/parakeet.ts replaces whisper.ts: nemo_transducer CLI spawn, JSON
  .text parsing (silence = valid empty), verified downloads (v2.0.4 +
  asr-models, API digest at download time, tar --strip-components=1) into
  %LOCALAPPDATA%\opencode-dictation\{sherpa,models} (deliberately not the
  legacy \bin).
- Ipc opencode-dictation.parakeet: check/downloadRuntime/downloadModel/
  transcribe({wav}) only; os windows-only; decline now toasts clearly.
- Deleted: whisper engine, live machinery, trim/gate, Model/Language rows +
  browse machinery, macOS paths; liveDictation stays an honest inert
  placeholder. Tests 25 pass at the pure-export seams; check/bundle green;
  dist rebuilt and committed with source.
- Deviations noted: composer insert (not setText-replace; live-draft semantics
  are gone) per the unchanged PTT/auto-send flow; dialog sizes show
  API-reported decimal MB via formatSize; runtime asset picked by arch
  (x64/arm64); digest from the API at download time, not pinned (per spec
  wording + whisper precedent).
- Dev-time engine runs confirmed transcript + silence behavior (clip-silence
  -> "text": "" exit 0; 10.3 s clip decoded ~2.9 s). Awaits the user's
  Desktop hand-check (first-run dialogs, dictated sentence, silent-recording
  toast); watch items: zero-sample WAV (pass-through, engine behavior
  unknown), very quiet speech, long-clip wait. #3 closes on that
  confirmation; #4 gated behind it.

## Code review round (2026-12-11)

- Two-axis review of main 4f35bd7..6a23e0c (implement-spec step 7); notes:
  %TEMP%\opencode\opencode-dictation-notes\{standards,spec}-review-parakeet.md.
- Standards: 5 documented-standard findings, all docs-side (AGENTS.md Key
  invariants + package.json description + docs/debugging.md contradict the
  shipped Parakeet code) -> #4's explicit scope (its ticket body assigns
  them; gated behind hand-check). Smells: liveDictation placeholder
  SUPPRESSED (spec-mandated); decline-toast duplication FIXED;
  downloadRuntime/downloadModel duplication, ModelBundle clump, SOUND_LEVEL
  placement in wav.ts recorded as deferred judgement calls (repo precedent:
  windows-port left its judgement calls unfixed).
- Spec: extraction inheriting the 120 s decode timeout FIXED (separate
  EXTRACTION_TIMEOUT_MS = 600 s); size sanity caps kept (defensible
  hardening); insert-vs-replace ("replaces the composer text" vs
  composer.insert) surfaced to the user at hand-check (matches main's
  non-live behavior + story 13); zero-sample WAV watch item per spec's
  Further Notes.
- Fixes commit b9f338f (DCO-signed, hook green, dist rebuilt with source):
  run() takes the timeout explicitly, extract() uses EXTRACTION_TIMEOUT_MS;
  gui.tsx decline toast -> shared DECLINE_DESCRIPTION. 25/25 tests.
- Cleanup: worktrees K:\wt\2 + K:\wt\3 deregistered; branches
  ticket-2-repo-infra + ticket-3-parakeet-engine deleted (both merged). The
  empty dirs could not be deleted: a server/PTY-daemon handle holds them
  (subagent sessions moved + interrupted); delete after the next Desktop
  restart. K:\wt\35 + K:\wt\36 predate this task - left untouched.
- Hand-check pending; #3 closes on the user's confirmation comment; #4 gated.

## Hand-check passed + #3 closed (2026-12-11)

- User Desktop hand-check PASSED: download dialogs+downloads OK; 30 s
  dictation with mid-speech silence clean (punctuation/casing on; "I'll
  I'll" = real stutter, verified with the user - no ghost repeats; "Sorry,
  that's a hiccup" = the user's own words about the mic); silence ->
  no-speech toast OK; PTT hold/release OK; settings show only working
  controls + inert live placeholder OK; decline test skipped at user's
  choice; zero-sample WAV watch item not exercised (remains a watch item).
- Decision: insert-at-cursor CONFIRMED as desired ("I might want to add
  something in the beginning or replace something later") - supersedes
  the spec's "replaces the composer text" wording; no code change.
- Quiet speech: close-range whisper picked up fine; whisper at distance
  weak (mic pickup, not engine) - gain normalisation stays deferred.
- User gave the go for legacy cleanup: YES - #4 deletes the old whisper
  runtime dir (~23 MB) + legacy model dir (~1.15 GB); the HF-cache fp32
  Parakeet export is untouched (separate decision). New \sherpa + \models
  dirs verified present and untouched afterwards.
- #3 closed on the tracker with the confirmation comment; #4 unblocked
  and dispatched (docs/hygiene/commit/push/cleanup, main worktree).

## Ticket #4 execution (2026-12-11, done - released)

- Docs aligned with shipped code + retarget finalised: README (Windows-only
  Parakeet, new repo URL, settings table w/o model/language, Live dictation
  section), AGENTS.md invariants (sherpa-onnx, Ipc .parakeet, \sherpa+\models
  dirs, windows gate), debugging.md (trim + Browse sections removed),
  docs/agents/* (origin = new repo; bare gh resolves to fork). Commit 1d36f1f.
- package.json 0.5.0 + metadata -> new repo: acba355; annotated tag v0.5.0
  (bumps-are-tagged pattern). Gates: 25/25 tests, check clean (oxfmt fixed
  the README table), bundle green, dist unchanged. Pushed: origin/
  parakeet-backend 4f35bd7..acba355 + tag v0.5.0 (ls-remote verified).
- Legacy cleanup (user go): deleted %LOCALAPPDATA%\opencode-dictation\bin
  (23.9 MB, whisper-era build) + %USERPROFILE%\.local\share\whisper-cpp
  (1.21 GB, 3 ggml models); \sherpa (80.1 MB) + \models (671.3 MB) verified
  byte-identical afterwards; HF cache untouched.
- Left: .githooks Homebrew PATH line; CI = ubuntu + main/PR-only triggers
  (release-branch push didn't trigger CI); package author "Qonto".
- Coordinator: #4 + #1 (spec) closed after verification; ledger commits
  pushed to origin. Spec complete.
- Post-release (user request 2026-12-11): main fast-forwarded to
  parakeet-backend and pushed to origin; CI (main/PR triggers) now runs on
  the new repo. parakeet-backend kept as the integration branch.
- CI note: pushes to main still queue NO workflow runs (zero ever, incl.
  the empty-commit retrigger ea8e3b8); workflow active + Actions enabled
  per API. User to check the Actions tab (option 2).

## Code hygiene round (2026-12-11) - ticket #6

- Three recorded smells fixed in ticket-6-code-hygiene (base ea8e3b8), three DCO
  commits, hook green each: faaece2 ModelBundle type (four model paths as one; pure
  modelFilesIn seam, +2 tests, 27/27); 5887d29 shared downloadAndExtract helper
  (downloadRuntime/downloadModel thin; I/O glue, no pure seam); d02570c SOUND_LEVEL
  wav.ts -> recorder.ts (only reader: the meter). Behaviour-preserving: same flags,
  labels, errors, values; gates + hook green; dist rebuilt with source; decline
  toast + liveDictation untouched. package-lock root-version sync 0.3.1->0.5.0 rode
  into faaece2 (npm-install side effect). Merge with parakeet-backend: up to date.
- Coordinator: merged as dd2df3c (--no-ff, hook green 27/27), pushed; #6 closed
  on coordinator review (no user-visible change -> no hand-check needed).

## Ticket #5 execution (2026-12-11, done - Desktop retest pending)

- Branch ticket-5-shortcut-toast-bug: e204ec8 (#5 fix) + merge fdd6135 with
  parakeet-backend tip 1475f14. #6 code-hygiene landed mid-flight; integrated
  clean (one test signature fix: modelDir -> model: ModelBundle). DCO, hook green.
- Root cause (real-engine probe): quick Ctrl+D tap under PTT -> near-zero
  recording; <80 samples (5 ms) give the frontend conv input {0,128} and
  onnxruntime aborts (exit 0xC0000409); transcribe() quoted the raw ANSI stderr
  line into the toast. >=80 samples decode fine. Spec's zero-sample watch item.
- Fix (parakeet.ts): transcribe() returns "" for !hasDecodableSamples (guard, no
  spawn) -> existing "No speech detected" toast; failure quotes sanitised
  (stripAnsi + engineFailureQuote). wav.ts exports HEADER_BYTES. gui/recorder
  unchanged. Deviation: sub-5 ms crash guard is a user-authorised narrowing of
  the removed no-speech gate (ticket #5). Dictation + silence unchanged (e2e).
- Tests 32/32 (+5 pure-seam); check/bundle green; dist rebuilt. E2e vs spike
  engine: zero/79 -> "" (guard), 80/silence -> "", clip-fine -> transcript.
- Coordinator: merged as 143b008 (--no-ff, hook green 32/32), pushed; main
  fast-forwarded; #5 closed with the evidence comment. Desktop retest item:
  quick Ctrl+D tap -> "No speech detected", never a raw log.

## Retest round (2026-12-11) - #5 confirmed by user

- User restarted Desktop (new bundle) and re-tested: a random dictated
  sentence landed clean (happy path); quick Ctrl+D tap while
  hold-to-dictate is on now behaves ("quick ctrl d works fine").
- #5's Desktop retest item confirmed; the issue stays closed. Deliberate
  silence not explicitly retested (fix subagent e2e-verified it against
  the real engine: 80-sample silence -> empty transcript -> no-speech
  toast).
- Branches synced at 39aa372 (main + parakeet-backend). CI: still zero
  runs on the new repo; user Actions-tab check pending.
