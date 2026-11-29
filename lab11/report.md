# Report on laboratory work no. 11

**Course:** Operating Systems  
**Topic:** The Race and the Semaphore  
**Done by:** st. gr. FAF-243, Buliga Vladislav  
**Checked by:** Reițman Patricia, asist. univ.  
Chișinău, 2026

---

## 1 AIM OF THE WORK


### 1.1 Purpose of the laboratory work

The purpose of this laboratory work is to see a race condition happen on a real Linux system and to fix it. Two threads that change the same variable at the same time lose work. The race is first made visible, then removed with a mutex and with a semaphore, and the same semaphore is used in three different roles: as a lock (start value 1), as a signal between two threads (start value 0) and as a counter of free places (start value 3).

### 1.2 Problem statement

The following tasks are required to be completed:

- run race.c, where two threads add 1 to the same counter one million times each, and explain why the result is wrong;
- protect the counter with a mutex (mutex.c) and with a semaphore that starts at 1 (sem.c), try a start value of 2 and compare the running times;
- use a semaphore that starts at 0 to make thread B read a message only after thread A has written it (order.c);
- use a semaphore that starts at 3 as a counter for a parking lot with 3 places and 6 cars (parking.c), then try 1 place;
- optional: replace the lock with one atomic instruction (atomic.c).

## 2 THEORETICAL BACKGROUND


### 2.1 Threads and Shared Data

A thread is a sequence of execution inside a process. All the threads of a process share the same address space, so a global variable such as counter is the same memory cell for every thread. On a machine with several CPUs the threads really run at the same time; on one CPU the scheduler switches between them at any moment, even in the middle of a C statement.

### 2.2 The Race Condition

The statement counter++ is not one machine operation. Without optimisation the compiler turns it into three steps: load the value from memory into a register, add 1 to the register, and store the register back into memory. If two threads do these steps at the same time, both can load the same old value, both add 1 and both store the same new value, so one addition is lost. A race condition is a situation where the result depends on the exact order in which the threads run. The part of the code that touches the shared data is called the critical section.

### 2.3 Mutex

A mutex (mutual exclusion lock) has two operations: pthread_mutex_lock and pthread_mutex_unlock. Only one thread can hold the mutex at a time; a thread that calls lock while another thread holds it waits until the mutex is unlocked. Putting lock before and unlock after the critical section guarantees that only one thread is inside it.

### 2.4 Semaphore

A semaphore is an integer that never goes below 0, with two atomic operations. sem_wait (also called P or down) decreases the value by 1, or waits if the value is 0. sem_post (V or up) increases the value by 1 and wakes up one waiting thread. The start value decides the role of the semaphore: 1 makes it a lock (a binary semaphore), 0 makes it a signal (whoever waits blocks until someone posts), and N makes it a counter of N available resources. In C the semaphore is created with sem_init(&s, 0, value), where 0 means it is shared between the threads of one process.

### 2.5 Atomic Operations

For one simple variable there is a third way: an atomic operation. atomic_fetch_add from stdatomic.h makes the CPU do load, add and store as one indivisible instruction (on ARM64 an LDADD or a load-exclusive/store-exclusive loop), so no other thread can cut in between the steps and no lock is needed.


## 3 DESCRIPTION OF EXERCISES


The work was done in bash on the Ubuntu 24.04 ARM64 virtual machine in Parallels, which has 2 CPUs (nproc prints 2). All the programs were created in the folder ~/os-lab11 and compiled with gcc -Wall -pthread, without -O2 as the lab sheet asks, so that counter++ really stays three memory steps. There were no warnings.

```bash
mkdir -p ~/os-lab11 && cd ~/os-lab11
```

### 3.1 Part 1 — See the Race

race.c starts two threads that each execute counter++ one million times on the same global variable, with no protection. The correct result is 2 000 000:

```bash
/* race.c - two threads add to the same counter, with no protection.
 * Build: gcc -Wall -pthread -o race race.c       (no -O2: keep counter++ in memory)
 * Run:   ./race   (several times)
 */
#include <stdio.h>
#include <pthread.h>

#define N 1000000

long counter = 0;                          /* shared by both threads */

void *add(void *arg) {
    for (int i = 0; i < N; i++)
        counter++;                         /* read, add 1, write back: three steps */
    return NULL;
}

int main(void) {
    pthread_t a, b;
    pthread_create(&a, NULL, add, NULL);
    pthread_create(&b, NULL, add, NULL);
    pthread_join(a, NULL);
    pthread_join(b, NULL);
    printf("counter = %ld (expected %d)\n", counter, 2 * N);
    return 0;
}
```

The program was compiled and run three times, then ten more times in a loop, after checking the number of CPUs:

```bash
gcc -Wall -pthread -o race race.c
./race
./race
./race
nproc
for i in 1 2 3 4 5 6 7 8 9 10; do ./race; done
```

<p align="center"><img src="shots/f1_1.png" alt="Figure 1.1"></p>

<p align="center"><i>Figure 1.1 – race.c run 13 times on 2 CPUs</i></p>

Out of 13 runs, 6 gave a wrong result: 1040860, 1191820, 1022601, 1006267, 1022498 and 1287733, so almost half of the additions were lost. The other 7 runs printed exactly 2 000 000. This does not mean that the code is correct: in those runs the first thread finished its whole loop (which takes only a few milliseconds) before the second thread was even created and scheduled, so the two loops never overlapped. When they do overlap on the two CPUs, many additions are lost.

**Answers to the questions:**

1. counter++ is really three steps: (1) load the value of counter from memory into a register, (2) add 1 to the register, (3) store the register back into counter in memory.

2. Suppose counter = 100. Thread A loads 100 into its register. Before A stores, thread B (on the other CPU) also loads 100. A adds 1 and stores 101; B adds 1 and also stores 101. Two additions were made, but counter grew only by 1: B's store overwrote A's result, and one addition is lost.

3. The result depends on how the two threads are scheduled: when each one starts, on which CPU it runs, when it is interrupted, and how often their load and store steps fall between each other. This timing is different at every run, so the number of lost additions is different too; and if the threads do not overlap at all (one finishes before the other starts), nothing is lost and the result happens to be correct.

### 3.2 Part 2 — Fix It: Mutex, Then Semaphore

In mutex.c the line counter++ is surrounded by pthread_mutex_lock and pthread_mutex_unlock, so it becomes a critical section where only one thread can be at a time:

```bash
/* mutex.c - the same counter, now protected by a mutex.
 * Build: gcc -Wall -pthread -o mutex mutex.c
 */
#include <stdio.h>
#include <pthread.h>

#define N 1000000

long counter = 0;
pthread_mutex_t lock = PTHREAD_MUTEX_INITIALIZER;

void *add(void *arg) {
    for (int i = 0; i < N; i++) {
        pthread_mutex_lock(&lock);         /* only one thread past this line */
        counter++;                         /* the critical section */
        pthread_mutex_unlock(&lock);       /* let the other one in */
    }
    return NULL;
}

int main(void) {
    pthread_t a, b;
    pthread_create(&a, NULL, add, NULL);
    pthread_create(&b, NULL, add, NULL);
    pthread_join(a, NULL);
    pthread_join(b, NULL);
    printf("counter = %ld (expected %d)\n", counter, 2 * N);
    return 0;
}
```

sem.c does the same with a semaphore that starts at 1: sem_wait takes the only unit (1 → 0) and the other thread waits, sem_post gives it back (0 → 1):

```bash
/* sem.c - the same counter, protected by a semaphore that starts at 1.
 * Build: gcc -Wall -pthread -o sem sem.c
 */
#include <stdio.h>
#include <pthread.h>
#include <semaphore.h>

#define N 1000000

long counter = 0;
sem_t s;

void *add(void *arg) {
    for (int i = 0; i < N; i++) {
        sem_wait(&s);           /* 1 -> 0: I go in; at 0: wait */
        counter++;
        sem_post(&s);           /* 0 -> 1: the next one may go in */
    }
    return NULL;
}

int main(void) {
    sem_init(&s, 0, 1);         /* 0 = shared between threads, 1 = start value */
    pthread_t a, b;
    pthread_create(&a, NULL, add, NULL);
    pthread_create(&b, NULL, add, NULL);
    pthread_join(a, NULL);
    pthread_join(b, NULL);
    printf("counter = %ld (expected %d)\n", counter, 2 * N);
    sem_destroy(&s);
    return 0;
}
```

```bash
gcc -Wall -pthread -o mutex mutex.c
gcc -Wall -pthread -o sem sem.c
./mutex; ./mutex; ./mutex
./sem; ./sem; ./sem
```

<p align="center"><img src="shots/f2_1.png" alt="Figure 2.1"></p>

<p align="center"><i>Figure 2.1 – mutex and sem, three runs each</i></p>

All six runs printed exactly 2000000. Then a copy of sem.c, sem2.c, was made with the start value 2 instead of 1:

```bash
sed 's/sem_init(&s, 0, 1);/sem_init(\&s, 0, 2);/' sem.c > sem2.c
grep -n 'sem_init' sem2.c
gcc -Wall -pthread -o sem2 sem2.c
./sem2; ./sem2; ./sem2; ./sem2; ./sem2
```

<p align="center"><img src="shots/f2_2.png" alt="Figure 2.2"></p>

<p align="center"><i>Figure 2.2 – sem2.c: the semaphore starts at 2</i></p>

With 2 the result is wrong again in all five runs: 1976249, 1982071, 1984078, 1988337 and 1996626. Finally the running times were compared (the optional atomic.c, described in 3.5, was compiled here too):

```bash
gcc -Wall -pthread -o atomic atomic.c
time ./race
time ./mutex
time ./sem
time ./atomic
```

<p align="center"><img src="shots/f2_3.png" alt="Figure 2.3"></p>

<p align="center"><i>Figure 2.3 – The price of the lock: race, mutex, sem and atomic</i></p>

race took 0.004 s (and gave a wrong result, 1029363), mutex 0.017 s, sem 0.031 s and atomic 0.005 s. The order is the same as on the reference machine: no protection is the fastest but wrong, the mutex costs about four times more, and the semaphore is the slowest.

**Answers to the questions:**

1. Yes. Each of mutex and sem was run three times and every run printed counter = 2000000 (expected 2000000).

2. With sem_init(&s, 0, 2) the semaphore has two units, so both threads pass sem_wait at the same time (2 → 1 → 0) and both are inside the critical section together. counter++ is not protected any more and additions are lost again: the five runs gave between 1976249 and 1996626. A semaphore works as a lock only if its start value is 1. The loss is smaller than in race.c only because the sem_wait and sem_post calls make each iteration much longer, so the unprotected load-add-store steps overlap less often.

3. Because every one of the 2 000 000 iterations now also does a lock and an unlock. Each of them is an atomic instruction on a shared memory word, which forces the two CPUs to pass the cache line with the lock back and forth, and when the lock is taken the waiting thread may have to go to sleep in the kernel (a futex system call) and be woken up again. The useful work, counter++, is tiny compared with this overhead.

### 3.3 Part 3 — A Semaphore as a Signal

In order.c the problem is not two threads at the same time but the order: thread B must print the message only after thread A has written it. The semaphore ready starts at 0, so B blocks in sem_wait until A calls sem_post. B is created first on purpose:

```bash
/* order.c - thread B must wait until thread A has written the message.
 * A semaphore that starts at 0 is a signal: sem_wait blocks until someone posts.
 * Build: gcc -Wall -pthread -o order order.c
 */
#include <stdio.h>
#include <string.h>
#include <unistd.h>
#include <pthread.h>
#include <semaphore.h>

char message[32];
sem_t ready;                    /* starts at 0: nothing is ready yet */

void *writer(void *arg) {
    sleep(1);                   /* pretend the work takes a while */
    strcpy(message, "hello");
    printf("A: message written\n");
    sem_post(&ready);           /* 0 -> 1: wake up B */
    return NULL;
}

void *reader(void *arg) {
    printf("B: waiting for the message...\n");
    sem_wait(&ready);           /* blocks while the value is 0 */
    printf("B: I read \"%s\"\n", message);
    return NULL;
}

int main(void) {
    sem_init(&ready, 0, 0);
    pthread_t a, b;
    pthread_create(&b, NULL, reader, NULL);   /* B starts first, on purpose */
    pthread_create(&a, NULL, writer, NULL);
    pthread_join(a, NULL);
    pthread_join(b, NULL);
    sem_destroy(&ready);
    return 0;
}
```

```bash
gcc -Wall -pthread -o order order.c
./order
```

<p align="center"><img src="shots/f3_1.png" alt="Figure 3.1"></p>

<p align="center"><i>Figure 3.1 – order.c: B waits until A has written the message</i></p>

B printed "waiting for the message..." at once, then nothing happened for one second (A's sleep(1)), then A wrote the message and B read "hello". Then the start value was changed to 1 in a copy, order1.c:

```bash
sed 's/sem_init(&ready, 0, 0);/sem_init(\&ready, 0, 1);/' order.c > order1.c
grep -n 'sem_init' order1.c
gcc -Wall -pthread -o order1 order1.c
./order1
```

<p align="center"><img src="shots/f3_2.png" alt="Figure 3.2"></p>

<p align="center"><i>Figure 3.2 – order1.c: the semaphore starts at 1</i></p>

**Answers to the questions:**

1. With the start value 1 B reads an empty string: B: I read "", and only after that A prints "message written". The semaphore already has one unit at the start, so B's sem_wait takes it (1 → 0) and returns immediately, without waiting for A. B reads message while it is still empty (a global char array is filled with zeros). The order is not enforced any more.

2. A semaphore that starts at 0 means "the event has not happened yet": whoever calls sem_wait blocks until another thread signals the event with sem_post.

### 3.4 Part 4 — A Semaphore as a Counter: the Parking Lot

parking.c has 6 cars (threads) and 3 places. The semaphore places starts at 3 and counts the free places: a car takes a place with sem_wait, stays parked for one second and gives the place back with sem_post. The mutex only keeps the variable inside and its printf together:

```bash
/* parking.c - 6 cars, 3 places. A semaphore that starts at 3 counts the free places.
 * Build: gcc -Wall -pthread -o parking parking.c
 */
#include <stdio.h>
#include <unistd.h>
#include <pthread.h>
#include <semaphore.h>

#define PLACES 3
#define CARS   6

sem_t places;                                 /* free places */
pthread_mutex_t lock = PTHREAD_MUTEX_INITIALIZER;
int inside = 0;                               /* only for printing */

void *car(void *arg) {
    long id = (long)arg;
    sem_wait(&places);                        /* take a place, or wait */
    pthread_mutex_lock(&lock);
    inside++;
    printf("car %ld enters (inside: %d)\n", id, inside);
    pthread_mutex_unlock(&lock);

    sleep(1);                                 /* parked */

    pthread_mutex_lock(&lock);
    inside--;
    printf("car %ld leaves (inside: %d)\n", id, inside);
    pthread_mutex_unlock(&lock);
    sem_post(&places);                        /* give the place back */
    return NULL;
}

int main(void) {
    sem_init(&places, 0, PLACES);
    pthread_t t[CARS];
    for (long i = 0; i < CARS; i++)
        pthread_create(&t[i], NULL, car, (void *)(i + 1));
    for (int i = 0; i < CARS; i++)
        pthread_join(t[i], NULL);
    sem_destroy(&places);
    return 0;
}
```

```bash
gcc -Wall -pthread -o parking parking.c
./parking
```

<p align="center"><img src="shots/f4_1.png" alt="Figure 4.1"></p>

<p align="center"><i>Figure 4.1 – parking.c: 6 cars, 3 places</i></p>

Cars 1, 4 and 2 entered first and "inside" reached 3. Cars 3, 5 and 6 had to wait and entered only when a place became free: car 3 after cars 2 and 4 left, cars 5 and 6 after car 1 left. "inside" was never above 3. Then a copy with only one place was tested:

```bash
sed 's/^#define PLACES 3/#define PLACES 1/' parking.c > parking1.c
grep -n 'define PLACES' parking1.c
gcc -Wall -pthread -o parking1 parking1.c
./parking1
```

<p align="center"><img src="shots/f4_2.png" alt="Figure 4.2"></p>

<p align="center"><i>Figure 4.2 – parking1.c: only one place</i></p>

With one place the cars went strictly one at a time (enter, leave, next car enters), "inside" was always 0 or 1, and the program took about 6 seconds instead of 2.

**Answers to the questions:**

1. The largest value of inside is 3. It is guaranteed by sem_wait(&places); together with sem_init(&places, 0, PLACES) with PLACES = 3: the semaphore starts with 3 units, every car inside holds one, and the fourth car blocks in sem_wait until a car calls sem_post(&places) when it leaves.

2. With PLACES = 1 the semaphore becomes a binary semaphore, which works exactly like a mutex (a lock, as in sem.c): only one car can be inside at a time.

### 3.5 Optional — No Lock at All

atomic.c keeps the counter of race.c but declares it atomic_long and increments it with atomic_fetch_add(&counter, 1), which the CPU executes as one indivisible step:

```bash
/* atomic.c - the counter of race.c, with no lock at all: one atomic instruction per addition.
 * Build: gcc -Wall -pthread -o atomic atomic.c
 */
#include <stdio.h>
#include <pthread.h>
#include <stdatomic.h>

#define N 1000000

atomic_long counter = 0;                      /* every operation on it is indivisible */

void *add(void *arg) {
    for (int i = 0; i < N; i++)
        atomic_fetch_add(&counter, 1);        /* load, add, store as ONE step */
    return NULL;
}

int main(void) {
    pthread_t a, b;
    pthread_create(&a, NULL, add, NULL);
    pthread_create(&b, NULL, add, NULL);
    pthread_join(a, NULL);
    pthread_join(b, NULL);
    printf("counter = %ld (expected %d)\n", (long)counter, 2 * N);
    return 0;
}
```

As Figure 2.3 shows, atomic printed the correct 2000000 in 0.005 s, about three times faster than the mutex (0.017 s) and six times faster than the semaphore (0.031 s), and almost as fast as the wrong race (0.004 s).


## CONCLUSION


This laboratory work showed that a race condition is real and easy to get. On the 2-CPU virtual machine, two threads that both executed counter++ one million times without protection lost almost half of their additions whenever their loops overlapped (for example 1006267 instead of 2000000), and the result was different at every run. The reason is that counter++ is three separate steps, load, add and store, and a store of one thread can overwrite the result of the other. Some runs were correct only because the threads did not overlap, which shows that a correct output does not prove that concurrent code is correct.

Protecting counter++ with a mutex or with a semaphore that starts at 1 always gave 2000000, but cost time: 0.017 s and 0.031 s instead of 0.004 s, while one atomic instruction gave the right answer in 0.005 s. A semaphore started at 2 let both threads into the critical section and the race came back.

The same tool had three roles depending only on its start value. At 1 it is a lock; at 0 it is a signal that makes thread B wait until thread A has written the message (at 1 B read an empty string); at 3 it counts free resources, so the parking lot never had more than 3 cars inside, and at 1 place it became a mutex again.

## REFERENCES


1. Silberschatz, A., Galvin, P. B., Gagne, G. Operating System Concepts. 10th ed. Wiley, 2018. Chapter 6 (synchronization tools) and Chapter 7 (synchronization examples).

2. Arpaci-Dusseau, R. H., Arpaci-Dusseau, A. C. Operating Systems: Three Easy Pieces. Chapters 26 (concurrency), 28 (locks) and 31 (semaphores). Available at: https://pages.cs.wisc.edu/~remzi/OSTEP/

3. Kerrisk, M. The Linux Programming Interface. No Starch Press, 2010. Chapters 29–30 (POSIX threads, thread synchronization) and 53 (POSIX semaphores).

4. The Linux man-pages project: pthread_create(3), pthread_mutex_lock(3p), sem_init(3), sem_wait(3), sem_post(3), nproc(1). Available at: https://man7.org/linux/man-pages/
