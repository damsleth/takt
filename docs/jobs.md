# The jobs file

A jobs file is TOML. `~/.config/takt/jobs.toml` holds the jobs of this machine. `~/.config/takt/jobs.<host>.toml` holds the jobs of another host. [examples/](../examples) has three complete files.

```toml
[settings]
python = "/opt/homebrew/bin/python3"
path = "/Users/me/.local/bin:/opt/homebrew/bin:/usr/bin:/bin"

[job.backup]
schedule = "30 3 * * *"
lock = ["disk"]
command = ["/usr/local/bin/backup", "--quiet"]
stderr = "~/.local/state/takt/backup.err"
```

## Settings

| Key | Meaning |
|---|---|
| `python` | The interpreter that the scheduler uses to run takt. Use a stable path. On macOS, use `/opt/homebrew/bin/python3`, because the real path of Homebrew Python changes with each upgrade. On Windows, use the full path to `python.exe`, because `python3` is often the Microsoft Store stub. |
| `status` | Where job statuses show: `master` (default), `all`, `client` or `none`. See [Status across devices](cli.md#status-across-devices). Set it on the controller. |
| `master` | The device that shows all statuses in `master` mode. Default: the controller. |
| `name` | The name of this device in the takt-net. Default: its short host name. |
| `notify_token` | The path of a file that holds a bearer token for `notify`, for example a token for your own ntfy server. takt reads the file at each send and sends `Authorization: Bearer <token>`. Authenticated sends refuse redirects. Make the file readable only by you. |
| `update` | `true` (default), `false`, or a cron schedule. See [Updates](#updates). |
| `update_ref` | The branch or tag that `takt update` installs. Default: newest stable release tag. |
| `path` | The `PATH` that launchd and systemd give to the job. Write it out in full. A copy of your shell `PATH` can hold temporary directories. |

## Job keys

A job is a `[job.<id>]` table. The id can contain letters, digits, `-` and `_`, and cannot start with `-`. Two ids that differ only by case are an error, and Windows device names (`CON`, `NUL`, `COM1` and the like) are not allowed, because the id becomes a file name.

| Key | Default | Meaning |
|---|---|---|
| `schedule` | none | A cron expression. Without a schedule (and without `run_at_load`), the job is manual-only: it runs only when you start it with `takt start` or `takt run`. On systemd it installs as a service with no timer, and `status` shows `SCHED` as `-`. |
| `command` | | One command as an argv list. A string runs through `/bin/sh -c`. |
| `stdout`, `stderr` | none | Append the output of the command to these files. `~` is expanded, and a missing directory is created. If a file cannot be opened, the step is `failed` with exit code 127 and a note, and the next steps run. |
| `step` | | Several commands, as `[[job.<id>.step]]` tables. Use `step` or `command`, not both. |
| `lock` | `[]` | Lock names: letters, digits, `-` and `_`, no Windows device name. Names are not case-sensitive. Two jobs with the same lock name never run at the same time. |
| `lock_timeout` | `900` | Seconds to wait for a lock. After this, the run ends as `lock-timeout`. |
| `after` | `[]` | Job ids that must run first when they are due in the same slot. |
| `needs` | `[]` | Preflight checks. If one fails, takt skips the job and records why. |
| `wants` | `[]` | Preflight checks. If one fails, takt records a warning and runs the job. |
| `catch_up` | `"run-once"` | After a sleep, `run-once` runs a missed slot once. `skip` drops a start that is more than 5 minutes late. `skip` cannot be used with `run_at_load` or `on_event`, because takt cannot tell those starts from a late slot. |
| `run_at_load` | `false` | Also run the job when the scheduler loads it (at login). |
| `on_event` | none | Windows only. An event query (the XML of a Task Scheduler event trigger) that also starts the job, for example a Remote Desktop session event. launchd and systemd refuse a job with `on_event`. |
| `bundle` | none | macOS only. Added to `AssociatedBundleIdentifiers` of the agent of the jobs file. |
| `ssh_key` | none | The path of a private key file that ssh uses for this job. See [SSH keys](#ssh-keys). |
| `replaces` | `[]` | Old schedules that `install` retires. See [replaces](#replaces). |
| `notify` | none | Where takt sends notices: `ntfy://<topic>` (ntfy.sh), or an `http://` or `https://` URL that takes a POST. See [Notifications](#notifications). |
| `notify_after` | `1` | The number of bad runs in a row before takt sends one alert. |

### Steps

```toml
[[job.ingest.step]]
id = "index"
command = ["/usr/local/bin/ingest", "--reindex"]

[[job.ingest.step]]
id = "ingest"
command = ["/usr/local/bin/ingest", "--json"]
report = "json-failed-sources"
stdout = "~/.local/state/takt/ingest.log"
```

Steps run in order. A failed step does not stop the next step. Each step has `id`, `command`, `stdout`, `stderr`, `report` and `timeout`. Two steps of a job cannot have the same `id`.

`timeout` is the longest time a step can run: seconds, or a text such as `"90s"`, `"10m"`, `"2h"` or `"1d"`. When the time is over, takt ends the step and each process that it started, and the step is `failed` with the note `timed out after <n>s`. Without `timeout`, a step can run for any length of time, except a watch step (60 seconds).

`report = "json-failed-sources"` reads the last JSON line of the step output. If `error.failed_sources` holds names, the step is `partial` and the names show in the status, also when the step exits with 0. If `error` is not an object (`{"error": "connection refused"}`), its text becomes the note of the step.

## Watches

A watch step tells you when its output changes. Set `report = "watch"`. The command prints a value, and takt compares it with the value that it told you last time. A single-command job can set the watch keys in the job table:

```toml
[job.ado-item]
schedule = "*/10 * * * *"
needs = ["owa:nc"]
notify = "ntfy://my-topic"
command = "owa-ado wi 1234 -P MyProject | jq -r '.fields.\"System.ChangedDate\"'"
report = "watch"
compare = "changed"
cooldown = "30m"
```

| Key | Default | Meaning |
|---|---|---|
| `compare` | `"changed"` | How takt compares the output. See the table below. |
| `target` | none | The number for `above` and `below`, or the value for `equals`. |
| `expect` | none | A regular expression. If the output does not match, the read is broken. |
| `cooldown` | `0` | The shortest time between two notices of this step. takt keeps a notice that comes too early and sends it after the cooldown. |
| `flap_max` | `0` (off) | If the value moves more than this many times in `flap_window`, takt stops the separate notices. At the end of the window, and after the cooldown, it sends one digest with the number of moves. |
| `flap_window` | `"1h"` | The window for `flap_max`. |

| `compare` | takt tells you when |
|---|---|
| `changed` | The output is different from the value that it told you last time. |
| `above`, `below` | The number goes above or below `target`. takt tells you again only after the value goes back. |
| `equals` | The output becomes `target`. |
| `new-items` | A line comes that takt has not seen before. Each line is an item. takt remembers the last 10000 items. |

Rules:

- **A broken read is not a change.** If the command exits with an error, runs past `timeout`, prints nothing, does not match `expect`, or prints no finite number for `above` or `below` (`nan` and `inf` are not numbers here), the step is `failed`. takt does not compare the output, and it keeps the last good value. Failed runs go to the failure alerts, see [Notifications](#notifications).
- **A new watch does not send a notice.** The first read of `changed` and `new-items` is the start value. For `above`, `below` and `equals`, a value that is already in the state at the first read sends one notice.
- **One notice for each change.** A value that stays changed, or stays above the line, sends no more notices.
- **The note shows the result.** The note of the step tells what happened in each run: `baseline`, `no change`, `A -> B`, `2 new`, `flapping`, or the reason that a notice waits. `status` and the dashboard show the note.

takt keeps the state of each watch in `<state>/notify/<id>.json`.

## Notifications

A job with `notify` sends notices. A job without `notify` sends nothing: the notes in its records still show what takt would tell you.

| Notice | When |
|---|---|
| Failure alert | The job is `failed`, `partial`, `skipped` or `lock-timeout` for `notify_after` runs in a row. takt sends one alert for each series of bad runs. The text is the status and the detail of the run. |
| Recovery | The first `ok` run after a failure alert. |
| Watch notice | A watch step saw a change. See [Watches](#watches). |

takt sends each notice as a POST. The body is the text, and the `Title` header is `takt <device>: <job id>`. `ntfy://<topic>` sends to `https://ntfy.sh/<topic>`. If a notice cannot be sent, takt records `notify_error` and does not mark the notice as sent. The next run sends it again. If a failure alert cannot be sent and the next run is `ok`, the recovery notice includes the failure. The record holds the notices that it sent in `sent`, and `takt show` lists them.

`run --dry-run` sends nothing.

## Updates

Each jobs file gets one more job, `takt-update`, unless `[settings] update = false`. It runs `takt update` every hour at minute 7 (`update = "<cron>"` sets another schedule). `install` registers it with the other jobs, and `status` shows it.

`takt update` fetches `takt.py` from GitHub at `settings.update_ref` (default: newest stable release tag). If the file is the same, it does nothing. If it differs, takt runs the new file with `--version` and with `render` on this device's jobs file. Only if both succeed does it replace `takt.py`, in one step. A run that starts during the update reads the old file or the new file, never a part of one.

- A `takt.py` in a git checkout is left to git, and the job records `ok`.
- With the default `update_ref`, a copy that `push` put on a host stays until a release with a higher version exists. A release at or below the version of the copy is not installed. To follow a branch on a host, set `update_ref` to that branch. To stop updates, set `update = false` in that host's jobs file.
- A job with the same id, `takt-update`, in your jobs file replaces the built-in one.
- `update` replaces only `takt.py`. The scheduler files stay. If a new version writes them in a different form, run `install` again.

## Schedules

takt reads five cron fields: minute, hour, day of month, month, day of week. Each field can be `*`, a number, a range (`1-5`), a list (`0,30`) or a step (`*/15`). `@hourly`, `@daily`, `@weekly` and `@monthly` also work.

Limits:

- Month names and day names (`JAN`, `MON`) are not supported.
- A day of month and a day of week in the same expression are not supported. Cron runs on either day, but launchd and systemd need both.
- Task Scheduler cannot run every minute inside a range of hours (`* 9-17 * * *`).
- Task Scheduler takes at most 48 triggers per task. takt writes one trigger for each time of day, unless the minutes repeat evenly across all hours and the step divides 60 (`*/15 * * * *` is 1 trigger; `*/7 * * * *` is 9, because cron starts again at `:00`). `*/5 9-17 * * 1-5` needs 108, so `install` refuses it on Windows before it changes anything. Use fewer times, or split the job.

A schedule that never matches a date (`0 0 30 2 *`) is an error when takt loads the file. Sparse schedules work: takt searches for slots across 8 years, so a yearly job or a job on 29 February finds its slot.

Schedules use the clock of the host that runs the job.

## SSH keys

A scheduled job cannot answer a passphrase prompt or a 1Password approval. Give the job its own key without a passphrase:

```sh
ssh-keygen -t ed25519 -N '' -C 'takt:backup' -f ~/.ssh/takt_backup
```

```toml
[job.backup]
ssh_key = "~/.ssh/takt_backup"
```

takt sets `TAKT_SSH_KEY` to the expanded path for each step of the job. If takt cannot read the file, it skips the job. It does not let ssh fall back to the agent.

ssh does not read `TAKT_SSH_KEY` by itself. Add this block to the top of `~/.ssh/config` (macOS and Linux), before each other line:

```
Match exec "printenv TAKT_SSH_KEY"
  IdentityFile ${TAKT_SSH_KEY}
  IdentitiesOnly yes
  IdentityAgent none
  ControlMaster no
  ControlPath none
Match all
```

ssh uses the first value that it finds, so the block must come first. `Match all` ends the block. Without it, an `Include` below the block applies only to takt jobs. `ControlPath none` stops the job from using an open shared connection, which is logged in with a different key. Then `ssh`, `rsync` and `git` in the job use only that key and never ask the agent.

takt cannot limit what the key can do. Each process that runs as you can read the file. Set the limit on the server, in `authorized_keys`:

```
restrict,from="100.64.0.10" ssh-ed25519 AAAA... takt:backup
```

`command="..."` limits the key to one command, for example `rrsync` for one directory.

If the server runs Tailscale SSH (`tailscale set --ssh`), connections over the tailnet bypass `authorized_keys`: Tailscale signs in the device, and the key and its limits are not used. Tailscale SSH takes only port 22. Let sshd also listen on a second port of the tailnet address, for example 2222, and point the job at that port with a `Host` alias. Your own logins keep Tailscale SSH, and the job key gets its limits.

## Preflight checks

`needs` and `wants` take the same check names. A check can also be a command as an argv list, which passes when it exits with 0:

```toml
needs = [["C:\\Program Files\\PowerShell\\7\\pwsh.exe", "-NoProfile", "-File", "C:\\Users\\me\\bin\\wsl-running.ps1"]]
```

| Check | Passes when |
|---|---|
| `exe:<name>` | `<name>` is on `PATH`. |
| `fda` | This process can read `~/Library/Messages/chat.db`. This tests macOS Full Disk Access. If it fails, the message names the binary that needs the grant. |
| `fda:<path>` | This process can read `<path>`. |
| `owa:<profile>` | [owa-piggy](https://github.com/damsleth/owa-piggy) reports a valid token for the profile, and its reseed does not need a sign-in (`reseed.state` from `owa-piggy status --json`). An older owa-piggy without `--json` is checked on token expiry only. |

`takt preflight` runs all checks now.

## Ordering with `after`

If `ingest` has `after = ["token-refresh"]`, and both jobs are due in the same slot, the refresh runs first. The ingest runs the refresh itself, under the locks that it holds. When the scheduler starts the refresh a moment later, the refresh sees the record and exits. The refresh runs once, in each order of start. A dependency with `catch_up = "skip"` is not pulled in when its slot is more than 5 minutes old.

The `needs` and `wants` checks of the ingest run after the refresh, so the refresh can make a check pass. See [design.md](design.md#ordering).

## replaces

`replaces` names old schedules that `install` takes out of service before it registers the new job.

| Value | What `install` does |
|---|---|
| `launchd:<label>` | Runs `launchctl bootout`, then moves the plist to `~/.local/state/takt/retired/`. |
| `cron:<text>` | Saves the crontab to `~/.local/state/takt/crontab.bak`, then comments out each live line that contains `<text>`. |
| `schtasks:<task>` | Windows. Ends the task, then disables it (`schtasks /Change /DISABLE`). The task stays, so `/ENABLE` brings it back. |

`uninstall` does not restore these. The retired plist and the crontab backup stay in the state directory.

## Status values

| Status | Meaning |
|---|---|
| `ok` | Every step exited with 0 and reported no failed sources. |
| `partial` | Some steps failed or reported failed sources. |
| `failed` | Every step failed. |
| `skipped` | A `needs` check failed. The record holds the reason. |
| `lock-timeout` | The job waited longer than `lock_timeout`. |
| `never` | No record exists. |

The record (`~/.local/state/takt/<id>.json`) also holds the slot, the trigger, the wait for locks, the duration and the result of each step and preflight check.

The default updater selects the newest `vX.Y.Z` tag. It skips versions at or below the running version. To select a branch or tag, set `update_ref` or use `--ref`.
