# A dev server took the whole machine, and the agents died first

**Impact:** on a 30 GB Linux box that runs a fleet of coding agents, one development server grew to 27.6 GB in eight minutes. The kernel killed two agent sessions before it killed the server. Load average reached 70.
**First diagnosis:** too many agents running at once. It was one process, and the agents were the victims.

## What it looked like

The machine's memory and CPU graphs went to 100% together. Two agent sessions stopped mid-task with no error of their own. A minute later everything recovered without anyone doing anything.

## Cause

An agent had started a preview server as a transient systemd user unit, which is the right way to make a process outlive the agent session. The server hit a module it could not resolve, a stylesheet import pointing at a path that did not exist, and instead of failing it kept recompiling. Each pass leaked.

```
preview.service: Failed with result 'oom-kill'.
preview.service: Consumed 28min 29.764s CPU time over 8min 15.145s wall clock time, 27.6G memory peak, 7.8G memory swap peak.
```

Nothing limited it. A user service has no memory limit unless someone sets one, so the only limit was the machine.

## Why the agents died first

The kernel log shows three kills (lines trimmed to the fields that matter). The first two are agent processes holding about 140 MB each. The process holding the memory comes third, 81 seconds after the first kill.

```
07:27:17 Out of memory: Killed process 334794 (claude)       anon-rss:138540kB  oom_score_adj:800
07:27:37 Out of memory: Killed process 333397 (claude)       anon-rss:145060kB  oom_score_adj:800
07:28:38 Out of memory: Killed process 339019 (next-server)  anon-rss:3055348kB oom_score_adj:200
```

The last column explains the order. The OOM killer ranks processes by memory use plus `oom_score_adj`, where each point of adjustment is worth one thousandth of the machine's RAM and swap. An adjustment of 800 adds the equivalent of 80% of the machine to a process's score. Agent sessions on this box run with 800, so that they are sacrificed before the host that launches them, which runs with 100. systemd gives ordinary user services 200. On this machine the difference between 800 and 200 was worth about 23 GB of score, so a 140 MB agent outranked almost anything.

The policy is reasonable when the agents are the heavy processes. It is backwards when something else is.

All three kills were global ones (`constraint=CONSTRAINT_NONE`): the whole machine was out of memory, so every process was a candidate.

## Fix

Give every user service a ceiling, so a runaway process runs out of memory inside its own control group and the kernel has only that group to choose from.

`~/.config/systemd/user/service.d/50-memory-cap.conf` applies to every user service, including transient ones started with `systemd-run`:

```ini
[Service]
MemoryHigh=6G
MemoryMax=8G
MemorySwapMax=1G
```

The swap line matters as much as the others. Without it a capped service moves into swap and the machine stalls on I/O before anything is killed.

Then give the processes that must survive a floor. `MemoryMin=` is only as strong as the weakest ancestor: the kernel caps a group's effective protection by its parent's, so the value has to be set on every level from the root down. For a user service that means two system drop-ins and two user ones:

```
user.slice                       MemoryMin=12G   /etc/systemd/system/user.slice.d/
└─ user-1000.slice               MemoryMin=12G   /etc/systemd/system/user-1000.slice.d/
   └─ user@1000.service          MemoryMin=12G   /etc/systemd/system/user@1000.service.d/
      └─ app.slice               MemoryMin=12G   ~/.config/systemd/user/app.slice.d/
         ├─ agent-host.service   MemoryMin=2G    plus MemoryHigh, MemoryMax, MemorySwapMax = infinity
         └─ agents.slice         MemoryMin=10G
```

Read it back from the kernel, not from systemd:

```sh
cd /sys/fs/cgroup/user.slice
cat memory.min user-1000.slice/memory.min user-1000.slice/user@1000.service/memory.min
```

The floor protects those groups from reclaim. It does not change who the OOM killer picks. The ceiling does that job, by making the out-of-memory event local.

## Checking that the cap works

A unit that allocates 800 MB under a 200 MB limit:

```
test.service: Failed with result 'oom-kill'.
test.service: Consumed 168ms CPU time over 3.180s wall clock time, 200M memory peak.

oom-kill:constraint=CONSTRAINT_MEMCG,oom_memcg=/user.slice/.../app.slice/test.service,task_memcg=/user.slice/.../app.slice/test.service
Memory cgroup out of memory: Killed process 3819015 (python3) anon-rss:204288kB oom_score_adj:200
```

`CONSTRAINT_MEMCG` with `oom_memcg` equal to `task_memcg` is the line to look for. The kernel chose from one group, and nothing outside it was a candidate, whatever its adjustment.

## The trap in raising the limit for one unit

The obvious way to give one heavy job more room does nothing:

```sh
systemd-run --user --unit=big -p MemoryMax=16G ...
systemctl --user show big -p MemoryMax
# MemoryMax=8589934592
```

`systemd-run -p` writes the property into the transient unit file itself. A drop-in always overrides the unit file it extends, and `service.d/` is a drop-in for every service. The default wins over the explicit request, and no warning is printed. It fails the same way in both directions: the first version of the check above asked for 200 MB on the command line, and the process allocated 800 MB and printed `survived`.

A drop-in for that one unit does take precedence over a type-wide one, and `set-property` writes exactly that:

```sh
systemd-run --user --unit=big ...
systemctl --user set-property --runtime big.service MemoryHigh=16G MemoryMax=16G
cat /sys/fs/cgroup/user.slice/user-1000.slice/user@1000.service/app.slice/big.service/memory.max
```

## Lessons

1. A default limit on every service is worth more than a rule about how many things may run at once. The rule failed the first time one process misbehaved.
2. Read `oom_score_adj` in the kill log before concluding who used the memory. The first process killed is the one with the worst score, which is not the same as the one with the most memory.
3. A protection that depends on every ancestor has to be read back at every level. Setting it on the leaf looks right in `systemctl show` and does nothing.
4. An override that is itself overridden fails silently. After changing a limit, read `memory.max` from the control group, and test a limit by trying to exceed it.
5. A dev server that cannot resolve an import may loop instead of exiting. Treat any long-lived preview as a process that can run away.
