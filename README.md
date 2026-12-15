# SavvyCal CLI

Work with [SavvyCal](https://savvycal.com) from the command line. The `savvycal` command covers the [SavvyCal REST API](https://docs.savvycal.com/developers/v2/api): links, events, contacts, schedules, polls, teams, webhooks, and more.

```bash
savvycal links list --state active
savvycal events list --from 2026-12-01
savvycal contacts create --email pat@example.com --first-name Pat
```

## Install

### Homebrew (macOS and Linux)

```bash
brew install svycal/tap/savvycal
```

### Install script (macOS and Linux)

```bash
curl -fsSL https://github.com/svycal/savvycal-cli/releases/latest/download/install.sh | sh
```

The script downloads the latest release for your OS and architecture, checks it against the release's `checksums.txt`, and installs `savvycal` to `/usr/local/bin` when that's writable, or to `~/.local/bin` otherwise. Set `SAVVYCAL_INSTALL_DIR` to install somewhere else:

```bash
curl -fsSL https://github.com/svycal/savvycal-cli/releases/latest/download/install.sh | SAVVYCAL_INSTALL_DIR="$HOME/bin" sh
```

### Windows

Download `savvycal_<version>_windows_amd64.zip` (or `arm64`) from the [latest release](https://github.com/svycal/savvycal-cli/releases/latest), extract `savvycal.exe`, and put it in a folder on your `PATH`.

### Manual download

Every [release](https://github.com/svycal/savvycal-cli/releases) has an archive for macOS, Linux, and Windows on amd64 and arm64, and a `checksums.txt` with their SHA-256 sums.

## Log in

Create a personal access token in SavvyCal at **Settings** > **Developers**, then run:

```bash
savvycal auth login
```

Paste the token at the prompt, or pipe it in (`savvycal auth login < token.txt`). The CLI checks it against the API and saves it to `savvycal/config.json` in your config directory, readable only by you. `savvycal auth status` shows which account you're logged in as, and `savvycal auth logout` removes the token.

In CI or scripts, set `SAVVYCAL_TOKEN` instead. It takes precedence over a saved token.

## Usage

Commands are grouped by resource. Run `savvycal --help` for the list, and `--help` on any command for its arguments and flags:

```bash
savvycal links --help
savvycal events create --help
```

- IDs in the path, such as a link's ID, are arguments: `savvycal links get link_01J5...`.
- Filters and fields are flags: `--state active`, `--email pat@example.com`. A list of values is comma-separated: `--ids link_1,link_2`.
- A nested field is a dotted flag, such as `--scheduler.email` when booking a meeting.
- For a field with no flag, such as a list of objects, pass the request body as JSON with `--data` (`-d`): a JSON string, `@file.json`, or `-` for standard input. Flags set fields on top of it.
- A list returns one page. Add `--page` and `--page-size` to choose it, or `--all` to fetch every page.

For example, to book a meeting on a link at one of its open times:

```bash
savvycal links list-slots link_01J5... --duration 30
savvycal events create --link-id link_01J5... --start-at 2026-12-10T15:00:00Z \
  --scheduler.display-name "Pat Example" --scheduler.email pat@example.com \
  --scheduler.time-zone America/Chicago
```

`savvycal api` sends a request to any API path, which helps when an endpoint is newer than your version of the CLI:

```bash
savvycal api /v2/me
savvycal api -X PATCH /v2/contacts/contact_01J5... -d '{"job_title": "Engineer"}'
```

### Output

Commands print the API's JSON response, so you can pipe them into tools like [jq](https://jqlang.org):

```bash
savvycal links list --all | jq -r '.data[].slug'
```

Errors go to standard error, one line per problem, and the command exits with status 1:

```text
Error: Link not found: link_nope (404 not_found)
```

The [API reference](https://docs.savvycal.com/developers/v2/api) describes every field.

## Environment variables

| Variable | Purpose |
| -- | -- |
| `SAVVYCAL_TOKEN` | A personal access token. Takes precedence over the saved token. |
| `SAVVYCAL_API_URL` | The API's base URL. Defaults to `https://api.savvycal.com`. |
| `SAVVYCAL_NO_UPDATE_NOTIFIER` | Turns off the update notice. |

## Updating

Each release supports the API endpoints that existed when it was built, so update to get commands for new ones. Once a day, after a command finishes, the CLI checks for a newer release and tells you on standard error. It skips the check when its output isn't going to a terminal or when `CI` is set.

To update, run the install command again, or with Homebrew:

```bash
brew upgrade savvycal
```

## Uninstall

Remove the binary with `brew uninstall savvycal`, or delete it from where the install script put it, such as `/usr/local/bin/savvycal`. To also remove the saved token and the update check's cache, delete the `savvycal` folders in your config and cache directories:

| OS | Config | Cache |
| -- | -- | -- |
| macOS | `~/Library/Application Support/savvycal` | `~/Library/Caches/savvycal` |
| Linux | `~/.config/savvycal` | `~/.cache/savvycal` |
| Windows | `%AppData%\savvycal` | `%LocalAppData%\savvycal` |

## Feedback

Report a bug or request a feature in [Issues](https://github.com/svycal/savvycal-cli/issues). This repository publishes the CLI's releases; its source lives in SavvyCal's application repository.

## License

[MIT](LICENSE)
