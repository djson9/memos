# Native Mac mini production

Production moved out of Docker/Linux on 2026-11-29. The old instance is stale; do not restart it.

Deploy an exact, validated commit from a local checkout on the mini:

```sh
python3 "$HOME/.local/share/native-services/deploy.py" memos "$PWD" "$(git rev-parse HEAD)"
```

The helper is versioned in `~/workspace/native-services/deploy.py`. It builds from a clean Git archive, switches immutable releases, restarts launchd services and checks HTTP health. Private environments, credentials and database state remain outside releases. Code rollback does not reverse database migrations. CI gates in the deployment workflow remain required.

Runtime: `~/.local/share/native-services/memos-runtime`. Native runner label: `middesk-macos`.
