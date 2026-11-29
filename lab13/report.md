# Report on laboratory work no. 13

**Course:** Operating Systems  
**Topic:** Semaphores in Your Own Kernel  
**Done by:** st. gr. FAF-243, Buliga Vladislav  
**Checked by:** Reițman Patricia, asist. univ.  
Chișinău, 2026

---

## 1 AIM OF THE WORK


### 1.1 Purpose of the laboratory work

In Laboratory works 11 and 12 semaphores were used from the C library. The purpose of this laboratory work is to build them inside the xv6 kernel, as three new system calls: sem_init, sem_down and sem_up, with the numbers 24, 25 and 26. The work shows that a semaphore is only a number, a spinlock that protects that number, and the kernel's sleep and wakeup, and that processes that wait on it really go to sleep and use no CPU.

### 1.2 Problem statement

The following tasks are required to be completed:

- give the three calls their numbers and add the user side (declarations, usys.pl stubs) and the test programs semtest.c and mix.c; check that the calls reach the kernel;
- write kernel/sem.c with a table of 8 semaphores and the three handlers, compile it into the kernel and register the handlers in the system call table; check with semtest that the order test and the ping-pong test work;
- run mix with and without a semaphore used as a lock and answer the questions about the implementation.

## 2 THEORETICAL BACKGROUND


### 2.1 Counting Semaphores

A counting semaphore is an integer value with two atomic operations. down (P, sem_wait) decreases the value if it is greater than 0, otherwise the caller waits until it becomes greater than 0; up (V, sem_post) increases the value and wakes up the processes that wait. Depending on the start value the same semaphore is a lock (1), a signal (0) or a counter of resources (N).

### 2.2 Spinlocks in xv6

Inside the kernel the value of a semaphore is shared by all CPUs, so it needs its own protection. xv6 uses spinlocks: acquire() loops on an atomic instruction until the lock is free and also disables interrupts on that CPU, release() frees the lock. A spinlock must be held only for a very short time, and a process must never give up the CPU (sleep) while holding one: xv6's scheduler checks this in sched() and panics with "sched locks".

### 2.3 Sleep and Wakeup

To wait without wasting CPU, a process sleeps on a channel, which is just an address, and another process wakes up every process sleeping on that address. The danger is the lost wakeup: if the condition is checked, then the lock is released, and the wakeup comes before the process has really gone to sleep, it would sleep forever. Our xv6 avoids this with sleep in two steps: sleep_prepare(chan) records the channel while the semaphore's spinlock is still held, then the spinlock is released, and sleep() puts the process to sleep only if the channel is still set. A wakeup(chan) that arrives in between clears it, so sleep() returns at once. A woken process must check the condition again, because wakeup wakes all sleepers on the channel and another one may take the unit first.

### 2.4 Adding a System Call in xv6

As with trace in Lab 10, a new system call needs: a number in kernel/syscall.h, a declaration in user/user.h, an entry in user/usys.pl (which generates the stub li a7, NUMBER; ecall; ret), a handler function in the kernel, and an entry in the table syscalls[] in kernel/syscall.c. A new kernel source file must also be added to the OBJS list of the Makefile, and new user programs to UPROGS.


## 3 DESCRIPTION OF EXERCISES


The work was done in the ~/xv6-riscv tree on the Ubuntu 24.04 virtual machine, the same tree as in the previous labs (with trace from Lab 10, which keeps number 23). The changes of the earlier labs had never been committed, so before starting they were committed in one commit, to keep the Lab 13 changes separate:

```bash
git add -A && git commit -q -m "Labs 2-10: user programs (find, mystat, run, pingpong, primes) and the trace system call"
git log --oneline -2; git status --short | wc -l
```

<p align="center"><img src="shots/f0_1.png" alt="Figure 0.1"></p>

<p align="center"><i>Figure 0.1 – The work of the previous labs committed before Lab 13</i></p>

As the lab sheet says, our kernel sleeps in two steps (sleep_prepare, then sleep) and not with sleep(chan, lock) as in the xv6 book, so the code was written for this version. The edits were made with short commands (echo, printf and sed) that first check with grep that the line is not already there.

### 3.1 Part 1 — The Numbers and the User Side

1.1–1.3 and 1.6: the numbers 24, 25 and 26 were added at the end of kernel/syscall.h, the three declarations after int trace(int); in user/user.h, the three entries at the end of user/usys.pl, and $U/_semtest\ and $U/_mix\ after $U/_zombie\ in UPROGS:

```bash
grep -q SYS_sem_init kernel/syscall.h || printf '#define SYS_sem_init 24\n#define SYS_sem_down 25\n#define SYS_sem_up   26\n' >> kernel/syscall.h
grep -q 'int sem_init(int, int);' user/user.h || sed -i 's|^int trace(int);|int trace(int);\nint sem_init(int, int);\nint sem_down(int);\nint sem_up(int);|' user/user.h
grep -q 'entry("sem_init")' user/usys.pl || printf 'entry("sem_init");\nentry("sem_down");\nentry("sem_up");\n' >> user/usys.pl
grep -q '_semtest\\' Makefile || sed -i "/^\t\$U\/_zombie\\\\\$/a\\\\t\$U/_semtest\\\\\n\t\$U/_mix\\\\" Makefile
```

1.4: user/semtest.c has two tests. In the first one semaphore 0 starts at 0, so the child must wait in sem_down until the parent, after pause(10), calls sem_up. In the second one semaphores 1 and 2 pass the turn between ping (the parent) and pong (the child):

```bash
// semtest.c: two tests for the kernel semaphores (Lab 12).
#include "kernel/types.h"
#include "user/user.h"

int
main(void)
{
  // Test 1: order. Semaphore 0 starts at 0, so the child must wait.
  sem_init(0, 0);
  if (fork() == 0) {
    sem_down(0);
    printf("child: I ran after the parent\n");
    exit(0);
  }
  pause(10);
  printf("parent: done, I let the child go\n");
  sem_up(0);
  wait(0);

  // Test 2: ping-pong. Semaphore 1 = ping's turn, semaphore 2 = pong's turn.
  sem_init(1, 1);
  sem_init(2, 0);
  if (fork() == 0) {
    for (int i = 1; i <= 3; i++) {
      sem_down(2);
      printf("  pong %d\n", i);
      sem_up(1);
    }
    exit(0);
  }
  for (int i = 1; i <= 3; i++) {
    sem_down(1);
    printf("ping %d\n", i);
    sem_up(2);
  }
  wait(0);
  printf("semtest: OK\n");
  exit(0);
}
```

1.5: user/mix.c starts two processes that print five lines each, one letter per write() system call; with an argument, semaphore 3 (started at 1) is used as a lock around each line:

```bash
// mix.c: two processes print five lines each, one letter per write().
//   mix        no lock: the letters of the two processes can mix
//   mix lock   semaphore 3 used as a lock: every line stays whole
#include "kernel/types.h"
#include "user/user.h"

void
lines(char *s, int uselock)
{
  for (int k = 0; k < 5; k++) {
    if (uselock)
      sem_down(3);
    for (char *p = s; *p; p++)
      write(1, p, 1);
    if (uselock)
      sem_up(3);
  }
}

int
main(int argc, char *argv[])
{
  int uselock = (argc > 1);
  sem_init(3, 1);
  if (fork() == 0) {
    lines("bbbbbbbbbbbbbbbbbbbbbbbbbbbbbb\n", uselock);
    exit(0);
  }
  lines("AAAAAAAAAAAAAAAAAAAAAAAAAAAAAA\n", uselock);
  wait(0);
  exit(0);
}
```

<p align="center"><img src="shots/f1_1.png" alt="Figure 1.1"></p>

<p align="center"><i>Figure 1.1 – The numbers, declarations, stubs, UPROGS lines and the two new programs</i></p>

Check 1: the kernel does not know the new numbers yet:

```bash
make qemu
$ semtest
```

<p align="center"><img src="shots/f1_2.png" alt="Figure 1.2"></p>

<p align="center"><i>Figure 1.2 – Check 1: the calls reach the kernel, which does not know them yet</i></p>

The first lines are exactly the ones from the lab sheet: "3 semtest: unknown sys call 24" and "4 semtest: unknown sys call 25", then "child: I ran after the parent" BEFORE "parent: done, I let the child go". The calls reach the kernel through ecall with the right numbers, but they return -1 and do nothing, so the child does not wait. After that ping and pong are mixed with the error lines and with each other (lines like "iponngg 21"), because nothing makes them take turns.

### 3.2 Part 2 — The Kernel Side

2.1: the new file kernel/sem.c holds a table of 8 semaphores shared by all processes, each one a spinlock plus a value. sem_down takes the spinlock and, while the value is 0, records the address of the semaphore with sleep_prepare, releases the spinlock, sleeps, and takes the spinlock again (returning -1 if the process was killed); then it decreases the value. sem_up increases the value and wakes up everyone who sleeps on that address:

```bash
// sem.c: counting semaphores inside the xv6 kernel (Lab 12).
// A small table of NSEM semaphores, shared by every process.
// Each one is a number plus a spinlock that protects the number.

#include "types.h"
#include "riscv.h"
#include "defs.h"
#include "param.h"
#include "spinlock.h"
#include "proc.h"

#define NSEM 8

struct sem {
  struct spinlock lock;   // a zeroed spinlock is a free spinlock
  int value;              // how many may still pass
};

static struct sem sems[NSEM];

// sem_init(id, value): give semaphore id its start value.
uint64
sys_sem_init(void)
{
  int id, value;
  argint(0, &id);
  argint(1, &value);
  if (id < 0 || id >= NSEM || value < 0)
    return -1;
  acquire(&sems[id].lock);
  sems[id].value = value;
  release(&sems[id].lock);
  return 0;
}

// sem_down(id): take one unit; if there is none, sleep until there is.
uint64
sys_sem_down(void)
{
  int id;
  argint(0, &id);
  if (id < 0 || id >= NSEM)
    return -1;
  struct sem *s = &sems[id];

  acquire(&s->lock);
  while (s->value == 0) {
    sleep_prepare(s);       // I will sleep on the address of s
    release(&s->lock);      // never sleep holding a spinlock
    sleep();                // returns at once if sem_up came in between
    acquire(&s->lock);
    if (killed(myproc())) { // kill must still work on a waiting process
      release(&s->lock);
      return -1;
    }
  }
  s->value--;
  release(&s->lock);
  return 0;
}

// sem_up(id): give one unit back and wake whoever sleeps on s.
uint64
sys_sem_up(void)
{
  int id;
  argint(0, &id);
  if (id < 0 || id >= NSEM)
    return -1;
  struct sem *s = &sems[id];

  acquire(&s->lock);
  s->value++;
  wakeup(s);
  release(&s->lock);
  return 0;
}
```

2.2 and 2.3: $K/sem.o was added to OBJS after $K/sysproc.o, and the three handlers were declared and put at places 24–26 of the system call table:

```bash
grep -q 'sem.o' Makefile || sed -i 's|^  \$K/sysproc.o \\$|&\n  $K/sem.o \\|' Makefile
grep -q 'sys_sem_init' kernel/syscall.c || sed -i -e 's|^extern uint64 sys_trace(void);|&\nextern uint64 sys_sem_init(void);\nextern uint64 sys_sem_down(void);\nextern uint64 sys_sem_up(void);|' -e 's|^\(\s*\)\[SYS_trace\]\(\s*\)= sys_trace,|&\n\1[SYS_sem_init] = sys_sem_init,\n\1[SYS_sem_down] = sys_sem_down,\n\1[SYS_sem_up]   = sys_sem_up,|' kernel/syscall.c
wc -c kernel/sem.c; grep -n 'sysproc.o\|sem.o' Makefile; git --no-pager diff kernel/syscall.c
```

<p align="center"><img src="shots/f2_1.png" alt="Figure 2.1"></p>

<p align="center"><i>Figure 2.1 – sem.o in OBJS and the three new entries in kernel/syscall.c</i></p>

Check 2:

```bash
make qemu
$ semtest
```

<p align="center"><img src="shots/f2_2.png" alt="Figure 2.2"></p>

<p align="center"><i>Figure 2.2 – Check 2: semtest prints semtest: OK</i></p>

The output is now exactly the expected one. The parent waits 10 ticks before it lets the child go, yet the child prints second: it was asleep in sem_down on semaphore 0 and was woken by the parent's sem_up. Then ping and pong alternate strictly, three times each, and semtest: OK is printed.

### 3.3 Part 3 — A Semaphore as a Lock: mix

make qemu starts xv6 with 3 CPUs (-smp 3), so the two processes of mix really run at the same time. mix was run twice without the lock and once with it:

```bash
$ mix
$ mix
```

<p align="center"><img src="shots/f3_1.png" alt="Figure 3.1"></p>

<p align="center"><i>Figure 3.1 – mix without the lock, two runs</i></p>

Without the lock the letters of the two processes were mixed, and differently in the two runs: lines like "AAAbAAbbbbbbbbbbbbbbbAbAbbbAbAbAAAAAAAbAbAbAAbAbAbAbb" and pieces of lines broken by the other process's newline.

```bash
$ mix lock
```

<p align="center"><img src="shots/f3_2.png" alt="Figure 3.2"></p>

<p align="center"><i>Figure 3.2 – mix lock: every line stays whole</i></p>

With the lock every line was whole: five lines of A, then five lines of b. Finally Lab 13 was committed in the xv6 tree, as the lab sheet asks:

```bash
git add -A && git commit -q -m "Lab 13: kernel semaphores (sem_init, sem_down, sem_up), semtest and mix"
git log --oneline -3; git show --stat HEAD | tail -9
```

<p align="center"><img src="shots/f3_3.png" alt="Figure 3.3"></p>

<p align="center"><i>Figure 3.3 – The Lab 13 commit in the xv6 tree: 8 files, 166 lines</i></p>

**Answers to the questions:**

1. Because mix writes each letter with its own write() system call: one line of 30 letters and a newline costs 31 system calls. Between any two of them the other process, which runs at the same time on another CPU (or gets the CPU after a timer interrupt), can make its own write calls, so its letters land between ours on the console.

2. The line "if (uselock) sem_down(3);" before the inner for loop that writes the letters, and the line "if (uselock) sem_up(3);" after it. Semaphore 3 starts at 1, so between these two lines only one process can be inside, and all 31 writes of one line happen without the other process writing in between.

3. Because sem_up calls wakeup(s), which wakes up every process sleeping on the address s, but it adds only 1 to the value. The first woken process to take the spinlock decrements the value back to 0, and the others find 0 again. Also, between the wakeup and the moment the woken process takes the spinlock again, another process that was not sleeping can call sem_down and take the unit first. With while the process checks again and goes back to sleep; with if it would decrement the value to -1.

4. It would sleep forever and block the whole system. sem_up must take the same spinlock to increase the value and call wakeup, so it would spin in acquire() forever, waiting for a lock held by a process that is asleep and that only sem_up could wake up: a deadlock. A spinlock also disables interrupts on its CPU. That is why xv6 does not allow it at all: sched() checks that the process holds no other spinlock and panics with "sched locks". The two-step sleep (sleep_prepare before release, sleep after) lets sem_down release the lock without losing a wakeup that comes in between.


## CONCLUSION


In this laboratory work semaphores were built inside the xv6 kernel as the system calls 24, 25 and 26. Check 1 showed that the numbers reach the kernel through ecall even before the handlers exist ("unknown sys call 24"), and that without real semaphores the child ran before the parent and ping and pong were mixed.

kernel/sem.c showed that a semaphore is very small: a value, a spinlock that protects it, and the kernel's sleep and wakeup. With it semtest printed the child after the parent, although the parent waited 10 ticks, because the child really slept in sem_down and used no CPU, and ping and pong alternated strictly.

The mix program on 3 CPUs showed why a lock is needed when one line costs 31 write system calls: without it the letters of the two processes were mixed, with semaphore 3 started at 1 every line stayed whole. Two details of sem_down are essential: the while loop, because a wakeup does not guarantee a free unit, and releasing the spinlock before sleeping, with sleep_prepare preventing a lost wakeup. The work was committed in the xv6 tree.

## REFERENCES


1. Cox, R., Kaashoek, F., Morris, R. xv6: a simple, Unix-like teaching operating system (RISC-V version), chapters 4 (traps and system calls), 6 (locking) and 7 (scheduling: sleep and wakeup). MIT. Available at: https://pdos.csail.mit.edu/6.1810/

2. Silberschatz, A., Galvin, P. B., Gagne, G. Operating System Concepts. 10th ed. Wiley, 2018. Chapter 6.6 (semaphores).

3. Arpaci-Dusseau, R. H., Arpaci-Dusseau, A. C. Operating Systems: Three Easy Pieces. Chapter 31 (semaphores). Available at: https://pages.cs.wisc.edu/~remzi/OSTEP/

4. The xv6-riscv source code: kernel/proc.c (sleep_prepare, sleep, wakeup, sched), kernel/spinlock.c. Available at: https://github.com/mit-pdos/xv6-riscv
