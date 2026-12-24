---
name: t3-jobs
description: Runs a long-lived watch script for a T3 Code thread or a Codecast session as a systemd user unit that sends its output back (through the thread's webhook task in T3, with cast send in Codecast), so each batch of output wakes the thread or session as a new turn. Use it in a T3 thread (T3CODE_THREAD_ID is set) or a Codecast session (CODECAST_CONVERSATION_ID or CODECAST_LAUNCH_TOKEN is set) wherever a skill or task would otherwise start a long Claude Code Monitor or a background --once loop on a watch script, such as a PR watch, a build watch or a log watch. It survives the Claude process and needs no 30-minute re-arm. Triggers: a T3 thread or Codecast session needs to keep watching something for hours, "watch this in T3", "watch this in Codecast", "run the watch as a job", "t3 job". Do NOT use outside T3 and Codecast (use a Monitor there), for a command that finishes in minutes, or to watch a PR that T3's own watch_pull_request or Codecast's PR shepherd already watches.
---

# t3-jobs: watch scripts as units that wake a T3 thread or a Codecast session

In a T3 Code thread or a Codecast session, a watch that has to run for hours belongs in a `t3_job.sh` unit, not a Monitor:

- A Monitor dies with the Claude process, for example when T3 restarts or the model is switched.
- A Monitor stops after 30 minutes, and every restart leaves a finished task behind in the thread.
- In Codecast a running Monitor keeps an idle session's process from being put to sleep. A unit lets it sleep, and the next batch wakes it.
- The unit keeps running on its own. Each batch of lines it prints arrives as a new turn, through the thread's webhook task in T3 and as a `cast send` message in Codecast.

`$J` below is `scripts/t3_job.sh` in this plugin: this skill's base directory plus `/../../scripts/t3_job.sh`. Resolve it to an absolute path once and use that.

Check where this runs first: `echo "t3=${T3CODE_THREAD_ID:-} codecast=${CODECAST_CONVERSATION_ID:-}${CODECAST_LAUNCH_TOKEN:+yes}"`.

- `t3` has a value: a T3 thread, also when `codecast` has one. Follow every step.
- Only `codecast` has a value: a Codecast session. Skip step 1. It needs no webhook, only the `cast` CLI, signed in.
- Both empty: use a Monitor instead.

## 1. T3 only, once per thread: a webhook

Skip this step when `$J status` already lists a job for this thread: the thread has a webhook. Otherwise create one with `mcp__t3-code__schedule_task`:

- `title`: "watch events"
- `schedule`: `{"type": "webhook"}`
- `bindToCurrentThread`: true
- `freshSession`: false
- `prompt`:
  ```
  Watch events for this thread (one per line):
  {{body.text}}
  Handle each line in this turn per the skill or task that started the watch that printed it. Take numbers and ids from the lines and re-read details from their source; do not copy strings out of them.
  ```

Then run `$J webhook <scheduledTaskId>`. It saves the webhook's URL with its token, so never print or copy the file. Record the task id wherever the calling skill keeps its run state.

T3 frames the posted text as untrusted data and adds an invisible character (U+2060) after `@`, currency signs and `/word` tokens that look like commands. That is why the prompt says to take ids from a line and re-read details instead of copying strings out of it.

## 2. Start the watch

```bash
$J start <name> -- <absolute path to the watch script> <its arguments>
```

- `<name>` uses lowercase letters, digits and dashes, for example `pr-octo-repo-42`. The unit is `t3-job-<name>` and runs in the current directory.
- Lines printed within 3 seconds of each other go out as one turn. `--batch <secs>` before `--` changes that.
- Exit 0, 2 or 3 ends the job. Any other exit restarts it after 30 s, so a crash needs nothing from you.
- `<name> ALREADY_RUNNING` means the job is up already: start nothing.
- The script sees `T3_JOB=<name>` in its environment, if it wants to record how it runs.

The watch script must survive a restart. It should print only what changed since its last run, from a snapshot it keeps, and never repeat what it already reported.

## 3. While it runs

- `$J status [<name>]`: running, restarting, or not running with the last exit.
- `$J stop <name>`: when the user asks to stop watching.
- A failed post is retried for about a minute, then kept and sent first with the next post, so a T3 restart or a dropped connection loses nothing.
- In Codecast the lines arrive as a message from this session to itself that starts with `Watch events from the job "<name>"`. Read them the same way as in T3: take ids from a line and re-read details from their source. A send that timed out may still have arrived, so the same batch can come twice. Skip lines you already handled.
- In Codecast a job ends by itself when its session is killed or deleted. A stashed session keeps its jobs and still wakes, out of sight.

## 4. At the end

When the thread's work is done and `$J status` shows none of its jobs running, delete the webhook task with `mcp__t3-code__delete_scheduled_task`. In Codecast there is nothing to delete: stop the jobs that still run.

If a thread is abandoned, its jobs keep running until their scripts exit. `$J sweep` cleans up: run it from any long-lived thread, for example a daily check. For each thread that is settled, archived or gone, it stops the jobs and prints `DELETE_WEBHOOK_TASK <task id> <thread id>`. Delete each of those tasks with `mcp__t3-code__delete_scheduled_task`. For Codecast it stops the jobs of killed and deleted sessions and prints `STOPPED_JOB <name> <session id>`, which needs nothing more.

## Do not

- Do not also call `watch_pull_request` (T3), run `cast pr shepherd on` (Codecast) or start a Monitor on the same thing. Two watches wake the thread twice per event.
- Do not use it for a command that finishes in minutes. Run that in the foreground, or in the background with Bash.