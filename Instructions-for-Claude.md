Instructions for Claude

Finish the Claude Code provider
Branch claude-cli-provider at 3c62b22 — [github.com/jgonzalez007/coucou](https://github.com/jgonzalez007/coucou)

The provider is written, unit-tested, and verified against the real CLI: it is found, spawned, parses real output, resumes sessions, and survives a provider switch with context intact. Only the app's UI is unverified, because npm is blocked on the machine it was built on.

Run it
git clone -b claude-cli-provider https://github.com/jgonzalez007/coucou.git
cd coucou/windows
npm install
cargo build --release -p coucou-hook
npm run tauri dev
A 403 on npm install means the network blocks the npm registry. Stop and say so — nothing below is reachable without it. If the build says ..\target\release\coucou-hook.exe doesn't exist, rerun the hook build.

Check three things
Click the model name above the chat box and pick Claude Code. Expect one model row (claude-opus-5), no “No API key”, no error.
Open Settings. No key field should appear for Claude Code.
Send a message. No console window should flash on screen. Expect a reply in about ten seconds.
Fix and push
Every fix gets a failing test first, then the fix, then all three suites:

cargo test --lib --manifest-path src-tauri/Cargo.toml   # 461 passing, 7 ignored
npm test                                                # 402 tests, 24 files
npx tsc --noEmit                                        # clean
git add -A
git commit -m "Fix what running the provider in the app found"
git push
Report which of the three checks passed first time.

Rules
Desktop chat only — don't touch send_for_phone() or models().
Don't restyle existing views; see the repo's CLAUDE.md.
Follow codex_plan.rs for anything that spawns the CLI.
Don't copy ~/.cargo/config.toml from another machine — it holds network-specific workarounds that break the build elsewhere.
Re-verifying the CLI paths
cargo test --lib with_cli -- --ignored
Needs Claude Code signed in, and spends a request per test — which is why they stay out of the normal suite.

Four commits: caf86c0 provider · a4d7e75 translations · 313ba94 picker · 3c62b22 real-CLI tests and taskkill. All pushed.