# Report on laboratory work no. 18

**Course:** Operating Systems  
**Topic:** A User-Level Thread Switch  
**Done by:** st. gr. FAF-243, Buliga Vladislav  
**Checked by:** Reițman Patricia, asist. univ.  
Chișinău, 2026

---

## 1 AIM OF THE WORK


### 1.1 Purpose of the laboratory work

The purpose of this laboratory work is to build a tiny thread library entirely in user space, in an xv6 user program, without any change to the kernel. Threads are created and switched by saving and restoring registers, exactly as the kernel function swtch does when it switches between processes, but in our own code. Three threads then take turns, each one counting from 0 to 99.

### 1.2 Problem statement

The following tasks are required to be completed:

- in user/uthread.c, define struct context with the callee-saved registers (ra, sp, s0..s11), set ra and sp in thread_create, and call thread_switch in thread_schedule; write thread_b and thread_c;
- write user/uthread_switch.S with thread_switch, which saves the registers of the current thread and loads those of the next one, shaped like the kernel swtch;
- add _uthread to UPROGS and a special Makefile rule that links uthread.o with uthread_switch.o, then run uthread and explain what thread_switch saves and why ra makes the switch work.

## 2 THEORETICAL BACKGROUND


### 2.1 User-Level Threads

A user-level thread is a flow of execution managed by a library inside one process; the kernel knows nothing about it and sees only one process. Each thread needs its own stack (for its local variables and return addresses) and a place where its registers are saved while it is not running. The switch between threads is cooperative: a thread runs until it calls thread_yield, and then the library's scheduler picks the next runnable thread in round-robin order.

### 2.2 Caller-Saved and Callee-Saved Registers

The RISC-V calling convention divides the registers into two groups. Caller-saved registers (the temporaries t0–t6 and the argument registers a0–a7) may be changed by any called function, so a caller that needs them saves them on its own stack before the call. Callee-saved registers (s0–s11, plus sp) must have the same value after a function returns, so a function that uses them must restore them. ra holds the return address, where ret jumps.

### 2.3 The Context Switch

Because thread_switch is called like a normal C function, the compiler has already saved every caller-saved register that the thread still needs on the thread's own stack. So the switch needs to save only the callee-saved registers, sp and ra, 14 registers of 8 bytes, which is exactly what the xv6 kernel swtch saves in struct context. thread_switch(old, new) stores these registers of the current thread into *old (a0), loads the registers of the next thread from *new (a1), and executes ret. Since ra and sp now belong to the other thread, ret continues in the other thread, on its own stack, at the point where it last called thread_switch.

### 2.4 Starting a New Thread

A new thread has never called thread_switch, so its context is prepared by hand in thread_create: ra is set to the address of the thread function, and sp to the top of the thread's own stack (the end of the stack array, because the RISC-V stack grows down; the array is 16-byte aligned, as the ABI requires). The first switch to it then loads this sp and "returns" into the beginning of the function.


## 3 DESCRIPTION OF EXERCISES


The work was done in the ~/xv6-riscv tree on the Ubuntu 24.04 virtual machine, after the commit of Lab 13. No kernel file was changed.

### 3.1 Part 1 — The Switch

1.1: user/uthread.c was created from the skeleton of the lab sheet and the three TODO places were filled. struct context got the 14 fields ra, sp, s0..s11 (each uint64), in the order used by the assembly offsets 0, 8, ..., 104. thread_create sets t->ctx.ra = (uint64)func and t->ctx.sp = (uint64)(t->stack + STACK_SIZE). In thread_schedule, the next thread is marked RUNNING, the old thread is remembered, the next one becomes current_thread, and thread_switch(&old->ctx, &next_thread->ctx) is called. thread_b and thread_c are copies of thread_a with a changed to b (resp. c), each waiting for the other two started flags. The complete file:

```c
#include "kernel/types.h"
#include "user/user.h"

/* Possible states of a thread: */
#define FREE        0x0
#define RUNNING     0x1
#define RUNNABLE    0x2

#define STACK_SIZE  8192
#define MAX_THREAD  4

/* the registers a thread must keep across a switch (callee-saved) */
struct context {
  uint64 ra;      /* return address: where the thread continues */
  uint64 sp;      /* stack pointer: the thread's own stack */
  uint64 s0;      /* s0..s11: callee-saved registers */
  uint64 s1;
  uint64 s2;
  uint64 s3;
  uint64 s4;
  uint64 s5;
  uint64 s6;
  uint64 s7;
  uint64 s8;
  uint64 s9;
  uint64 s10;
  uint64 s11;
};

struct thread {
  struct context ctx;                                        /* saved registers */
  char       stack[STACK_SIZE] __attribute__((aligned(16))); /* the thread's own stack */
  int        state;                                          /* FREE, RUNNING, RUNNABLE */
};
struct thread all_thread[MAX_THREAD];
struct thread *current_thread;
extern void thread_switch(struct context *old, struct context *new);

void
thread_init(void)
{
  /* main() is thread 0: it will run first */
  current_thread = &all_thread[0];
  current_thread->state = RUNNING;
}

void
thread_schedule(void)
{
  struct thread *t, *next_thread;

  /* find another runnable thread, round robin */
  next_thread = 0;
  t = current_thread + 1;
  for(int i = 0; i < MAX_THREAD; i++){
    if(t >= all_thread + MAX_THREAD)
      t = all_thread;
    if(t->state == RUNNABLE) {
      next_thread = t;
      break;
    }
    t = t + 1;
  }

  if (next_thread == 0) {
    printf("thread_schedule: no runnable threads\n");
    exit(-1);
  }

  if (current_thread != next_thread) {         /* switch threads? */
    next_thread->state = RUNNING;
    struct thread *old = current_thread;
    current_thread = next_thread;
    thread_switch(&old->ctx, &next_thread->ctx);
  }
}

void
thread_create(void (*func)())
{
  struct thread *t;

  for (t = all_thread; t < all_thread + MAX_THREAD; t++) {
    if (t->state == FREE) break;
  }
  t->state = RUNNABLE;
  t->ctx.ra = (uint64)func;                    /* the first switch "returns" into func */
  t->ctx.sp = (uint64)(t->stack + STACK_SIZE); /* stacks grow down: start at the top */
}

void
thread_yield(void)
{
  current_thread->state = RUNNABLE;
  thread_schedule();
}

volatile int a_started, b_started, c_started;
volatile int a_n, b_n, c_n;

void
thread_a(void)
{
  int i;
  printf("thread_a started\n");
  a_started = 1;
  while(b_started == 0 || c_started == 0)
    thread_yield();

  for (i = 0; i < 100; i++) {
    printf("thread_a %d\n", i);
    a_n += 1;
    thread_yield();
  }
  printf("thread_a: exit after %d\n", a_n);

  current_thread->state = FREE;
  thread_schedule();
}

void
thread_b(void)
{
  int i;
  printf("thread_b started\n");
  b_started = 1;
  while(a_started == 0 || c_started == 0)
    thread_yield();

  for (i = 0; i < 100; i++) {
    printf("thread_b %d\n", i);
    b_n += 1;
    thread_yield();
  }
  printf("thread_b: exit after %d\n", b_n);

  current_thread->state = FREE;
  thread_schedule();
}

void
thread_c(void)
{
  int i;
  printf("thread_c started\n");
  c_started = 1;
  while(a_started == 0 || b_started == 0)
    thread_yield();

  for (i = 0; i < 100; i++) {
    printf("thread_c %d\n", i);
    c_n += 1;
    thread_yield();
  }
  printf("thread_c: exit after %d\n", c_n);

  current_thread->state = FREE;
  thread_schedule();
}

int
main(int argc, char *argv[])
{
  a_started = b_started = c_started = 0;
  a_n = b_n = c_n = 0;
  thread_init();
  thread_create(thread_a);
  thread_create(thread_b);
  thread_create(thread_c);
  current_thread->state = FREE;      /* main is done: only a, b, c remain */
  thread_schedule();
  exit(0);
}
```

1.2: user/uthread_switch.S implements thread_switch with 14 sd instructions that save ra, sp and s0..s11 at offsets 0 to 104 from a0, then 14 ld instructions that load them from a1, and ret:

```bash
        .text

        /*
         * void thread_switch(struct context *old, struct context *new);
         * Save the callee-saved registers of the current thread in *old (a0),
         * load those of the next thread from *new (a1), then return into it.
         */

        .globl thread_switch
thread_switch:
        sd ra, 0(a0)        # save current thread registers
        sd sp, 8(a0)
        sd s0, 16(a0)
        sd s1, 24(a0)
        sd s2, 32(a0)
        sd s3, 40(a0)
        sd s4, 48(a0)
        sd s5, 56(a0)
        sd s6, 64(a0)
        sd s7, 72(a0)
        sd s8, 80(a0)
        sd s9, 88(a0)
        sd s10, 96(a0)
        sd s11, 104(a0)

        ld ra, 0(a1)        # load next thread registers
        ld sp, 8(a1)
        ld s0, 16(a1)
        ld s1, 24(a1)
        ld s2, 32(a1)
        ld s3, 40(a1)
        ld s4, 48(a1)
        ld s5, 56(a1)
        ld s6, 64(a1)
        ld s7, 72(a1)
        ld s8, 80(a1)
        ld s9, 88(a1)
        ld s10, 96(a1)
        ld s11, 104(a1)

        ret                 # return into the next thread (jump to its ra)
```

1.3: $U/_uthread\ was added to UPROGS after $U/_zombie\, and the rule from the lab sheet was appended to the end of the Makefile. It is needed because the default rule would link only uthread.o, without the assembly file. The rule was written with printf so that its two command lines start with a real TAB:

```bash
grep -q '_uthread\\' Makefile || sed -i "/^\t\$U\/_zombie\\\\\$/a\\\\t\$U/_uthread\\\\" Makefile
grep -q '^\$U/_uthread:' Makefile || printf '\n$U/_uthread: $U/uthread.o $U/uthread_switch.o $(ULIB) $U/user.ld\n\t$(LD) $(LDFLAGS) -T $U/user.ld -o $U/_uthread $U/uthread.o $U/uthread_switch.o $(ULIB)\n\t$(OBJDUMP) -S $U/_uthread > $U/uthread.asm\n' >> Makefile
wc -c user/uthread.c user/uthread_switch.S; grep -n '_zombie\|_uthread' Makefile; tail -3 Makefile | cat -A | cut -c1-90
```

<p align="center"><img src="shots/f1_1.png" alt="Figure 1.1"></p>

<p align="center"><i>Figure 1.1 – The two new files, the UPROGS line and the new Makefile rule (^I = TAB)</i></p>

### 3.2 Part 2 — Run It

```bash
make qemu
```

<p align="center"><img src="shots/f2_1.png" alt="Figure 2.1"></p>

<p align="center"><i>Figure 2.1 – The build: uthread.c and uthread_switch.S compiled and linked together</i></p>

The build shows uthread.c compiled with the usual xv6 flags (including -Werror, so there was not a single warning), uthread_switch.S assembled separately, and the new rule linking user/_uthread from uthread.o, uthread_switch.o and the user library. Then uthread was run in the xv6 shell:

```bash
$ uthread
```

<p align="center"><img src="shots/f2_2.png" alt="Figure 2.2"></p>

<p align="center"><i>Figure 2.2 – uthread: the beginning of the output</i></p>

<p align="center"><img src="shots/f2_3.png" alt="Figure 2.3"></p>

<p align="center"><i>Figure 2.3 – uthread: the end of the output</i></p>

The output is exactly the one from the lab sheet. Each thread printed "started" when it first ran, then they took turns in the fixed order c, a, b: thread_c 0, thread_a 0, thread_b 0, thread_c 1, and so on up to thread_b 99. Each thread then printed "exit after 100", and when no runnable thread was left the scheduler printed "thread_schedule: no runnable threads" and the program exited. The order starts with c because main runs as thread 0: after the three threads started and a and b yielded while waiting for the others, c was the first to find all three flags set. Finally Lab 18 was committed in the xv6 tree:

```bash
git add -A && git commit -q -m "Lab 18: user-level threads (uthread.c, uthread_switch.S)"
git log --oneline -4; git show --stat HEAD | tail -4
```

<p align="center"><img src="shots/f2_4.png" alt="Figure 2.4"></p>

<p align="center"><i>Figure 2.4 – The Lab 18 commit in the xv6 tree</i></p>

**Answers to the questions:**

1. thread_switch saves exactly the callee-saved registers of the current thread, ra, sp and s0..s11 (14 registers, 112 bytes), into the struct context pointed to by a0 (old), and loads the same 14 registers of the next thread from the struct context pointed to by a1 (new). The caller-saved registers are not saved, because thread_switch is called like a normal function, so the C compiler has already saved on the thread's stack any of them that the thread still needs.

2. ra is the return address, and thread_switch ends with ret, which jumps to the address in ra. After the loads, ra holds the value saved for the other thread: for a thread that ran before, it is the instruction after its own call to thread_switch inside thread_schedule, so ret makes that thread continue where it stopped (and the loaded sp gives it back its own stack); for a new thread, thread_create set ra to the thread function, so the first ret starts the function. Changing ra (together with sp) is what makes the CPU continue in another thread.


## CONCLUSION


This laboratory work showed that a thread switch needs no magic and no kernel help: it is only saving and loading registers. A thread is a stack plus a saved context, and struct context needs just the 14 callee-saved registers ra, sp and s0..s11, because the compiler already saves the caller-saved ones around the call to thread_switch.

Two values make everything work. In thread_create, ra = the thread function and sp = the top of its own stack prepare a thread that has never run, so the first ret jumps into its function. In thread_switch, loading another thread's ra and sp and executing ret continues that thread exactly where it last called thread_switch.

With the extra Makefile rule that links the assembly file, uthread ran exactly as in the lab sheet: three threads took turns 100 times each, in the order c, a, b, and the program ended with "thread_schedule: no runnable threads". This is the same mechanism the xv6 kernel uses in swtch to switch between processes, only here it is cooperative and entirely in user space. The work was committed in the xv6 tree.

## REFERENCES


1. Cox, R., Kaashoek, F., Morris, R. xv6: a simple, Unix-like teaching operating system (RISC-V version), chapter 7 "Scheduling" (context switching, swtch). MIT. Available at: https://pdos.csail.mit.edu/6.1810/

2. MIT 6.1810 Operating System Engineering, Lab "Multithreading" (Uthread: switching between threads). Available at: https://pdos.csail.mit.edu/6.1810/

3. RISC-V International. RISC-V ABIs Specification (calling convention, caller-saved and callee-saved registers). Available at: https://github.com/riscv-non-isa/riscv-elf-psabi-doc

4. Silberschatz, A., Galvin, P. B., Gagne, G. Operating System Concepts. 10th ed. Wiley, 2018. Chapter 4 (threads: user and kernel threads, many-to-one model).
