# openmw-review-wheel

An automated **Wheel of Pain** for OpenMW. When a new merge request opens on
`gitlab.com/OpenMW/openmw`, the wheel spins over the people who opted in, picks **one Maintainer
and one Developer**, assigns them as reviewers on GitLab, and pings them in Discord. Once a week it
also spins for a few MRs that have gone quiet. A winner who can't do it presses a button and the
wheel spins again.

It is a narrow tool with no AI anywhere: a JSL (Jess) package, shipped as one executable with the
Jess runtime inside it, licensed GPL-3.0-or-later.

```text
🎡 Review wheel (12 on the wheel)
Clack clack clack clack... clack. It lands on @alice (maintainer) and @bob (developer)!
!5749 Add a lua binding for magic effects
[ Can't review it: spin again ]
```

## Getting on the wheel

Nothing about people is stored in any repository. You are on the wheel when you have both:

1. **The reviewer role on Discord.** `wheel.toml` names it by id. People take or drop it with
   `/wheel join` and `/wheel leave`, or moderators hand it out.
2. **A linked GitLab account.** `/wheel link <gitlab-username>` records which account is yours. It
   is taken at its word. Linking again replaces it, and one GitLab account belongs to one Discord
   user at a time.

`/wheel status` shows what the bot knows about you and `/wheel unlink` erases it. Leaving the
server unlinks you. Every reply is visible only to the person who asked.

Maintainer or Developer comes from GitLab's project membership, read live with the bot's token and
cached for an hour.

## What a spin does

Every `poll_seconds` the bot:

1. Asks GitLab for MRs opened since its last poll, looking back 15 minutes further so a late MR
   isn't missed.
2. Skips drafts, MRs with an opt-out label (`no-wheel`), MRs opened by GitLab bots, and MRs
   opened more than a day ago, which are the weekly backlog spin's job.
3. Counts the reviewers the MR already has against the slots. If they fill both, it adds nobody
   and pings them instead: a note @-mentioning them on GitLab, and a Discord post that pings
   whoever of them has run `/wheel link`. If one slot is already covered, it spins only for the
   other.
4. Leaves out the author and anyone already reviewing, then fills each open slot. The last couple
   of winners sit out while anyone else fits. A slot nobody fits goes to anyone else on the wheel
   ("maintainer, as fallback") unless `fallback = false`.
5. Adds the winners as reviewers, keeping anyone already there, checks GitLab's answer, and
   leaves a note on the MR @-mentioning them, unless `comment = false`.
6. Posts the spin to Discord with a **"Can't review it: spin again"** button, pinging only the
   winners.

The first poll only records what is already open; the backlog is left to the weekly spin. A
temporary GitLab failure (timeout, 429, 5xx) is retried on the next poll, up to three times. A
refusal drops the MR without announcing anything.

**Declining.** Only a current reviewer of that MR can press the button. The bot takes them off the
MR, spins again for their slot without anyone who already passed, and posts the new pick. Who
passed travels inside the button, so the bot keeps no record of it.

**Backlog.** Once a week (`weekday` and `time`, UTC) the bot picks `count` random open MRs that
nobody has touched in `stale_days`, by default only ones with no reviewer, and spins for each. If
the bot was down when it was due, it runs once when it comes back.

## Setup

### Discord

1. Create an application and a bot in the
   [developer portal](https://discord.com/developers/applications) and copy its token. It needs
   **no privileged intents**: it connects with none and never reads messages.
2. Invite it with the `bot` and `applications.commands` scopes. It needs **View Channel** and
   **Send Messages** in the review channel, and **Manage Roles** only for `self_service`, with its
   own role above the reviewer role.
3. With Developer Mode on, copy the server, channel and role ids into `wheel.toml`.

The bot registers `/wheel` in that server when it starts.

### GitLab

The bot needs a token that can read MRs and membership, set reviewers and post notes:

- **A project access token** on `OpenMW/openmw` with role **Developer** and scope **`api`**,
  created under *Settings → Access tokens*. Its bot user is who the assignments and notes come
  from. On gitlab.com these need Premium or Ultimate, which GitLab for Open Source projects have.
- Otherwise, a dedicated GitLab account added to the project as Developer, with a **personal
  access token** scoped `api`.

Tokens expire within a year. When `/healthz` turns 503 and
`wheel_poll_errors_total{kind="status:401"}` climbs, rotate it. The token is only sent to
`base_url`, and redirects are never followed.

### Running it

Download `openmw-review-wheel-Linux-X64.zip` from the latest release. It holds one executable with
the runtime inside, so nothing else needs installing.

```sh
install -m 755 openmw-review-wheel /usr/local/bin/
mkdir -p /etc/openmw-review-wheel && cp examples/wheel.toml /etc/openmw-review-wheel/
$EDITOR /etc/openmw-review-wheel/wheel.toml

export WHEEL_GITLAB_TOKEN=glpat-...
export WHEEL_DISCORD_TOKEN=...

openmw-review-wheel --config /etc/openmw-review-wheel/wheel.toml --check
openmw-review-wheel --config /etc/openmw-review-wheel/wheel.toml --dry-run --once
openmw-review-wheel --config /etc/openmw-review-wheel/wheel.toml
```

| Flag | Does |
| --- | --- |
| `--config PATH` | The config file, `wheel.toml` by default. Relative paths in it are from its folder. |
| `--check` | Validates the config and secrets and tries both tokens. |
| `--dry-run` | Spins and prints the picks, writing nothing to GitLab, Discord or the state file. |
| `--once` | Polls once, runs the backlog if due, and exits. Commands and the button need the service. |

Each secret can also come from a file: `WHEEL_GITLAB_TOKEN_FILE` and `WHEEL_DISCORD_TOKEN_FILE`.
`deploy/openmw-review-wheel.service` is a hardened systemd unit that passes them in with
`LoadCredential=`. Because it runs with `ProtectSystem=strict`, set `[paths]` in its config to
absolute paths under `/var/lib/openmw-review-wheel/`.

With Jess installed, `jess package run` runs the package from source the same way.

## Configuration

`examples/wheel.toml` has every key. Unknown keys are errors, and the file holds no secrets and no
people.

| Key | Meaning |
| --- | --- |
| `[gitlab] base_url`, `project` | The GitLab instance and project path. |
| `[gitlab] token_env` | The environment variable holding the token. |
| `[gitlab] poll_seconds` | 30 to 86400. Default 300. |
| `[gitlab] skip_drafts`, `skip_bots`, `skip_labels` | MRs left alone. |
| `[gitlab] comment` | Also leave a note on the MR. |
| `[discord] bot_token_env` | The environment variable holding the bot token. |
| `[discord] guild_id`, `channel_id`, `role_id` | The server, the review channel, and the reviewer role. |
| `[discord] self_service` | Offer `/wheel join` and `/wheel leave`. Needs Manage Roles. |
| `[[wheel.slot]] name`, `min_access`, `max_access` | Slots, filled in order, one person each. Levels: `none guest planner reporter developer maintainer owner`. A named maximum covers its whole tier. Default: maintainer, then developer. |
| `[wheel] fallback` | Fill a slot nobody fits from anyone else. |
| `[wheel] avoid_recent` | How many recent winners sit out. |
| `[backlog] enabled`, `weekday`, `time`, `stale_days`, `count`, `only_unreviewed` | The weekly spin. Times are UTC. |
| `[metrics] listen` | A loopback address for `/metrics` and `/healthz`. Leave it out to turn them off. |
| `[paths] state`, `links` | The cursor and schedule, and the Discord to GitLab links. |

## Privacy

- **The links file is the only personal data**: Discord user id to GitLab user id and username,
  mode 0600, on the host only. `/wheel unlink` and leaving the server erase an entry.
- Role holders are cached in memory for 5 minutes, access levels for an hour, and recent winners
  only in memory. The state file holds a cursor, the last backlog time and MR numbers.
- **No logs.** One line at startup with counts, and errors from a fixed vocabulary
  (`status:403`, `network:timeout`), never response bodies. Only `--dry-run` prints picks.
- It reads no Discord messages, and talks to GitLab and Discord and nothing else. No LLM.

## Observability

With `[metrics] listen` set:

- **`/healthz`** is `200 ok` while a poll has succeeded within three intervals, `503` otherwise.
- **`/metrics`** is Prometheus text with counts only. No label holds a person, an id, an MR or a
  title; the series are a fixed list in `src/metrics.jsl`.

| Series | Shows |
| --- | --- |
| `wheel_polls_total`, `wheel_poll_errors_total{kind}` | GitLab reachability and the token. |
| `wheel_mrs_seen_total`, `wheel_mrs_skipped_total{reason}` | New MRs, and why any were skipped. |
| `wheel_spins_total{kind}`, `wheel_spins_empty_total`, `wheel_nudges_total{kind}` | Spins by kind, spins with nobody eligible, and MRs whose existing reviewers were pinged instead. |
| `wheel_slot_fallbacks_total{slot}`, `wheel_slots_empty_total{slot}` | Too few maintainers or developers. |
| `wheel_reviewers_assigned_total`, `wheel_declines_total`, `wheel_backlog_runs_total` | |
| `wheel_gitlab_errors_total{call,kind}`, `wheel_discord_errors_total{call,kind}` | Failed calls. |
| `wheel_commands_total{command,outcome}` | Slash command and button use. |
| `wheel_roster_size`, `wheel_links`, `wheel_links_pruned_total` | People on the wheel, links, links erased. |
| `wheel_gateway_ready`, `wheel_gateway_connects_total` | The Discord connection. |
| `wheel_last_poll_success_timestamp_seconds`, `wheel_up` | |

## Development

```sh
jess package check .
jess package test .
jess run --capability network.dns.resolve --capability network.tcp.connect tools/smoke-gitlab.jsl
jess workspace pack --output dist/openmw-review-wheel --runtime "$(command -v jess)"
```

- The tests run the whole bot in memory against a stateful fake GitLab and a fake Discord.
- `tools/smoke-gitlab.jsl` runs the GitLab calls read-only and anonymously against gitlab.com.
- `jess run --capability network.tcp.listen --capability process.stdio tools/fake-services.jsl 8899`
  serves a fake GitLab and Discord. Point `base_url` at `http://127.0.0.1:8899` and
  `[discord] api_base` at `http://127.0.0.1:8899/discord`, link Discord `111` to `alice` (1) and
  `222` to `bob` (2) in the links file, and run with `--once`.

## Releases

The repository is a DreamWeave site, built by StroggForge's `modGlobalBuild` with
`jess_application: openmw-review-wheel`. Its project page is `content/wheel/`. Pushing a tag
`openmw_review_wheel-<version>`, with the same version in `jess.toml` and a matching
`[[releases]]` entry in `content/wheel/mod.toml`, packs the workspace with every Jess runtime and
publishes `openmw-review-wheel-<version>.jsw` and `openmw-review-wheel-Linux-X64.zip`.

## Licensing

GPL-3.0-or-later; the text is in `LICENSE`.
