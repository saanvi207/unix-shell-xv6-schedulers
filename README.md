# Unix Shell & xv6 CPU Schedulers in C

Two low-level systems projects written in C:

1. **C-Shell** (`c-shell/`): a Unix shell built from scratch. It has its own lexer and grammar validator, pipes, I/O redirection, job control, and process-debugging built-ins: an `lsof`-style file inspector and a `ptrace`-based syscall tracer.
2. **xv6 Schedulers** (`xv6-riscv/`): the MIT xv6 RISC-V teaching kernel, extended with **FCFS** and **Multi-Level Feedback Queue (MLFQ)** schedulers alongside the default round-robin one. The repo also includes kernel instrumentation and a benchmark that compares the three on real QEMU runs.

**Tech:** C (C23, strict POSIX flags), RISC-V, QEMU, GCC, Make, Docker, Python (matplotlib), `ptrace`, `/proc`, POSIX signals

---

## Highlights

- **About 5,000 lines of C** for the shell, split into modules: lexer, executor, job control and the built-ins.
- **Hand-written lexer** using maximal munch, with single quotes, double quotes and escapes. A **right-linear grammar validator** rejects malformed command lines before anything runs.
- **Full job control:** background jobs (`&`), stopping and resuming jobs, sending signals to a single process or a whole job, and terminal (foreground process group) handoff.
- **`snoop`:** a syscall tracer like `strace -c`, built on `ptrace`. It reports call counts and the total time spent in each syscall, and it can attach to a running process.
- **MLFQ scheduler in the xv6 kernel:** four priority queues with 1/4/8/16-tick slices, demotion when a process uses its whole slice, no penalty for giving up the CPU early, and a priority boost every 48 ticks so long jobs don't starve.
- **Measured results:** on a mixed CPU-bound and I/O-bound workload, MLFQ had **44% lower average turnaround** and **57% lower average waiting time** than FCFS. Its response time matched round-robin's (1.25 ticks), while FCFS's was 167.5 ticks.

---

## Part 1: C-Shell

### Features

- **Custom prompt** showing the user, the host name and the working directory, with the home directory shown as `~`.
- **Pipes and redirection:** `|`, `<`, `>`, `>>`, freely combined into pipelines.
- **Background and sequential execution:** `&` and `;`.
- **External commands** run through `fork` and `exec`.

### Built-in commands

| Command | What it does |
|---|---|
| `hop` | Change directory (`cd`) |
| `reveal` | List directory contents (`ls`) |
| `peek` | Print stdin or files, `-r` to reverse |
| `locate` | Find a command's binary (`which`) |
| `activities` | List the background and stopped jobs the shell is tracking |
| `resume` | Continue a stopped job in the foreground or background |
| `ping <target> <signal>` | Send a signal to a pid, or to every process in a job with `%job` |
| `spy [pid]` | List a process's open files (cwd, txt, mem, fds) from `/proc` (Linux only) |
| `snoop cmd [args]` / `snoop -p pid` | Trace system calls with `ptrace` and print per-syscall counts and total time (Linux only) |

### Run it

The shell targets Linux: `spy` reads `/proc`, and `snoop` uses Linux `ptrace`. On macOS, the included script builds and runs it inside a Linux Docker container:

```bash
cd c-shell
./linux.sh           # build in Linux, then open the shell (Ctrl-D to exit)
./linux.sh build     # compile only, with strict warning flags
./linux.sh bash      # open a Linux bash prompt with shell.out already built
```

The script mounts your source read-only and copies it into the container, so nothing on your machine is modified. The first run builds a small `cshell-linux` image (GCC 14 + tools).

Natively on Linux (GCC 14+), or for a quick check on macOS:

```bash
cd c-shell
make clean all
./shell.out
```

### Layout

- `c-shell/src/`: source (`main.c`, `lexer.c`, `exec.c`, `ping.c`, `spy.c`, `snoop.c`, …)
- `c-shell/include/`: headers, including `syscall_table.h` (the syscall number-to-name table for `snoop`)
- `c-shell/Dockerfile`, `c-shell/linux.sh`: the Linux build and run environment

---

## Part 2: xv6 CPU Schedulers

### What was added

- **Scheduler chosen at compile time** (`SCHEDULER=RR|FCFS|MLFQ`). Only one policy is ever compiled into the kernel.
- **MLFQ** in `kernel/proc.c` and `kernel/trap.c`:
  - 4 queues with time slices of 1, 4, 8 and 16 ticks
  - always runs the highest non-empty queue, first-in first-out within a queue
  - a process is demoted when it uses its full slice. If it blocks early it keeps its level, so I/O-bound processes stay at high priority.
  - every 48 ticks, all processes are boosted back to queue 0
- **FCFS:** runs the earliest-arrived runnable process until it blocks or exits.
- **Instrumentation** (`STATS=1`): the kernel records creation, first-run, exit, running and waiting ticks for every process, plus a per-tick queue log under MLFQ.
- **`Ctrl-p` process dump** showing the active scheduler, each process's queue, its slice usage and its position in the queue.
- **`schedulertest`:** a fixed benchmark of 2 CPU-bound and 2 I/O-bound processes.

### Results

Same workload under each scheduler, on a single CPU, averaged over the 4 benchmark processes (in ticks, lower is better):

| Scheduler | Avg. Turnaround | Avg. Waiting | Avg. Response |
|---|---|---|---|
| FCFS | 273.75 | 210.00 | 167.50 |
| Round-robin | 162.25 | 98.75 | 1.25 |
| **MLFQ** | **154.25** | **91.00** | **1.25** |

![MLFQ queue timeline](report_xv6/mlfq_timeline.png)

*The CPU-bound processes sink through the queues and are boosted back up every 48 ticks. The I/O-bound processes stay in queue 0 for their whole run.*

The full analysis, including FCFS's convoy effect and the tradeoffs between MLFQ and round-robin, is in [`report_xv6/REPORT.md`](report_xv6/REPORT.md).

### Run it

Requires a RISC-V cross-compiler and `qemu-system-riscv64` (version 7.2 or later):

```bash
# macOS
brew tap riscv-software-src/riscv && brew install riscv-tools qemu
# Debian/Ubuntu
sudo apt install gcc-riscv64-unknown-elf qemu-system-misc
```

```bash
cd xv6-riscv
make clean; make qemu                          # round-robin (default)
make clean; make qemu SCHEDULER=FCFS
make clean; make qemu SCHEDULER=MLFQ
make clean; make qemu CPUS=1 SCHEDULER=MLFQ STATS=1   # with timing logs
```

Inside xv6, run `schedulertest`. Press `Ctrl-p` to dump the process table and `Ctrl-a x` to quit QEMU. Run `make clean` whenever you change `SCHEDULER` or `STATS`, because both are compiled in as `-D` flags.

### Layout

- `xv6-riscv/kernel/`: `proc.c`/`proc.h` (the schedulers, priority boost and `procdump`), `trap.c` (the per-tick hooks)
- `xv6-riscv/user/schedulertest.c`: the benchmark workload
- `report_xv6/`: the report, the timeline plot and `plot_mlfq_timeline.py`

---

*xv6 is © MIT, used under its license (see `xv6-riscv/LICENSE`). All scheduler and instrumentation changes are my own.*
