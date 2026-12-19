# Development and releases

Clone the repositories side by side. Keep separate lockfiles and build directories.

```sh
git clone https://github.com/TiscordRust/server.git
git clone https://github.com/TiscordRust/client.git
git clone https://github.com/TiscordRust/tiscord-music-bot.git
```

## Local development

Run LiveKit with `livekit-server --dev` for local calls. Start the API from the server directory using `LIVEKIT_API_SECRET=secret cargo run --locked -p tiscord-server` for this development environment. The admin panel is served on `/admin/`. In another terminal run `npm --prefix apps/ui ci` and `npm --prefix apps/ui run dev` from the client directory.

## Checks before opening a pull request

```sh
cd server
cargo fmt --all -- --check
cargo test --locked --workspace
cargo clippy --locked --workspace --all-targets -- -D warnings
cargo build --locked -p tiscord-server
bash scripts/test-deploy.sh

cd ../client
npm --prefix apps/ui ci
npm --prefix apps/ui run build
npm --prefix apps/ui run test:protocol
bash scripts/test-web.sh
cargo test --locked --manifest-path apps/desktop/Cargo.toml --workspace

cd ../tiscord-music-bot
cargo test --locked
cargo build --locked
cd ../server
TISCORD_MUSIC_BOT_BIN="$PWD/../tiscord-music-bot/target/debug/tiscord-music-bot" cargo test -p tiscord-server music_bot_dj -- --ignored
```

The protocol test accepts an absolute `TISCORD_BIN` override. The client CI job checks out the server only for integration testing. Each repository carries its own copy of `crates/crypto` to allow independent builds. Apply shared changes to both copies and test compatibility before releasing.

## Independent releases

| Repository | Version check | Bump command | Tag pattern | Image |
| --- | --- | --- | --- | --- |
| client | `node scripts/version.mjs client` | `node scripts/version.mjs client --set VERSION` | `client-vX.Y.Z` | `ghcr.io/tiscordrust/client-web` |
| server | `node scripts/version.mjs server` | `node scripts/version.mjs server --set VERSION` | `server-vX.Y.Z` | `ghcr.io/tiscordrust/server` |

Review and commit the version changes in the corresponding repository before pushing the matching tag. Only client tags generate signed desktop installers. Use the dev branch of each repository for preview builds.
