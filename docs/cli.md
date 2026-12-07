# Commands

takt reads `~/.config/takt/jobs.toml` unless you give `--spec <file>` after the command. `--state <dir>` sets the state directory the same way.

`install`, `uninstall`, `push`, `start`, `enable`, `disable`, `secret set` and `secret rm` change the scheduler, another host or the secrets of this host. Without `--allow-writes`, they show a plan and stop. `run` executes a job at once, `init` writes a new jobs file, and `render` writes files to a folder.

## Daily use

| Command | What it does |
|---|---|
| `takt` | Opens the TUI. The same as `takt ui`. |
| `takt status` | Shows the scheduler state, the last run and the next slot of every job. |
| `takt status -A` | The same for every device in the takt-net, if `settings.status` lets this device show them. Hosts run in parallel. |
| `takt status --here` | This device's jobs, whatever `settings.status` says. |
| `takt status --json` | The same rows as JSON, for other tools. |
| `takt show <id>` | Shows the last record of a job: steps, exit codes, step notes, preflight, and the end of its logs. |
| `takt start <id>` | Starts the job now, through the scheduler. The run records the trigger `start`, and `catch_up = "skip"` does not drop it. If the job is already running, also while it waits for a lock, takt says so and starts nothing. Needs `--allow-writes`. |
| `takt web [--bind A] [--port N] [--allow-writes]` | Serves the dashboard on the Tailscale address of this device. `install` runs it as a service on the devices in `settings.web`. See [web.md](web.md). |
| `takt report` | Sends the job rows of this device to the web devices now. Each run of a job also sends them. |
| `takt update [-A] [--ref R]` | Installs the `takt.py` from GitHub (`settings.update_ref`, default: newest stable release tag) when it differs. Before it replaces the file, the new file must start and must load this device's jobs file. A `takt.py` in a git checkout is left to git (`--force` replaces it). `-A` also updates every host. Each device also runs this every hour, see [Updates](jobs.md#updates). |
| `takt enable <id>` | Arms the schedule of an installed job. Needs `--allow-writes`. |
| `takt disable <id>` | Disarms the schedule. The job stays installed. Needs `--allow-writes`. |

`SCHED` in the status table is `on` (installed and armed), `off` (installed, disarmed) or `-` (not installed). `NEXT` uses the clock of the host.

## Status across devices

The takt-net is the controller (the device with the `jobs.<host>.toml` files) and its hosts. `[settings] status` in the controller's `jobs.toml` sets where job statuses show. `push` and `install` copy it to each host in `~/.config/takt/net.toml`, with the list of the other devices.

| `status` | `takt status -A` and the TUI show |
|---|---|
| `master` (default) | On the master (`[settings] master`, default the controller): every device. On other devices: a pointer to the master. |
| `all` | On every device: every device. Each device must reach the others with `ssh <name>`. |
| `client` | On every device: only its own jobs. |
| `none` | Nothing. |

A device in `[settings] web` shows every device on its web page whatever the mode is, except `none` ([web.md](web.md#which-devices-the-page-shows)). `takt status --here` shows the jobs of this device in every mode. `takt show <id>` is not affected, so the TUI on the master can preview any device. Run `takt --host <h> push --allow-writes` after you change the mode, so each host gets it.

## Setup

| Command | What it does |
|---|---|
| `takt init` | Writes a starter `jobs.toml` with one example job. It never overwrites a file. |
| `takt install` | Registers every job with the scheduler of this OS. |
| `takt uninstall [id ...]` | Stops and removes jobs. Without ids, it removes every job in the file and every takt job that the scheduler still has. |
| `takt preflight` | Runs the `needs` and `wants` checks of every job and prints the result. |
| `takt run <id>` | Runs a job through the wrapper now, in this terminal. The scheduler calls this command. |
| `takt run <id> --dry-run` | Shows the locks, the `after` order, the preflight result and the steps. Runs nothing. |
| `takt render [--out DIR]` | Writes the launchd, systemd and Task Scheduler files to `DIR` (default `./staging`). |
| `takt secret set <name> [--expires YYYY-MM-DD]` | Stores a secret for unattended jobs in the store of this OS. The value comes from stdin. On a terminal, takt asks for it and does not show it. Needs `--allow-writes`. Without it, takt reads no value. See [Secrets](jobs.md#secrets). |
| `takt secret list [--json]` | Shows each secret: its state (`ok`, `expiring`, `expired`, `missing`), its store, its expiry date and the jobs that use it. It never shows a value. Exits with 1 when a job uses a secret that is missing or expired. |
| `takt secret rm <name>` | Removes a secret from this host. Needs `--allow-writes`. |

`install` on each OS:

- macOS: writes one LaunchAgent for the jobs file, `~/Library/LaunchAgents/dev.takt-tick.<hash>.plist`, and runs `launchctl bootstrap`. The agent wakes at the slots of all the jobs and runs `takt tick`, which starts each job that is due. macOS shows one login item for the jobs file, not one for each job.
- Linux: writes `~/.config/systemd/user/takt-<id>.{service,timer}`, then runs `daemon-reload` and `enable --now`.
- Windows: writes the task XML to the state directory and runs `schtasks /Create /TN \takt\<id>`.

Run `install` again after you edit the jobs file. It replaces each registration: launchd boots out the loaded copy first, and systemd restarts the timer. If launchd refuses to boot out a loaded job (a takt job or a `replaces` target), `install` stops before it moves or writes a plist. Each label is booted out once, also when two jobs replace the same label or a `replaces` names a job that `install` retires. On systemd, a restart runs a missed slot once (`Persistent=true`). If you removed or renamed a job, `install` first retires the takt job that the scheduler still has under the old id. `install` and `uninstall` only touch jobs installed from the same jobs file: a job that another jobs file installed (another `--spec`) is left alone. If this jobs file has a job with the same id, `install` refuses and changes nothing: rename the job, or uninstall it with the other file first. If you removed a job's schedule, `install` disables and removes its old systemd timer.

On macOS, `install` leaves an agent alone when it is loaded and did not change. Then macOS shows no new "can run in the background" notice. `install` also boots out and deletes the agents per job (`dev.takt.<id>.plist`) of takt 0.2 and older.

Before `install` and `uninstall` plan anything, takt reads the job list of the scheduler. It also finds a loaded takt job whose plist is gone, and it looks up each id that you give to `uninstall`. If it cannot read it (for example, no systemd user bus), the command prints the error, exits with 1 and changes nothing.

`uninstall` stops only the jobs that the scheduler has registered, including a run that is in progress: systemd stops the timer and the service, and Task Scheduler ends the task before it deletes it. On macOS, `uninstall` removes the jobs from the agent, or the agent when no job is left. A run in progress finishes, because the tick started it in its own session. If the scheduler refuses a stop, takt prints the error, exits with 1 and keeps the files of that job.

The scheduled command includes the `--spec` and `--state` paths that `install` used, as absolute paths. A job installed with `--state some/dir` keeps its records and locks there.

On a device named in `[settings] web`, `install` also installs and starts the web service, and on any other device it retires that service. `uninstall` without ids removes it. See [web.md](web.md).

`install` also retires what a job names in `replaces` (see [jobs.md](jobs.md#replaces)).

## Other hosts

| Command | What it does |
|---|---|
| `takt --host <h> <command>` | Runs the command on host `h` over ssh. `--host` must be the first argument. |
| `takt --host <h> push` | Copies `takt.py` and `jobs.<h>.toml` to the host. Needs `--allow-writes`. |
| `takt --host <h> install` | Pushes, then installs on the host. Needs `--allow-writes`. Without it, nothing is pushed, so the host plans from its current jobs file. If `jobs.<h>.toml` declares other jobs, a `NOTE` names the jobs that the push adds and drops. |
| `takt --host <h> secret set <name>` | Stores a secret on the host. Send the value on stdin, for example `op read "op://Vault/item/field" \| takt --host <h> secret set <name> --allow-writes`. ssh sends stdin to the host. The value is not in the ssh command line. Do not type the value: without a terminal on the host, takt cannot hide it. |

See [hosts.md](hosts.md).

## Migration from cron and launchd

| Command | What it does |
|---|---|
| `takt import-cron [--file F]` | Reads `crontab -l` (or `F`) and prints the jobs as TOML. |
| `takt import-plist <file>` | Reads a LaunchAgent plist and prints it as a job in TOML. |

Both commands only read. Copy the output into your jobs file and edit it.

`import-plist` takes the command from `ProgramArguments`. When the plist also has `Program`, that is the executable, and the first entry of `ProgramArguments` (which is only `argv[0]`) is dropped.

`import-cron` splits a line into steps only when the line is plain arguments, `;`, `>>` and `2>>`. These lines become one `/bin/sh -c` step with the text unchanged:

- shell expansion: `$`, backticks, `*`, `?`, `[`, `{`, `~`, and any backslash escape (`echo \;`)
- an environment prefix (`NAME=value cmd`), or a `2` before `>>` that is quoted or spaced (`echo "2">> f`, `echo 2 >> f`): the `2` is an argument
- any other descriptor before `>>` (`echo hi 1>> f`)
- a `#` inside the command (`echo abc#def`), and a shell builtin such as `cd`, `export` or `source` (`cd /tmp; ./run`), because the next command depends on it
- a quote next to an operator (`echo ";"`), because the quotes make the operator an argument
- a truncating `>`, pipes and other operators

A line with an unescaped `%` is not imported, because cron sends the text after `%` to the command as input, and a takt job has no input. `import-cron` prints a warning for it. An escaped `\%` becomes `%`. Environment lines such as `PATH=...` and `MAILTO=...` are not imported either. Each one gets a warning, so you can move the values to `[settings] path` or into the commands.

## TUI

The TUI is [fzf](https://github.com/junegunn/fzf) over `takt status -A`. The bottom pane shows `takt show` for the selected job.

The TUI shows the rows of the last refresh at once, from `ui.json` in the state directory. It then asks every host again, and replaces the rows when all hosts answered. The header shows the time of the rows.

The TUI starts in normal mode. In normal mode, letters are keys, not a filter.

| Key | Action |
|---|---|
| `j` / `k` | Move down or up. |
| `h` / `l` | Sort on the column on the left or on the right. The header marks the sort column with an arrow. |
| `r` | Reverse the sort direction. |
| `f` | Open the filter. Type to filter the rows. `enter` keeps the filter and goes back to normal mode. `esc` removes the filter and goes back to normal mode. |
| `enter` | Open `takt show` in a pager. |
| `esc` | Remove the filter. If there is no filter, quit. |
| `q` | Quit. |
| `ctrl-r` | Refresh. |
| `ctrl-s` | Start the job. Only with `takt ui --allow-writes`. |
| `ctrl-e` | Enable the job. Only with `takt ui --allow-writes`. |
| `ctrl-x` | Disable the job. Only with `takt ui --allow-writes`. |

The result of a key shows in the footer.

## Upgrade

Upgrade takt while no job runs. A wrapper that already runs keeps the version that it started with, and a new version can use other lock file names. To upgrade, disable the jobs or wait for their runs to end, run the installer again (or `takt --host <h> push --allow-writes`), then run `takt install --allow-writes`.

## Checks

| Command | What it does |
|---|---|
| `takt --check` | Runs the self-test. It needs no network and no credentials, and takes about 6 seconds. |
| `takt --version` | Prints the version. |

## Files

| Path | Contents |
|---|---|
| `~/.config/takt/jobs.toml` | The jobs of this machine. `TAKT_CONFIG` changes the directory. |
| `~/.config/takt/jobs.<host>.toml` | The jobs of another host. |
| `~/.config/takt/secrets/` | One `<name>.json` with the store, the date and the expiry of each secret. On Linux also `<name>.cred` (systemd-creds), on Windows `<name>.dpapi`. On macOS the value is in the login keychain. The directory is readable by you only. |
| `~/.local/state/takt/<id>.json` | The last run record of a job. `TAKT_STATE` changes the directory. |
| `~/.local/state/takt/locks/` | One lock file for each lock name. |
| `~/.local/state/takt/log/` | The output of the wrapper under launchd. |
| `~/.local/state/takt/retired/` | Plists that `install` took out of service. |
| `~/.local/state/takt/crontab.bak` | The crontab before `install` changed it. |
| `~/.local/state/takt/ui.json` | The rows of the last TUI refresh. The TUI shows them while it asks the hosts again. |

## Exit codes of `takt run`

| Code | Meaning |
|---|---|
| 0 | `ok`, or a deliberate skip (missed slot with `catch_up = "skip"`, or already run in this slot). |
| 1 | `partial` or `failed`. |
| 2 | Skipped, because a `needs` check failed. |
| 75 | `lock-timeout`. |
