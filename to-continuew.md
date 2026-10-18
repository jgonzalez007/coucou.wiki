Welcome to the coucou wiki!

Everything was already committed and pushed. claude-cli-provider is at 313ba94 on GitHub, and there's nothing uncommitted. Paste the text below into Claude on the Windows machine.
# Finish the Claude Code provider in Coucou (branch claude-cli-provider)

The code is written and unit-tested. Your job: run it on Windows, fix what running it
shows, and push. It has never run on Windows. It was started on a machine where npm was
blocked, then continued on a Mac, and the Mac can't build `windows/` (no macOS backend).

## Context
The branch adds a `claude-cli` chat provider to Coucou. It doesn't call the Anthropic API
with a stored key. It runs `claude -p <prompt> --output-format json --model <m> [--resume <session>]`
and parses the reply. The CLI uses its own sign-in, so no key is stored or sent.

## Already done (don't redo)
- `npm install` is clean, and `npm test` passes: 402 tests in 24 files. Earlier notes said
  26 files; check whether 24 is correct.
- `npx tsc --noEmit` reports zero errors.
- Fixed in 313ba94: the model picker asked `chat_models` for claude-cli. `chat::models()` has
  no arm for it, so the picker showed "Unknown chat provider: claude-cli". The picker now
  lists the model the CLI runs and asks nothing. Two chat tests were updated for the new
  chip order.
- Settings can't show a key field for Claude Code: `chatProvidersSection` iterates a fixed
  CLOUD list (google/openai/openrouter). Confirmed in the code, not yet in the running app.
- The real CLI was tested on the Mac: `--model claude-opus-5` works; `--resume <id>` continues
  the conversation (6×7=42, then "and times three?" gave 126); a bad model returns
  `is_error:true` with a readable `result`, which `answer()` already surfaces.

## Never run anywhere
- The Rust suite (`cargo test --lib`, expected 461 passing and 4 ignored; baseline was 455)
- The app itself, `run()`, and the `chat::send` arm for claude-cli

## Do this
1. **Check the CLI works headless.**
   `claude -p "Reply with exactly: OK" --output-format json`
   Expect `"result":"OK"` and `"is_error":false`. If not, stop: install Claude Code and sign in.

2. **Clone and install.**
   git clone -b claude-cli-provider https://github.com/jgonzalez007/coucou.git
   cd coucou/windows
   npm install
   A 403 means the network blocks npm. Stop and say so.

3. **Get both suites green.**
   npm test
   cargo build --release -p coucou-hook   # the app's build script needs it first
   cargo test --lib --manifest-path src-tauri/Cargo.toml
   Expect 402 TS tests and 461 Rust tests passing, 4 ignored. Any failure is a real
   regression: fix it before going on.

4. **Type-check:** `npx tsc --noEmit` (it was clean; keep it that way).

5. **Run the app:** `npm run tauri dev`.
   If the build says `..\target\release\coucou-hook.exe doesn't exist`, rerun the hook
   build from step 3.

6. **Switch chat to Claude Code.** Click the model name above the chat box and pick
   Claude Code. Expect one model row (claude-opus-5), no "No API key", and no error.
   In Settings, check that no key field appears for it.

7. **Check the four untested paths**, most likely to fail first:
   - **Switching provider keeps context.** Chat, switch to Anthropic, switch back, then ask
     something that depends on the earlier exchange. `Chat::begin` strips the session id,
     so `prompt_with` must fall back to putting the transcript before the question.
   - **Multi-turn resumes.** Ask a follow-up that depends on the last answer ("and times
     three?"). The first reply's session id should go back as `--resume`, not the whole
     conversation.
   - **A missing CLI reports itself.** Rename the claude binary, send a message, and expect
     "Claude Code was not found. Install it to chat with it." Rename it back afterwards.
   - **No console window flashes on each message.** `platform::no_console` should prevent it.

8. **Commit and push.**
   git add -A
   git commit -m "Run the Claude Code provider on Windows and fix what running it found"
   git push
   Report what you changed and which of the four paths worked the first time.

## Constraints
- Don't copy `~/.cargo/config.toml` from another machine. The original one held workarounds
  for one network only (TLS revocation off, HTTP/2 off, a local lzma-sys path override
  that breaks the build elsewhere).
- Desktop chat only. `send_for_phone()` and `models()` deliberately still use the API.
  Don't extend them unless asked.
- Don't restyle existing views (repo CLAUDE.md: pills, cards, Settings and chat stay
  exactly as on main).
- Follow `codex_plan.rs` for anything that runs the CLI. It's the precedent.
- TDD: every fix gets a failing test first, then the fix, then the full suite.

## Known gaps, lower priority
- stderr is discarded (`Stdio::null()`, matching codex_plan.rs), so CLI failures show as
  "Claude Code gave no answer". Consider capturing stderr once you've seen real failures.
  On the Mac, a bad model wrote `[claude-code:unrecognized_model] …` to stderr, but the JSON
  on stdout already carried the readable error.
- Translations (5 strings × 9 languages in `src/i18n/extra.json`) haven't been reviewed by
  a native speaker.
- Unrelated and pre-existing: the openChat hotkey Ctrl+Alt+Space never registers because
  something else holds it (probably Claude Desktop).