# Ledger archive: Parakeet backend

Frozen snapshot: finished 2026-12-10 entries (tracker migration, runtime
research, integration surface, spike, user notes, spike results, verdict,
superseded rewrite draft). Grep it; do not expect it to grow. Parent ledger:
docs/ledgers/parakeet-backend.md.

## Tracker migration (2026-12-10, done)

- New repo created: OnlyHelion/opencode-voice-dictation (PUBLIC, empty - no
  history push yet, that is ticket 1). Fork OnlyHelion/opencode-dictation
  untouched (PR #2/#3 heads stay alive there).
- Labels: all five triage roles created on the new repo (2026-12-10;
  ready-for-agent at spec time, other four pulled forward with the retarget).
- Spec published as issue #1 (to-spec skill, seams confirmed by user,
  2026-12-10): https://github.com/OnlyHelion/opencode-voice-dictation/issues/1
  Spec copy: %TEMP%\opencode\opencode-dictation-notes\spec-parakeet-engine.md.
- NOTE: git remotes still point origin -> fork, upstream -> qonto. Remotes
  switch in ticket #2 (origin -> new repo, old origin -> "fork").
  `gh repo set-default` cannot pin the new repo until it is a remote, so
  docs mandate explicit --repo everywhere. docs/agents/issue-tracker.md,
  triage-labels.md and AGENTS.md retargeted to the new repo (2026-12-10,
  pulled forward from #4; #4 keeps README/AGENTS-content scope).

## Runtime research (2026-12-10, web)

- whisper.cpp cannot run Parakeet (different arch). Native node modules are out:
  AGENTS.md forbids install scripts (OpenCode Git install breaks) and Vite bundles
  the plugin. => engine = subprocess binary, same pattern as whisper-cli.
- sherpa-onnx supports Parakeet TDT 0.6b v3 as `--model-type=nemo_transducer`
  (encoder+decoder+joiner+tokens). 25 European languages incl. en.
- Model bundle: `sherpa-onnx-nemo-parakeet-tdt-0.6b-v3-int8.tar.bz2` from
  github k2-fsa/sherpa-onnx release tag `asr-models`. Verified via API:
  size 487,211,443 bytes, sha256 1495e91b59d7fc53ddca91f3431758ec99f8fa253fdb0e1e851be0f72b14b0f9.
  Contents: encoder.int8.onnx 622M, decoder.int8.onnx 12M, joiner.int8.onnx 6.1M,
  tokens.txt 92K, test_wavs/.
- Runtime exe: `sherpa-onnx-non-streaming-asr-x64-v2.0.4.exe` (release v2.0.4,
  2026-12-09), 23,960,576 bytes, sha256 43fe023374c9c092e9582b34ea152539e6ef3b582edbfdda7b2ceca5b5fa619a
  (verified against GitHub API digest after download). Standalone, no install.
- Docs example CLI: sherpa-onnx-offline --encoder= --decoder= --joiner= --tokens=
  --model-type=nemo_transducer file.wav (16-bit mono wav; rate need not be 16 kHz).
- Caveat found (RealtimeSTT docs): their Windows Parakeet binding showed
  intermittent empty results in their validation; core sherpa-onnx C++ untested
  here. Spike must check output is non-empty on real audio.

## Integration surface (read 2026-12-10)

- src/whisper.ts: runtime+model download (GitHub API digest / HF HEAD etag),
  findModel/findWhisper, transcribe() = whisper-cli spawn, thread cap helpers.
- src/server.ts: resident whisper-server (HTTP, multipart, poison+fallback).
- src/chunks.ts: HOP_MS=2000 WINDOW_MS=3000, resample, dedupeChunk.
- src/gui.tsx: Ipc check/download/downloadRuntime/listModels/transcribe/
  transcribeChunk/startChunkServer/stopChunkServer; ready() gates on whisper-cli
  plus model; live loop on window side; final pass = CLI only.
- src/settings.ts: model = ggml name or local .bin path; language auto|xx.
- Open questions for the rewrite: (1) live path without whisper-server -
  Parakeet v3 is offline-only; per-chunk process spawn reloads the model -
  measure cost; alternatives: keep whisper live draft (rejected: not native),
  decode growing buffer at slower cadence, or PTT-only. (2) language handling:
  does nemo_transducer take --tokens language? v3 is multilingual - check CLI.
  (3) model download: tar.bz2 (bsdtar on Win10+) vs individual HF files.

## Spike: runtime + model (2026-12-10, all sha256-verified)

- Spike dir: %TEMP%\opencode\parakeet-spike\ (make-clips.ps1, bench.ps1,
  bench-results.txt, clips, extracted runtime + model).
- DEAD END: standalone asset `sherpa-onnx-non-streaming-asr-x64-v2.0.4.exe`
  (22.9 MB) is NOT a CLI - --help hung with no output (killed; 2 stray PIDs
  killed). The real CLI lives in the release tarball:
  `sherpa-onnx-v2.0.4-win-x64-shared-MD-Release-no-tts.tar.bz2`,
  size 27,600,878, sha256 1499cb2ef70798fec2cd9061ef7d632b4cd437bb6505d253d19f8fa4156bba24.
  Layout: bin/ (exes + onnxruntime.dll 17 MB + onnxruntime_providers_shared.dll),
  lib/ (sherpa-onnx-c-api.dll, cxx-api.dll, .lib), include/. Exes ran fine from
  bin/ alone => statically linked against sherpa, only onnxruntime dynamic.
  Plugin needs only bin/: sherpa-onnx-offline.exe (final pass) +
  sherpa-onnx-offline-websocket-server.exe (live) + 2 DLLs.
- sherpa-onnx-offline.exe --help works (exit 0, usage on stderr). Key flags:
  --tokens/--encoder/--decoder/--joiner, --model-type (valid per help: transducer,
  paraformer, nemo_ctc, whisper, tdnn, zipformer2_ctc, telespeech_ctc,
  fire_red_asr; other values => model loaded twice), --num-threads (default 2),
  --decoding-method greedy_search|modified_beam_search, --num-run=N (avg RTF
  excludes first run), --provider cpu|cuda|coreml, --sample-rate (wav may be any
  rate; resampled internally; 16-bit mono required), --print-args=false.
  NO --language flag for transducer models: parakeet v3 auto-detects from its
  25 languages (en fine without a flag). --length-reward exists for TDT beam.
  Docs example says --model-type=nemo_transducer but v2.0.4 help lists only
  "transducer" - empirical check in bench run 3.
- sherpa-onnx-offline-websocket-server.exe: resident server, transducer-capable.
  Flags: --port (default 6006), --num-work-threads (default 3), --num-threads,
  --max-batch-size (default 5), --max-utterance-length (default 300 s),
  --log-file. Args must be --key=value form. PROTOCOL (from
  python-api-examples/offline-websocket-client-decode-files-sequential.py):
  per utterance send binary frames [uint32 LE sample_rate][uint32 LE byte count
  of float32 samples][float32 samples in [-1,1]] (example splits at 10240 B);
  server replies one JSON result per utterance; multiple utterances per
  connection; send text "Done" to end. Node v26.12.1 on this box => built-in
  WebSocket client available; Electron main is modern Node too.
- Model bundle extracted: encoder.int8.onnx 652,282,294 B; decoder.int8.onnx
  11,845,274 B; joiner.int8.onnx 6,355,277 B; tokens.txt 93,939 B; test_wavs
  (de/en/es/fr.wav); README.md.
- Test clips (make-clips.ps1, System.Speech TTS via Windows PowerShell 5.1 -
  pwsh 7 lacks System.Speech; default 22050 Hz output resampled to 16 kHz):
  clip-fine 2.42 s, clip-short 1.37 s ("Fine"), clip-repeat 4.15 s, clip-long
  10.33 s, clip-fine-silence (fine + 1.5 s silence).
- bench.ps1 first run LOST RESULTS: `$lines +=` inside a PowerShell function
  assigns a LOCAL copy (scope trap). Fixed: Add-Content per result. Re-run in
  background (shell sh_2620ba3b7001Grq52rrQm0pAAG).

## User notes

- User already has nvidia/parakeet-tdt-0.6b-v3-onnx (~2.9 GB fp32, HF cache).
  Explained: sherpa needs its own converted int8 bundle (487 MB download);
  fp32 export not directly loadable. Both copies coexist for now.
- User ok with the ~487 MB duplicate; cleanup decision deferred to later
  (ties into the HF-cache purge discussion).

## Spike results (2026-12-10, bench2-results.txt + ws-test)

- CLI, no --model-type (auto-detect): en.wav perfect ("Ask not what your
  country can do for you..."), RTF 0.037 @ 2 threads, ~2.5 s wall (model load
  dominates). TTS clips ALL pass after fixing my malformed test WAVs (first
  Write-Wav put WAVE at offset 4, clobbering the RIFF size field - 40-byte
  header; CLI crashed exit -1, ws-test rejected. Fixed to canonical 44-byte):
  - clip-long 10.3 s: perfect transcript. clip-short 1.4 s: "Fine." (no
    empty-result bug). clip-fine-silence: no stray trailing word. clip-repeat:
    correct, no runaway. clip-fine: no ghost repeat.
  - --model-type=nemo_transducer WORKS (help's list omits it; "transducer"
    CRASHES: 'vocab_size' does not exist in the metadata - icefall path).
    nemo_transducer: 1.3-1.4 s wall vs 2.5-2.7 s (single load). Use it.
  - threads 2 vs 16: no measurable difference on these clips (init-bound).
- WebSocket server (sherpa-onnx-offline-websocket-server.exe): ready 2.6 s
  (model load); ONE connection, 3 utterances: 336 ms / 326 ms / 62 ms -
  resident, no reload. 3 s live chunk ~100 ms expected, inside HOP_MS=2000.
  Node 26 built-in WebSocket works; protocol confirmed end-to-end.
- Output: one JSON object per utterance; use .text (timestamps/durations/
  tokens also present). Punctuation + casing on by default.
- macOS runtime assets exist (osx-arm64/x64/universal2 shared-no-tts tarballs,
  v2.0.4); dylib layout untested (user is on Windows; best-effort + note).

## Verdict

Parakeet via sherpa-onnx is viable as the native engine: faster decode,
cleaner silence behaviour, resident live path confirmed. Rewrite plan:
final pass = sherpa-onnx-offline.exe (--model-type=nemo_transducer, JSON .text);
live pass = offline-websocket-server + Node WebSocket client inside the
existing server.ts slot/poison/idle structure; runtime+model downloads keep
the GitHub-API-digest pattern (runtime tag v2.0.4 pinned; model = asr-models
tar.bz2, digest 1495e91b...); settings lose the ggml model picker (single
fixed bundle); language row becomes cosmetic (v3 auto-detects 25 langs).
Open user decisions: drop whisper entirely on this branch? keep language UI?

## Rewrite design (draft - SUPERSEDED by the PRD in the parent ledger; kept for history)

- Engine = sherpa-onnx subprocesses (no native modules: install-script ban).
- Final pass: sherpa-onnx-offline.exe on trimmed wav (keep trailing-silence
  trim; verify against clip-fine-silence hallucination result).
- Live pass: replace whisper-server HTTP with sherpa-onnx-offline-websocket-
  server + Node WebSocket client; keep server.ts slot/poison/idle/fallback
  structure, swap transport; window-side chunks.ts unchanged (float32 frames
  instead of wav bytes - main converts, or window sends float32 directly).
- Runtime download: GitHub release tarball (digest via API, tar.exe -xf, keep
  bin/ only). Model download: asr-models tar.bz2 (487 MB) or HF per-file;
  decide by what checksums the plugin can verify (GitHub API digest works).
- Settings: model row becomes the parakeet bundle (single model); language
  setting loses meaning for v3 (auto) - keep or drop, decide with user.
- macOS: check release assets for osx before committing (plugin is
  macos+windows).
