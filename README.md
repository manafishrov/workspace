# Manafish ROV workspace

This repository brings the Manafish ROV repositories together in one folder,
so the whole project can be worked on from one place. Each repository is a
separate clone in an ignored folder inside it.

## Setup

```sh
git clone https://github.com/manafishrov/workspace.git manafishrov
cd manafishrov
for repo in app ui firmware wifi-bridge mcu-firmware esc-firmware infra; do
  [ -d "$repo" ] || git clone "https://github.com/manafishrov/$repo.git"
done
```

## Repositories

| Repository | Responsibility |
| --- | --- |
| [`app/`](https://github.com/manafishrov/app) | Tauri desktop application for controlling the ROV |
| [`ui/`](https://github.com/manafishrov/ui) | Published SolidJS component library used by the app |
| [`firmware/`](https://github.com/manafishrov/firmware) | Raspberry Pi/NixOS service running on the ROV |
| [`wifi-bridge/`](https://github.com/manafishrov/wifi-bridge) | Raspberry Pi/NixOS access point for controlling the ROV over Wi-Fi |
| [`mcu-firmware/`](https://github.com/manafishrov/mcu-firmware) | Raspberry Pi Pico thruster firmware |
| [`esc-firmware/`](https://github.com/manafishrov/esc-firmware) | Firmware for the thruster ESCs, built from our AM32 fork and Bluejay |
| [`infra/`](https://github.com/manafishrov/infra) | Kubernetes and OpenTofu infrastructure |

Each repository retains its own history, branches, CI, releases, and
`AGENTS.md` instructions.

## Working on a repository

To make a change, start a branch from the repository's latest `main`:

```sh
git -C app fetch origin
git -C app switch -c feat/my-change origin/main
```

Commit, push, and open the pull request from inside the repository, against
that repository.

## Leafen for agents

Claude Code and Codex find Manafish's Leafen through `.mcp.json` and
`.codex/config.toml`. Sign in once with your own Leafen account:

- Claude Code: run `/mcp`, choose `leafen`, and authenticate.
- Codex: trust this folder, then run `codex mcp login leafen` in it.

The agent then works as you, with everything you can do in Leafen. Never put a
key in either file: this repository is public.

## Testing

[TESTING.md](TESTING.md) is the checklist for testing app and firmware
release candidates together on a real ROV.

## Secrets

The private `infra-secrets` repository is not cloned by default. Maintainers who
need it can clone it into the ignored `infra-secrets/` directory, where
`infra`'s `../infra-secrets` references resolve:

```sh
git clone https://github.com/manafishrov/infra-secrets.git
```

Never expose decrypted secrets, credentials, or private keys.

## License

This project is licensed under the GNU Affero General Public License v3.0 or
later. See [LICENSE](LICENSE).
