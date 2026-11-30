# Node.js

The Pterodactyl generic Node.js egg on Calagopus' Node.js images rebuilt with ssh and rsync (`ghcr.io/mizuledocker/oci-images:nodejs<v>`),
LTS releases only: **Node.js 26** (default, active LTS), 24 and 22. Runs `MAIN_FILE` with `node`; optionally
clones the app from git first (`GIT_ADDRESS`, `BRANCH`, `USERNAME`, `ACCESS_TOKEN`) and installs or removes npm
packages on every start.

Changes from upstream:

- **`node` for every file type.** Upstream compared `MAIN_FILE` against a quoted `"*.js"`, which never matches,
  so even `index.js` went to `ts-node` (not in these images). `.ts` files now run through Node's built-in type
  stripping, unflagged on all three LTS lines: types are removed, but enums and namespaces aren't compiled
  (`--experimental-transform-types` in **Additional Arguments** handles those).
- `MAIN_FILE` may be up to 255 characters (upstream: 16).
- `ACCESS_TOKEN` is a secret variable, hidden in the panel.
- The installer runs on `node:26-trixie-slim` instead of the end-of-life Node 20.

The startup "done" text is upstream's placeholder (`change this text 1`/`2`): change it in the panel to a line
your app prints once it has started, or the panel never marks the server as running.

Tested on `nodejs26` and `nodejs22`: an `index.js` and an `index.ts` both start.

## Git SSH key

Set `GIT_ADDRESS` to an SSH address (`git@github.com:owner/repo.git`) and paste a read-only deploy key into
`SSH_PRIVATE_KEY`. The installer writes it to `.ssh/id_deploy` in the server files and sets `core.sshCommand` in
the repo, so the startup `git pull` uses it too. The key takes priority over `USERNAME`/`ACCESS_TOKEN`.
Not tested against a live panel.
