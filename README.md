# Freehand configuration

[Русский](README.ru.md)

A minimal, reproducible configuration for [Freehand](https://github.com/microsoft/FreeHand). It prioritizes engineering correctness, security, performance, and token efficiency through focused evidence gathering, small changes, and targeted validation.

## Install and configure

Install the upstream CLI with [uv](https://docs.astral.sh/uv/guides/tools/):

```sh
uv tool install freehand-ai
```

This installs `freehand` as a user tool. Check `freehand --version` once the uv tool bin directory is on your `PATH`.

**New installation:** From this checkout, before signing in or starting Freehand, copy the portable files into a new Freehand home. Freehand uses `FREEHAND_HOME` if set, otherwise `~/.freehand`. If using a custom path, make sure its parent already exists. The first `mkdir` fails if the destination already exists; in that case none of the copies run.

```sh
fh_home=${FREEHAND_HOME:-"$HOME/.freehand"}
mkdir -m 700 -- "$fh_home" &&
  mkdir -p -- "$fh_home/skills/code-review" "$fh_home/skills/automation-audit-ops" &&
  cp -- config.json AGENTS.md "$fh_home/" &&
  cp -- skills/code-review/SKILL.md "$fh_home/skills/code-review/" &&
  cp -- skills/automation-audit-ops/SKILL.md "$fh_home/skills/automation-audit-ops/"
```

**Existing installation:** Keep your live `config.json`. After making a private backup, merge only the settings you want into the existing JSON. Keep `projects` (local trust decisions), unrelated top-level fields, and any other entries in `shell_environment_policy`. Check existing connections, gateway routing, and per-model settings for overrides. Review any existing `AGENTS.md` or same-named skills before replacing or combining them. Never copy a live home into this checkout, even if Git ignores its files. See the [upstream configuration reference](https://github.com/microsoft/FreeHand/blob/main/docs/config.md).

**Sign in:** Use `freehand login` for the native ChatGPT browser sign-in. The bootstrap selects `gpt-6.2-sol` with medium reasoning effort and sends requests directly to OpenAI's Responses API (`https://api.openai.com/v1`), without a gateway or Codex. Model access depends on your account. For OpenAI API-key billing instead, use `freehand login openai` and set `auth` to `api_key` in your local config. Keep credentials and runtime data out of Git.

## Instructions and skills

Freehand loads `AGENTS.md` from its home as user instructions. The two home skills are:

- `code-review`: review commits, branches, pull requests, or working-tree changes for material defects and regressions.
- `automation-audit-ops`: audit existing automation read-only for operating state, failures, or overlap.

Run `freehand skills` to see which skills are available from the current directory. Trusted project skills can override home skills with the same name.

## Optional `apply_patch`

Freehand does not require Codex. If you already have a compatible Codex executable, you can expose its patch helper as `apply_patch` on Linux. For example, create a symlink named `apply_patch` in a user bin directory on `PATH`, pointing to the existing Codex executable. Compatible builds [dispatch on that executable name](https://github.com/openai/codex/blob/main/codex-rs/arg0/src/lib.rs). Do not replace an existing helper. This makes a local shell command available; it does not add a Freehand tool or route model requests through Codex. Skip this if you do not already have a compatible executable.

Freehand runs shell commands via `bash -lc` when Bash is available. That is a non-interactive login shell: your interactive shell (such as Fish) or `.bashrc` alone may not supply the same `PATH`. Use an appropriate Bash login startup file if needed. Run `bash -lc 'command -v apply_patch'` to check helper lookup; if configured, it prints the helper's path without applying a patch.

## Security and maintenance

Freehand has no sandbox or per-command approval prompt. Commands run with your account's filesystem and network permissions. Folder trust controls whether project instructions and skills are loaded; it does not restrict command access. `AGENTS.md` is guidance, not enforcement. The bootstrap filters inherited shell variables whose names match `*KEY*`, `*SECRET*`, or `*TOKEN*` (case-insensitive); it does not protect credential files or other accessible data. Use a properly isolated VM or container for untrusted work. Read the upstream [security model](https://github.com/microsoft/FreeHand/blob/main/docs/security.md).

After sign-in, `freehand doctor` checks the local environment and credential setup without calling a model API. `freehand skills` also works before sign-in. `freehand update` upgrades the CLI through its installer when you choose to update. See the [upstream usage guide](https://github.com/microsoft/FreeHand/blob/main/docs/usage.md).

## License and attribution

[Freehand](https://github.com/microsoft/FreeHand) is maintained by Microsoft and distributed under the [MIT License](https://github.com/microsoft/FreeHand/blob/main/LICENSE). [Codex](https://github.com/openai/codex) is an optional external tool by OpenAI; its executable is not included here.

This configuration is distributed under the [MIT License](LICENSE).

The included skills were adapted for Freehand from these MIT-licensed projects:

- `code-review`: Matt Pocock’s [skills](https://github.com/mattpocock/skills/tree/5863806dd4e15c63174bee4e7515a4256792ecfa).
- `automation-audit-ops`: Affaan Mustafa’s [ECC](https://github.com/affaan-m/ECC/tree/d2ef2680594f9a17526a6e1a2e18b3d242c5d17b).
