# Operating Systems – Laboratory Works

**Student:** Buliga Vladislav, group FAF-243  
**Course:** Operating Systems, FCIM / FAF, UTM, 2026–2027  
**Checked by:** Reițman Patricia, asist. univ.

All laboratory works are on the `main` branch, each in its own folder (`lab1/` … `lab18/`). Each one is also available on its own branch:

| Branch | Laboratory work | Contents |
|---|---|---|
| `lab1` | Lab 1 – The OS as a Resource Manager (Linux) | report (.docx + .md), screenshots |
| `lab2` | Lab 2 – Meet the OS You Will Build (xv6) | report, `sleep.c`, `pingpong.c`, screenshots |
| `lab3` | Lab 3 – The Command Line: Shell, Pipes and Text Filters | report, `oneliners.sh`, `report.sh`, screenshots |
| `lab4` | Lab 4 – The xv6 Shell from the Outside | report, `sleep.c`, `args.c`, `args_linux.c`, `Makefile`, screenshots |
| `lab5-6` | Labs 5–6 – The File System (Linux and xv6), one combined report | report, `mystat.c`, `find.c`, `Makefile`, screenshots |
| `lab7-8` | Labs 7–8 – Processes and Pipes (Linux and xv6), one combined report | report, `run.c`, `zombie.c`, `redirect.c`, `pipeline.c`, `pipeline3.c`, xv6 `user/run.c`, `pingpong.c`, `primes.c`, `Makefile`, screenshots |
| `lab9-10` | Labs 9–10 – System Calls (strace on Linux, a new `trace` system call in xv6), one combined report | report, `syscalls.c`, xv6 `trace` changes (`trace.patch` + changed files), `notes.txt`, screenshots |
| `lab11` | Lab 11 – The Race and the Semaphore (Linux) | report, `race.c`, `mutex.c`, `sem.c`, `order.c`, `parking.c`, `atomic.c`, screenshots |
| `lab12` | Lab 12 – Producer, Consumer and the Other Tools (Linux) | report, `prodcons.c`, `condvar.c`, `readers.c`, `deadlock.c` (fixed), screenshots |
| `lab13` | Lab 13 – Semaphores in Your Own Kernel (xv6) | report, `notes.txt`, `kernel/sem.c`, `semtest.c`, `mix.c`, changed files + `lab13.patch`, screenshots |
| `lab17` | Lab 17 – Threads Share Memory, and Race (Linux) | report, `fire.c`, `fire4.c`, screenshots |
| `lab18` | Lab 18 – A User-Level Thread Switch (xv6) | report, `notes.txt`, `uthread.c`, `uthread_switch.S`, `Makefile` + `lab18.patch`, screenshots |

The xv6 programs go into `~/xv6-riscv/user/`, with a line `$U/_NAME\` added to `UPROGS` in the Makefile.
