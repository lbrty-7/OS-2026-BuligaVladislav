# Report on laboratory work no. 17

**Course:** Operating Systems  
**Topic:** Threads Share Memory, and Race  
**Done by:** st. gr. FAF-243, Buliga Vladislav  
**Checked by:** Reițman Patricia, asist. univ.  
Chișinău, 2026

---

## 1 AIM OF THE WORK


### 1.1 Purpose of the laboratory work

The lecture said that threads share memory, which is their power and also their danger. The purpose of this laboratory work is to see both sides on a real Linux system: two threads of one process see the same variable instantly, and when they both change it without any protection, updates are lost. The experiment is then repeated with four threads, and a way to make counter++ safe is proposed.

### 1.2 Problem statement

The following tasks are required to be completed:

- write fire.c, where two threads add 1 to the same counter one million times each without a lock, and run it several times;
- explain why the second thread can see a non-zero counter, and why the final counter is less than 2 000 000 and different at each run;
- add two more threads (four in total), observe the loss, and propose one idea that stops the lost updates.

## 2 THEORETICAL BACKGROUND


### 2.1 Processes and Threads

A process has its own address space: after fork the child gets a copy of the parent's memory, and a change made by one is not seen by the other. A thread is a separate flow of execution inside a process. All the threads of one process share the same address space: the code, the global variables and the heap; each thread has only its own registers and its own stack. So when one thread writes a global variable, the other threads see the new value at once, without any copying or communication. Threads are created with pthread_create and waited for with pthread_join.

### 2.2 Lost Updates

The statement counter++ is compiled (without optimisation) into three machine steps: load counter from memory into a register, add 1 to the register, and store the register back to memory. If two threads execute these steps at the same time on two CPUs, or one is interrupted between the steps, both can load the same old value and both store the same new value; one of the two additions is lost. Such a bug, where the result depends on the timing of the threads, is called a race condition, and the code that touches the shared data is a critical section.

### 2.3 Mutual Exclusion

A race is removed by mutual exclusion: making sure that only one thread at a time can be inside the critical section. This is done with a lock (a mutex, or a semaphore that starts at 1) around counter++, or, for a single variable, with an atomic instruction that does load, add and store as one indivisible step.


## 3 DESCRIPTION OF EXERCISES


The work was done in bash on the Ubuntu 24.04 ARM64 virtual machine in Parallels, which has 2 CPUs, in the folder ~/os-lab17. The programs were compiled with gcc -Wall -Wextra -pthread, as the lab sheet says, without warnings.

```bash
mkdir -p ~/os-lab17 && cd ~/os-lab17
```

### 3.1 Part 1 — Shared and Racing

fire.c creates two threads. Each one first prints the value of counter that it sees when it starts, then executes counter++ one million times with no lock. At the end the main thread prints the expected and the real value:

```bash
/* fire.c - two threads of one process share the same memory.
 * Both add to the same counter, a million times each, WITHOUT a lock.
 * Build: gcc -Wall -Wextra -pthread -o fire fire.c   Run: ./fire
 */
#include <stdio.h>
#include <pthread.h>

#define N 1000000
long counter = 0;               /* one variable, shared by both threads */

void *work(void *arg) {
    long id = (long)arg;
    printf("thread %ld sees counter = %ld\n", id, counter);
    for (int i = 0; i < N; i++)
        counter++;              /* NOT atomic: read, add, write */
    return NULL;
}

int main(void) {
    pthread_t a, b;
    pthread_create(&a, NULL, work, (void *)1);
    pthread_create(&b, NULL, work, (void *)2);
    pthread_join(a, NULL);
    pthread_join(b, NULL);
    printf("expected: %d\n", 2 * N);
    printf("counter: %ld    (lost updates: the race)\n", counter);
    return 0;
}
```

```bash
gcc -Wall -Wextra -pthread -o fire fire.c
./fire
./fire
./fire
```

<p align="center"><img src="shots/f1_1.png" alt="Figure 1.1"></p>

<p align="center"><i>Figure 1.1 – fire.c, the first three runs</i></p>

In the first and third run thread 2 saw counter = 1000000 and the final counter was 2000000: thread 1 had already finished its whole loop before thread 2 started, so the two loops did not overlap. In the second run both threads started at 0, ran at the same time on the two CPUs, and the final counter was only 1483041. To see more cases, fire was run five more times in a loop:

```bash
gcc -Wall -Wextra -pthread -o fire fire.c
for i in 1 2 3 4 5; do ./fire; done
```

<p align="center"><img src="shots/f1_2.png" alt="Figure 1.2"></p>

<p align="center"><i>Figure 1.2 – fire.c, five more runs</i></p>

The first run lost 510166 updates (counter: 1489834). In the second run thread 2 started in the middle of thread 1's loop and saw counter = 465744, and in the last two runs it saw 1000000. The other runs happened to end at 2000000. Over the 8 runs the result was wrong twice (1483041 and 1489834) and 2000000 six times: it was correct only when the threads did not overlap enough to collide.

**Observe 1**

Thread 2 printed counter = 465744 and counter = 1000000 at its start, although it had not added anything yet. These are the additions made by thread 1. This proves that the two threads share the same memory: counter is one variable at one address in the common address space of the process, so a value written by thread 1 is visible to thread 2 immediately, without being copied or sent. (Two processes created with fork would each have their own copy and thread 2 would always see 0.)

**Observe 2**

Because counter++ is three steps: load counter into a register, add 1, store it back. When the two threads run at the same time, thread 1 can load a value, say 500, and before it stores 501 thread 2 also loads 500, adds 1 and stores 501; then thread 1 stores its 501 too. Two increments were done but the counter grew by one: an update is lost. This happens many thousands of times, so the final counter is less than 2000000. How many updates are lost depends on how the threads are scheduled on the CPUs (when each one starts and when they are interrupted), which is different at every run, so the result is different too; when the threads do not overlap at all, nothing is lost.

### 3.2 Part 2 — Make It Worse, Then Think

fire4.c is the same program with four threads, created and joined in a loop; the expected result is 4 000 000:

```bash
/* fire4.c - Part 2: the same race with FOUR threads.
 * Build: gcc -Wall -Wextra -pthread -o fire4 fire4.c   Run: ./fire4
 */
#include <stdio.h>
#include <pthread.h>

#define N 1000000
#define T 4
long counter = 0;               /* one variable, shared by all threads */

void *work(void *arg) {
    long id = (long)arg;
    printf("thread %ld sees counter = %ld\n", id, counter);
    for (int i = 0; i < N; i++)
        counter++;              /* NOT atomic: read, add, write */
    return NULL;
}

int main(void) {
    pthread_t t[T];
    for (long i = 0; i < T; i++)
        pthread_create(&t[i], NULL, work, (void *)(i + 1));
    for (int i = 0; i < T; i++)
        pthread_join(t[i], NULL);
    printf("expected: %d\n", T * N);
    printf("counter: %ld    (lost updates: the race)\n", counter);
    return 0;
}
```

```bash
gcc -Wall -Wextra -pthread -o fire4 fire4.c && echo "fire4 compiled"
for i in 1 2 3; do ./fire4; done
```

<p align="center"><img src="shots/f2_1.png" alt="Figure 2.1"></p>

<p align="center"><i>Figure 2.1 – fire4.c: four threads, three runs</i></p>

Yes, the loss gets bigger. The first run gave 2055214 and the second 2560155 out of 4000000, so 1944786 and 1439845 updates were lost, much more than the about 510000 lost by two threads. The threads saw counters like 16754, 536794 and 918620 at their start, so they were running at the same time and competing for the same variable. With more threads than CPUs (4 threads on 2 CPUs) there are also more interruptions in the middle of counter++. In the third run no update was lost (4000000); the threads saw 0, 819990, 1819990 and 2819990, so they ran mostly one after another.

On paper, the fix is to make counter++ a critical section protected by a lock:

```bash
pthread_mutex_t lock = PTHREAD_MUTEX_INITIALIZER;
...
    for (int i = 0; i < N; i++) {
        pthread_mutex_lock(&lock);     /* only one thread at a time */
        counter++;
        pthread_mutex_unlock(&lock);
    }
```

Another way, for a single counter, is to declare it atomic_long and use atomic_fetch_add(&counter, 1), which the CPU executes as one indivisible instruction.

**Observe 3**

Mutual exclusion: let only one thread at a time execute counter++ (the read, add and write together), for example by protecting it with a lock (mutex), so no other thread can cut in between the three steps.


## CONCLUSION


This laboratory work showed both sides of shared memory. Thread 2 saw values such as 465744 and 1000000 at its start, written by thread 1, which proves that the threads of a process work on the same variable in the same address space, with no copying. The same sharing causes lost updates: when the two threads overlapped on the two CPUs, the counter ended at 1483041 or 1489834 instead of 2000000, because counter++ is load, add and store, and one thread can overwrite the result of the other.

The result changed from run to run, and in several runs it was even correct, but only because the threads happened not to overlap. With four threads the loss became much bigger, up to 1944786 lost updates out of 4000000. The single idea that stops the lost updates is mutual exclusion: a lock around counter++ (or an atomic increment), so that only one thread at a time can do the three steps.

## REFERENCES


1. Silberschatz, A., Galvin, P. B., Gagne, G. Operating System Concepts. 10th ed. Wiley, 2018. Chapter 4 (threads) and Chapter 6.1 (the critical-section problem).

2. Arpaci-Dusseau, R. H., Arpaci-Dusseau, A. C. Operating Systems: Three Easy Pieces. Chapters 26 (concurrency: an introduction) and 27 (thread API). Available at: https://pages.cs.wisc.edu/~remzi/OSTEP/

3. The Linux man-pages project: pthread_create(3), pthread_join(3), pthreads(7). Available at: https://man7.org/linux/man-pages/
