# Report on laboratory work no. 12

**Course:** Operating Systems  
**Topic:** Producer, Consumer and the Other Tools  
**Done by:** st. gr. FAF-243, Buliga Vladislav  
**Checked by:** Reițman Patricia, asist. univ.  
Chișinău, 2026

---

## 1 AIM OF THE WORK


### 1.1 Purpose of the laboratory work

In Laboratory work 11 one semaphore at a time was used: as a lock, as a signal and as a counter. The purpose of this laboratory work is to make the synchronization tools work together on the two classic problems of every operating systems course, the producer and consumer and the readers and writers, to meet the condition variable, and to build a deadlock on purpose and then remove it.

### 1.2 Problem statement

The following tasks are required to be completed:

- run a producer and a slow consumer around a buffer of 4 slots with two semaphores and a mutex (prodcons.c), then swap the mutex and the semaphore in the producer;
- solve the order problem of Lab 11 with a mutex and a condition variable (condvar.c), and try if instead of while;
- let many readers read together while a writer must be alone (readers.c);
- build a deadlock with two mutexes taken in opposite order (deadlock.c), run it without the sleeps, and fix it by taking the locks in the same order.

## 2 THEORETICAL BACKGROUND


### 2.1 The Bounded Buffer (Producer and Consumer)

A producer puts items into a buffer with a fixed number of slots and a consumer takes them out. Three rules must hold: the producer must wait when the buffer is full, the consumer must wait when it is empty, and the two must never change the buffer at the same time. The classic solution uses two counting semaphores and a lock: empty counts the free slots (it starts at the size of the buffer), full counts the filled slots (it starts at 0), and a mutex protects the buffer and its indices. A Unix pipe works exactly like this inside the kernel.

### 2.2 The Condition Variable

A condition variable is a place where a thread can sleep until another thread tells it that something has changed. It does not remember anything by itself: the state is kept in an ordinary variable protected by a mutex. pthread_cond_wait(&c, &m) atomically releases the mutex and puts the thread to sleep, and takes the mutex again before it returns; pthread_cond_signal wakes one waiting thread. Because a thread can wake up even when the condition is still false (a spurious wakeup, or another thread changed the state first), the condition is always checked again in a while loop.

### 2.3 Readers and Writers

Many threads may read shared data at the same time, because reading changes nothing, but a writer must have the data alone. In the first readers-writers solution a semaphore room allows either one writer or the whole group of readers, and a counter readers, protected by its own lock rlock, counts the readers inside: the first reader to enter locks the room for the writers and the last one to leave unlocks it. This solution favours readers: if readers keep arriving, a writer may wait forever (starvation).

### 2.4 Deadlock

A deadlock is a state in which every thread of a group waits for something that only another thread of the group can give, so none of them can ever continue. It needs four conditions at once (Coffman): mutual exclusion, hold and wait, no preemption, and a circular wait. The simplest way to prevent it is to break the circular wait: if all threads take the locks in the same global order, no cycle of waiting can form.


## 3 DESCRIPTION OF EXERCISES


The work was done on the same Ubuntu 24.04 ARM64 virtual machine (2 CPUs) as Lab 11, in the folder ~/os-lab12. All the programs were compiled with gcc -Wall -pthread, without warnings.

```bash
mkdir -p ~/os-lab12 && cd ~/os-lab12
```

### 3.1 Part 1 — Producer and Consumer

prodcons.c has a buffer of 4 slots, a producer that puts 8 items and a consumer that takes them, sleeping 0.3 s after each item:

```bash
/* prodcons.c - producer and consumer around a buffer of 4 slots.
 *   empty = free slots (starts at SIZE), full = filled slots (starts at 0), lock = the buffer itself.
 * Build: gcc -Wall -pthread -o prodcons prodcons.c
 */
#include <stdio.h>
#include <unistd.h>
#include <pthread.h>
#include <semaphore.h>

#define SIZE 4
#define ITEMS 8

int buf[SIZE];
int in = 0, out = 0, count = 0;         /* count only for printing */
sem_t empty, full;
pthread_mutex_t lock = PTHREAD_MUTEX_INITIALIZER;

void *producer(void *arg) {
    for (int item = 1; item <= ITEMS; item++) {
        sem_wait(&empty);               /* wait for a free slot */
        pthread_mutex_lock(&lock);
        buf[in] = item;
        in = (in + 1) % SIZE;
        count++;
        printf("put %d    (in buffer: %d)\n", item, count);
        pthread_mutex_unlock(&lock);
        sem_post(&full);                /* one more filled slot */
    }
    return NULL;
}

void *consumer(void *arg) {
    for (int k = 0; k < ITEMS; k++) {
        sem_wait(&full);                /* wait for something to take */
        pthread_mutex_lock(&lock);
        int item = buf[out];
        out = (out + 1) % SIZE;
        count--;
        printf("            take %d   (in buffer: %d)\n", item, count);
        pthread_mutex_unlock(&lock);
        sem_post(&empty);               /* one more free slot */
        usleep(300000);                 /* the consumer is slow */
    }
    return NULL;
}

int main(void) {
    sem_init(&empty, 0, SIZE);
    sem_init(&full, 0, 0);
    pthread_t p, c;
    pthread_create(&c, NULL, consumer, NULL);
    pthread_create(&p, NULL, producer, NULL);
    pthread_join(p, NULL);
    pthread_join(c, NULL);
    sem_destroy(&empty);
    sem_destroy(&full);
    return 0;
}
```

```bash
gcc -Wall -pthread -o prodcons prodcons.c
./prodcons
```

<p align="center"><img src="shots/f1_1.png" alt="Figure 1.1"></p>

<p align="center"><i>Figure 1.1 – prodcons.c: producer and slow consumer</i></p>

The output is exactly the expected one. The fast producer put items 1 to 4 at once and filled the buffer; from then on it could put a new item only after the consumer took one, so "in buffer" stayed between 3 and 4. After item 8 the producer finished and the consumer emptied the buffer down to 0.

Then the first two lines of the loop in producer() were swapped in a copy, prodcons_swap.c, so that the mutex is locked before sem_wait(&empty). The program does not end by itself, so it was run with timeout 5 instead of stopping it with Ctrl-C:

```bash
L=$(grep -n 'sem_wait(&empty)' prodcons.c | cut -d: -f1); sed "${L}{h;d};$((L+1))G" prodcons.c > prodcons_swap.c
sed -n "$((L-1)),$((L+1))p" prodcons_swap.c
gcc -Wall -pthread -o prodcons_swap prodcons_swap.c
timeout 5 ./prodcons_swap; echo "exit code: $?"
```

<p align="center"><img src="shots/f1_2.png" alt="Figure 1.2"></p>

<p align="center"><i>Figure 1.2 – prodcons_swap.c: mutex locked before sem_wait(&amp;empty)</i></p>

The producer put items 1 to 4 and then everything stopped: no take line was printed at all, and timeout had to kill the program (exit code 124).

**Answers to the questions:**

1. sem_wait(&empty). empty starts at 4 and every put takes one unit; when the 4 slots are full empty is 0, so the next sem_wait(&empty) blocks the producer until the consumer calls sem_post(&empty) after taking an item.

2. At the start the consumer waits, in sem_wait(&full): full starts at 0 because the buffer is empty, so the consumer, which was created first, sleeps there until the producer puts the first item and calls sem_post(&full).

3. The program deadlocks. In our run the producer was faster every time: it took the mutex again for each new item before the consumer could get it, filled the buffer, and then went to sleep in sem_wait(&empty) while still holding the mutex. The consumer had passed sem_wait(&full) but was blocked on pthread_mutex_lock, so it could never take an item and post empty. Each one waits for the other forever. The rule is: never wait on a semaphore while holding the lock that the other thread needs to make that semaphore free.

### 3.2 Part 2 — The Condition Variable

condvar.c solves the problem of order.c from Lab 11 in another way. The state is the variable ready, protected by the mutex lock; the condition variable changed is only the place where B sleeps until A says that something has changed:

```bash
/* condvar.c - the order.c problem, solved with a mutex and a condition variable.
 * Build: gcc -Wall -pthread -o condvar condvar.c
 */
#include <stdio.h>
#include <string.h>
#include <unistd.h>
#include <pthread.h>

char message[32];
int ready = 0;                                    /* the condition itself */
pthread_mutex_t lock = PTHREAD_MUTEX_INITIALIZER;
pthread_cond_t changed = PTHREAD_COND_INITIALIZER;

void *writer(void *arg) {
    sleep(1);
    pthread_mutex_lock(&lock);
    strcpy(message, "hello");
    ready = 1;
    printf("A: message written\n");
    pthread_cond_signal(&changed);                /* wake one waiter */
    pthread_mutex_unlock(&lock);
    return NULL;
}

void *reader(void *arg) {
    pthread_mutex_lock(&lock);
    while (!ready) {                              /* while, not if: re-check after waking */
        printf("B: not ready, I sleep\n");
        pthread_cond_wait(&changed, &lock);       /* unlocks, sleeps, locks again */
    }
    printf("B: I read \"%s\"\n", message);
    pthread_mutex_unlock(&lock);
    return NULL;
}

int main(void) {
    pthread_t a, b;
    pthread_create(&b, NULL, reader, NULL);
    pthread_create(&a, NULL, writer, NULL);
    pthread_join(a, NULL);
    pthread_join(b, NULL);
    return 0;
}
```

The program was run, then a copy with if instead of while was made and run:

```bash
gcc -Wall -pthread -o condvar condvar.c
./condvar
sed 's/while (!ready)/if (!ready)/' condvar.c > condvar_if.c
grep -n 'if (!ready)' condvar_if.c
gcc -Wall -pthread -o condvar_if condvar_if.c
./condvar_if
```

<p align="center"><img src="shots/f2_1.png" alt="Figure 2.1"></p>

<p align="center"><i>Figure 2.1 – condvar.c, and the same program with if instead of while</i></p>

Both versions printed the expected three lines: B: not ready, I sleep; A: message written; B: I read "hello".

**Answers to the questions:**

1. The variable ready (protected by the mutex lock). The condition variable itself remembers nothing: if A signalled before B started waiting, the signal would simply be lost, and only ready = 1 tells B that the message is already there.

2. Yes, here it still works: there is only one waiter and one signal, and B is woken up only after A has set ready = 1, so after the single pthread_cond_wait the condition is really true.

3. Because waking up does not guarantee that the condition is true. POSIX allows spurious wakeups, where pthread_cond_wait returns without any signal. Also, with several waiters (or pthread_cond_broadcast), another thread can be woken too and change the state first, for example take the message and set ready back to 0, before this thread gets the mutex again. With while the thread checks again and goes back to sleep; with if it would continue with ready == 0.

### 3.3 Part 3 — Readers and Writers

readers.c starts writer 1, then three readers, then writer 2. The semaphore room is free for a writer when it is 1; rlock protects the counter readers:

```bash
/* readers.c - readers and writers with two semaphores.
 *   Many readers may read together; a writer must be alone.
 * Build: gcc -Wall -pthread -o readers readers.c
 */
#include <stdio.h>
#include <unistd.h>
#include <pthread.h>
#include <semaphore.h>

#define READERS 3
#define WRITERS 2

int value = 0;                  /* the shared data */
int readers = 0;                /* how many are reading now */
sem_t rlock;                    /* protects the counter readers */
sem_t room;                     /* 1 = the room is free for a writer */

void *reader(void *arg) {
    long id = (long)arg;
    sem_wait(&rlock);
    if (++readers == 1)         /* the first reader in locks out the writers */
        sem_wait(&room);
    sem_post(&rlock);

    printf("reader %ld reads %d   (readers inside: %d)\n", id, value, readers);
    usleep(200000);

    sem_wait(&rlock);
    if (--readers == 0)         /* the last reader out lets the writers in */
        sem_post(&room);
    sem_post(&rlock);
    return NULL;
}

void *writer(void *arg) {
    long id = (long)arg;
    sem_wait(&room);            /* alone in the room */
    value += 10;
    printf("writer %ld writes %d (alone)\n", id, value);
    usleep(200000);
    sem_post(&room);
    return NULL;
}

int main(void) {
    sem_init(&rlock, 0, 1);
    sem_init(&room, 0, 1);
    pthread_t r[READERS], w[WRITERS];
    pthread_create(&w[0], NULL, writer, (void *)1L);
    for (long i = 0; i < READERS; i++)
        pthread_create(&r[i], NULL, reader, (void *)(i + 1));
    pthread_create(&w[1], NULL, writer, (void *)2L);
    for (int i = 0; i < READERS; i++) pthread_join(r[i], NULL);
    for (int i = 0; i < WRITERS; i++) pthread_join(w[i], NULL);
    return 0;
}
```

```bash
gcc -Wall -pthread -o readers readers.c
./readers
./readers
```

<p align="center"><img src="shots/f3_1.png" alt="Figure 3.1"></p>

<p align="center"><i>Figure 3.1 – readers.c, two runs</i></p>

In both runs writer 1 wrote 10 alone, then the three readers read 10 together (readers inside: 1, 2, 3; the order of the readers was different each time), and only after all of them had left did writer 2 write 20, again alone.

**Answers to the questions:**

1. The line "if (++readers == 1) sem_wait(&room);" (the first reader in takes the room for the whole group of readers, so the next readers do not wait on room) and the line "if (--readers == 0) sem_post(&room);" (only the last reader out gives the room back to the writers). A writer must take the room with sem_wait(&room), so it can enter only when no reader is inside, and while it is inside the first reader waits.

2. ++readers and --readers are read-modify-write operations, just like counter++ in Lab 11. Without rlock two readers could enter at the same time and both read 0, both write 1 and both think that they are the first, so both call sem_wait(&room) and the second one blocks forever. Leaving at the same time, both could decide they are the last and call sem_post(&room) twice, so room would become 2 and two writers could enter together. rlock makes the test and the change of readers one critical section.

3. Writer 2 would starve: as long as at least one reader is inside, readers never drops to 0, the room is never posted, and new readers enter without waiting because they do not take the room. Writer 2 waits forever in sem_wait(&room), although the program as a whole keeps working.

### 3.4 Part 4 — Build a Deadlock, Then Remove It

deadlock.c has two threads and two mutexes. one() locks A and then B, two() locks B and then A, with sleep(1) in between so that both get their first lock. The original program:

```bash
/* deadlock.c - two threads, two mutexes, taken in opposite order.
 * Build: gcc -Wall -pthread -o deadlock deadlock.c
 * Run:   timeout 5 ./deadlock; echo "exit code: $?"      (124 = killed by timeout)
 */
#include <stdio.h>
#include <unistd.h>
#include <pthread.h>

pthread_mutex_t A = PTHREAD_MUTEX_INITIALIZER;
pthread_mutex_t B = PTHREAD_MUTEX_INITIALIZER;

void *one(void *arg) {
    pthread_mutex_lock(&A);
    printf("one: I have A, I want B\n");
    sleep(1);
    pthread_mutex_lock(&B);           /* waits for two */
    printf("one: I have both\n");
    pthread_mutex_unlock(&B);
    pthread_mutex_unlock(&A);
    return NULL;
}

void *two(void *arg) {
    pthread_mutex_lock(&B);           /* the fix: lock A first here too */
    printf("two: I have B, I want A\n");
    sleep(1);
    pthread_mutex_lock(&A);           /* waits for one */
    printf("two: I have both\n");
    pthread_mutex_unlock(&A);
    pthread_mutex_unlock(&B);
    return NULL;
}

int main(void) {
    pthread_t t1, t2;
    pthread_create(&t1, NULL, one, NULL);
    pthread_create(&t2, NULL, two, NULL);
    pthread_join(t1, NULL);
    pthread_join(t2, NULL);
    printf("done\n");
    return 0;
}
```

```bash
gcc -Wall -pthread -o deadlock deadlock.c
timeout 5 ./deadlock; echo "exit code: $?"
```

<p align="center"><img src="shots/f4_1.png" alt="Figure 4.1"></p>

<p align="center"><i>Figure 4.1 – deadlock.c: stuck, killed by timeout</i></p>

Exactly as described in the lab sheet: the two lines "one: I have A, I want B" and "two: I have B, I want A" appeared, then nothing for 5 seconds, then exit code 124. Then both sleep(1) lines were removed in a copy, and the copy was run ten times (0 means it finished, 124 means it hung and was killed):

```bash
sed '/^    sleep(1);$/d' deadlock.c > deadlock_nosleep.c
grep -c 'sleep(1)' deadlock_nosleep.c
gcc -Wall -pthread -o deadlock_nosleep deadlock_nosleep.c
for i in 1 2 3 4 5 6 7 8 9 10; do timeout 2 ./deadlock_nosleep > /dev/null; echo -n "$? "; done; echo
```

<p align="center"><img src="shots/f4_2.png" alt="Figure 4.2"></p>

<p align="center"><i>Figure 4.2 – Without sleep(1): ten runs</i></p>

The result was 124 0 0 0 0 0 0 0 0 0: the program hung only in the first of the ten runs. Finally the fix was applied to deadlock.c itself (the original was kept as deadlock_orig.c): in two() A is locked first and then B, and they are unlocked in the opposite order, the same as in one(). The swap was done with one sed command limited to the function two() (X and Y are temporary names); the diff shows the changed lines:

```bash
cp deadlock.c deadlock_orig.c
sed -i '/^void \*two/,/^}/{s/pthread_mutex_lock(&B);/pthread_mutex_lock(\&X);/;s/pthread_mutex_lock(&A);/pthread_mutex_lock(\&B);/;s/pthread_mutex_lock(&X);/pthread_mutex_lock(\&A);/;s/pthread_mutex_unlock(&A);/pthread_mutex_unlock(\&Y);/;s/pthread_mutex_unlock(&B);/pthread_mutex_unlock(\&A);/;s/pthread_mutex_unlock(&Y);/pthread_mutex_unlock(\&B);/}' deadlock.c
diff deadlock_orig.c deadlock.c
gcc -Wall -pthread -o deadlock deadlock.c
timeout 5 ./deadlock; echo "exit code: $?"
```

<p align="center"><img src="shots/f4_3.png" alt="Figure 4.3"></p>

<p align="center"><i>Figure 4.3 – The fixed deadlock.c: both threads finish</i></p>

The output is exactly the expected one: one gets both mutexes and finishes, then two gets both, done is printed and the exit code is 0. (The text of two's first printf still says "I have B", as in the lab sheet, but now it really holds A.) The fixed function two() in the submitted deadlock.c is:

```bash
void *two(void *arg) {
    pthread_mutex_lock(&A);           /* the fix: lock A first here too */
    printf("two: I have B, I want A\n");
    sleep(1);
    pthread_mutex_lock(&B);           /* waits for one */
    printf("two: I have both\n");
    pthread_mutex_unlock(&B);
    pthread_mutex_unlock(&A);
    return NULL;
}
```

**Answers to the questions:**

1. Thread one holds mutex A and waits for mutex B; thread two holds mutex B and waits for mutex A. The circle is: one → waits for B → B is held by two → two waits for A → A is held by one → back to one. Each thread holds what the other needs, so neither can continue (circular wait).

2. No. Without the sleeps it hung only once in ten runs (124 0 0 0 0 0 0 0 0 0); usually one thread takes both locks before the other one starts. This is worse, not better: the bug is still there, but now it appears rarely and at random, so the program passes most tests and then freezes one day in real use, and it is very hard to reproduce and debug. The version with sleep(1) at least fails every time.

3. If every thread takes A before B, a thread that holds B always already holds A, so nobody can hold B while waiting for A; a circle of waiting can never form, and without a circular wait there is no deadlock.


## CONCLUSION


In this laboratory work the synchronization tools worked together. In the producer and consumer, empty stopped the fast producer when all 4 slots were full, full made the consumer wait at the start, and the mutex protected the buffer, so "in buffer" never went above 4. Swapping the mutex and sem_wait(&empty) in the producer showed how easily these tools can block each other: the producer slept on the semaphore while holding the lock the consumer needed, and the program froze after item 4.

The condition variable solved the order problem with a normal variable, ready, that keeps the state, and a place to sleep. The while loop is needed because a thread can wake up while the condition is still false, even though with one waiter if also worked here. In readers and writers, three readers were inside at the same time while each writer was alone, thanks to the first-in and last-out rule around the room semaphore and to the lock around the readers counter. This solution can starve a writer.

Finally, two mutexes taken in opposite order produced a deadlock every time with sleep(1) and only once in ten runs without it, which shows why rare concurrency bugs are the most dangerous. Taking the locks in the same order in both threads removed the circular wait, and the program finished with exit code 0.

## REFERENCES


1. Silberschatz, A., Galvin, P. B., Gagne, G. Operating System Concepts. 10th ed. Wiley, 2018. Chapters 7 (classic problems of synchronization) and 8 (deadlocks).

2. Arpaci-Dusseau, R. H., Arpaci-Dusseau, A. C. Operating Systems: Three Easy Pieces. Chapters 30 (condition variables), 31 (semaphores) and 32 (common concurrency problems). Available at: https://pages.cs.wisc.edu/~remzi/OSTEP/

3. Kerrisk, M. The Linux Programming Interface. No Starch Press, 2010. Chapter 30 (thread synchronization: mutexes and condition variables).

4. The Linux man-pages project: pthread_cond_wait(3p), pthread_cond_signal(3p), sem_wait(3), timeout(1). Available at: https://man7.org/linux/man-pages/
