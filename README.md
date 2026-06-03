# Encrypton -- Parallel File Encryption System

A high-performance file encryption and decryption system built in C++ that leverages parallel processing techniques to improve throughput and reduce execution time. The project explores both multiprocessing and multithreading approaches, providing hands-on experience with operating system concepts such as process management, shared memory, synchronization, and concurrent execution.

## Features

- Parallel file encryption and decryption
- Multiprocessing using `fork()`
- Multithreading using POSIX Threads (`pthread`)
- Shared memory-based communication
- Semaphore-based synchronization
- Concurrent task execution for improved performance
- Linux systems programming concepts

---

## System Architecture

```text
Input Files
      |
      v
+-----------------------+
| Task Distribution     |
+-----------------------+
      |
      +-------------------+
      |                   |
      v                   v
Multiprocessing      Multithreading
(fork)               (pthreads)
      |                   |
      +---------+---------+
                |
                v
       Encryption / Decryption
                |
                v
          Output Files
```

---

## Implementations

### 1. Multiprocessing Version

This implementation uses multiple child processes to execute encryption and decryption tasks concurrently.

#### Concepts Used

- Process Creation using `fork()`
- Parent-Child Process Communication
- Task Scheduling
- Concurrent Execution
- Linux Process Management

#### Key Benefits

- True parallelism across CPU cores
- Process isolation
- Improved performance for large workloads

---

### 2. Multithreading Version

This implementation uses POSIX threads and shared memory to perform encryption and decryption concurrently within a single process.

#### Concepts Used

- POSIX Threads (`pthread`)
- Shared Memory
- Semaphores
- Thread Synchronization
- Concurrent Task Processing

#### Key Benefits

- Lower memory overhead than processes
- Faster communication through shared memory
- Efficient resource utilization

---

## Tech Stack

- C++
- POSIX Threads (pthread)
- Linux System Calls
- Shared Memory
- Semaphores
- Process Management (`fork()`)

---

## Concepts Explored

### Operating Systems

- Process Creation and Scheduling
- Multithreading
- Shared Memory Communication
- Synchronization Mechanisms
- Semaphores and Mutexes

### Systems Programming

- Linux System Calls
- Resource Management
- Concurrent Execution
- Inter-Process Communication (IPC)

### Performance Engineering

- Parallel Workload Distribution
- Process vs Thread Trade-offs
- Throughput Optimization
- Scalability Analysis

---

## Building and Running

### Clone Repository

```bash
git clone <repository-url>
cd Parallel-File-Encryption-System
```

### Build

```bash
make
```

### Run

```bash
./encrypty
```

Choose:

```text
ENCRYPT
```

or

```text
DECRYPT
```

and provide the target directory for processing.

---

## Challenges Addressed

- Coordinating concurrent execution safely
- Preventing race conditions during shared resource access
- Managing communication between processes and threads
- Balancing performance and synchronization overhead
- Handling large file workloads efficiently

---

## Future Improvements

- AES-based encryption support
- Dynamic workload balancing
- Thread pool implementation
- Performance benchmarking dashboard
- Distributed encryption across multiple machines
- Configurable encryption algorithms

---

## Learning Outcomes

Through this project, I gained practical experience with:

- Linux systems programming
- Multiprocessing and multithreading
- Shared memory and IPC mechanisms
- Synchronization using semaphores
- Concurrent software design
- Performance optimization techniques
