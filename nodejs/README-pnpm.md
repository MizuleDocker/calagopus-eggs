# pnpm

A Calagopus egg (`nodejs/egg-pnpm.yml`) for Node.js apps managed with pnpm, on Calagopus' Node.js images: 24
(default), 26 and 22. Same shape as the [Next.js egg](README-nextjs.md), but framework-neutral.

The install script only clones the repository. Every start then runs, in order:

1. `git pull`, only if `.git` exists and `AUTO_UPDATE` is `1`.
2. Installs pnpm `PNPM_VERSION` (default `latest`) into `.pnpm-cli` if it is not there yet. Not Corepack: Node 25+
   no longer ships it.
3. `INSTALL_COMMAND` (default `pnpm install`).
4. `BUILD_COMMAND` (default `pnpm run build`). Empty skips it.
5. `START_COMMAND` (default `pnpm start`), with `PORT` set to the allocation port.

Steps are joined with `&&`: a failed install or build stops the server.

- The app must listen on `PORT` (and on `0.0.0.0`). Pass the port explicitly in `START_COMMAND` if it ignores `PORT`.
- To change the pnpm version, edit `PNPM_VERSION` and delete the `.pnpm-cli` folder.
- pnpm 10+ blocks dependency build scripts until approved (`ERR_PNPM_IGNORED_BUILDS`); approve them in
  `pnpm-workspace.yaml`.
- The startup "done" text is a placeholder (`change this text`). Change it in the panel to a line your app prints
  once listening, or the server is never marked running.
- The git token ends up in `.git/config`. Use a fine-grained, read-only token.

Not tested: nothing was run on a real Calagopus panel. The egg is only checked for valid YAML. `{{SERVER_PORT}}`
substitution is unconfirmed, see the Next.js README.

## Git SSH key

Set `GIT_ADDRESS` to an SSH address (`git@github.com:owner/repo.git`) and paste a read-only deploy key into
`SSH_PRIVATE_KEY`. The installer writes it to `.ssh/id_deploy` in the server files and sets `core.sshCommand` in
the repo, so the startup `git pull` uses it too. The key takes priority over `USERNAME`/`ACCESS_TOKEN`.
Not tested against a live panel.
