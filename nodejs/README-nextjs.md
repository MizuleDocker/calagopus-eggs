# Next.js

A Calagopus egg for Next.js apps (`nodejs/egg-nextjs.yml`), on Calagopus' Node.js images: Node.js 24 (default), 26
and 22. The app it was written for is the MineLimit store ("Breeze", Next 16), tested on Node 20 and 24.

The generic Node.js egg only runs `node ${MAIN_FILE}`. It does not build, does not pass the allocation port, and
its "done" text is a placeholder. This egg does all three.

## What it does

The install script clones the repository and nothing else. Every start then runs this, in order:

1. `git pull`, only if `.git` exists and `AUTO_UPDATE` is `1`.
2. `INSTALL_COMMAND` (default `npm install`).
3. `BUILD_COMMAND` (default `npm run build`).
4. `next start --hostname 0.0.0.0 --port {{SERVER_PORT}} ${NEXT_ARGS}`.

The steps are joined with `&&`, so a failed install or build stops the server. It does not start old code. The
server counts as running when the console prints `Ready in`, which Next.js prints once it is listening. Stop sends
SIGINT.

Each start runs a full build, so starts are slow.

## Memory

Set the server memory limit to at least 2 GB. A measured `next build` of the store peaked at 1.72 GB resident on a
12-core, 64 GB machine (Node 20, Next 16.3.0, Turbopack, 7.4 s). This was not measured on a Wings node.

## App secrets

Put app secrets in a `.env` file in the server's file manager. Next.js reads it from the working directory. The egg
has no app-specific variables.

## Data files and AUTO_UPDATE

Keep files the app writes at run time out of git, for example with `.gitignore`. The store writes `settings.json`,
`messages/*.json`, `appeals.json`, `basket-bundles.json` and `cart-promos.json` into its working directory. If
git tracks a file the app changed, `git pull` fails on the local edit.

## Git token

The clone URL contains the token, so it ends up in `.git/config` in the server's files. Use a fine-grained,
read-only token for that one repository.

## pnpm

`INSTALL_COMMAND` can be set to a pnpm command. This is untested in these images. The pnpm 12 default blocks
dependency build scripts (`ERR_PNPM_IGNORED_BUILDS`) until they are approved in `pnpm-workspace.yaml`.

## Port templating

The startup command uses `{{SERVER_PORT}}`. This was not confirmed from the other eggs in this repository. None
of them uses it in a startup command. The Paper and Velocity eggs only reference the port as
`{{server.build.default.port}}` in their config file replacements, which is a different place and form. The Java egg
does not pass a port. `{{SERVER_PORT}}` is untested on Calagopus. Check on the first server that the console shows
the allocation port. If the panel does not substitute it, try `{{server.build.default.port}}` in the startup command.

## Not tested

Nothing was run on a real Calagopus panel. The egg is only checked for valid YAML. The install script, the startup
command, the `Ready in` marker and the `{{SERVER_PORT}}` substitution are all untested there.

## Git SSH key

Set `GIT_ADDRESS` to an SSH address (`git@github.com:owner/repo.git`) and paste a read-only deploy key into
`SSH_PRIVATE_KEY`. The installer writes it to `.ssh/id_deploy` in the server files and sets `core.sshCommand` in
the repo, so the startup `git pull` uses it too. The key takes priority over `USERNAME`/`ACCESS_TOKEN`.
Not tested against a live panel.
