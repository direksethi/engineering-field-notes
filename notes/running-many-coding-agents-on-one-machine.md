# Running many coding agents on one machine

Notes from operating a single headless Linux box as the execution machine for AI coding agents, with several sessions and their subagents working at once.

## Processes die with the session unless you move them

An agent session typically runs inside its own control group, and the host stops that group when the session goes idle. Everything in the group dies with it, including processes started with `nohup` or `setsid`. A preview server started by an agent disappeared this way.

Anything that must outlive the session gets its own unit:

```sh
systemd-run --user --unit=preview-myapp --working-directory="$PWD" /usr/bin/env npm run dev
journalctl --user -u preview-myapp
systemctl --user stop preview-myapp
```

## Bind previews to the private network, not to everything

A dev server on `0.0.0.0` on a machine without a firewall is on the LAN. Bind to the private overlay address instead, so it is reachable from your own devices and nowhere else. Verify with `curl` from the box before handing anyone a link.

## Parallel agents are a memory problem before they are a CPU problem

Thirteen agents each running a dependency install, a type check and a build exhausted 16 GB of RAM and 3 GB of swap, and the host process was killed. Nothing was lost only because every agent wrote to its own directory.

What works:

- Cap heavy parallelism at two or three. Research and reading scale wide. Installs and builds do not.
- Tell each agent to run one heavy command at a time.
- Give each agent its own directory, so an interrupted run leaves usable partial work and resuming is cheap.
- Check `free` before fanning out, not after.

A cap on parallelism is a rule, and one runaway process is enough to break it. Give every user service a memory ceiling as well, so a single dev server cannot take the machine, and check which process the OOM killer would pick first. On this box it was the agents. See [postmortem 07](../postmortems/07-a-dev-server-took-the-machine-and-the-agents-died-first.md).

## One sign-in, held by one process

Several agent CLIs each holding a copy of a rotating refresh token will invalidate each other, and sessions get logged out at random. One local process should own the sign-in and the others should go through it. See [mcp-token-relay](https://github.com/direksethi/mcp-token-relay).

## Never kill by pattern from inside the thing you are matching

`pkill -f "<pattern>"` matches the shell running it when the pattern appears in its own command line. Kill by PID, or look the PID up from the listening port.

## Write the operating rules down where every agent reads them

One instruction file, loaded by every agent, that states which machine does what, which account belongs to which project, what needs approval, and the traps already found, each with the date it was found. When a rule turns out to be wrong, the agent that discovers it fixes the file. Agents follow written boundaries well and inferred ones badly.

## Separate accounts by wrapper, not by memory

One command per account (`mail-personal`, `mail-work`) that sets its own config directory and clears inherited credentials is harder to misuse than one command plus a rule to remember which profile is active. Read-only wrappers that refuse write methods are better still for anything an agent only needs to read.
