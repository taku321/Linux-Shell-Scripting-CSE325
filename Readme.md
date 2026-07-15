# Operating System Lab Practicals & Solutions

A complete collection of **Operating System Laboratory** practicals, example programs, and solutions based on the CSE325 Operating System Lab Manual.

## ?? Repository Contents

This repository contains solutions, sample programs, and explanations for all the experiments included in the Operating System Laboratory.

### Experiment List

| Experiment | Topic | Status |
|------------|-------|--------|
| 1 | Linux Commands | ? |
| 2 | Shell Programming | ? |
| 3 | File Manipulation using System Calls | ? |
| 4 | Directory Manipulation using System Calls | ? |
| 5 | Process Management using System Calls | ? |
| 6 | Multithreading using Pthread Library | ? |
| 7 | Process Synchronization (Mutex & Semaphore) | ? |
| 8 | Inter Process Communication (IPC) | ? |

---

## ?? Repository Structure

```
Operating-System-Lab/
?
??? Experiment-01-Linux-Commands/
?   ??? README.md
?   ??? commands.md
?   ??? examples/
?
??? Experiment-02-Shell-Programming/
?   ??? multiplication_table.sh
?   ??? calculator.sh
?   ??? prime_numbers.sh
?   ??? README.md
?
??? Experiment-03-File-System-Calls/
?   ??? copy_first_half.c
?   ??? copy_second_half.c
?   ??? console_to_file.c
?   ??? read_file.c
?   ??? README.md
?
??? Experiment-04-Directory-System-Calls/
?   ??? create_directory.c
?   ??? copy_directory.c
?   ??? README.md
?
??? Experiment-05-Process-Management/
?   ??? fork_example.c
?   ??? process_hierarchy.c
?   ??? orphan_process.c
?   ??? zombie_process.c
?   ??? README.md
?
??? Experiment-06-Pthreads/
?   ??? string_concatenation.c
?   ??? string_length.c
?   ??? statistics.c
?   ??? merge_sort_threads.c
?   ??? README.md
?
??? Experiment-07-Synchronization/
?   ??? producer_consumer.c
?   ??? reader_writer.c
?   ??? mutex_example.c
?   ??? semaphore_example.c
?   ??? README.md
?
??? Experiment-08-IPC/
?   ??? unnamed_pipe.c
?   ??? named_pipe.c
?   ??? shared_memory.c
?   ??? message_queue.c
?   ??? rpc_example.c
?   ??? README.md
?
??? Examples/
??? Notes/
??? Screenshots/
??? LICENSE
??? README.md
```

---

## ?? Technologies Used

- C Programming
- Linux Operating System
- GCC Compiler
- Bash Shell
- POSIX System Calls
- Pthreads
- Semaphores
- Shared Memory
- Pipes
- Message Queues

---

## ?? Compilation

Compile C programs using GCC:

```bash
gcc filename.c -o output
./output
```

Compile multithreaded programs:

```bash
gcc filename.c -pthread -o output
./output
```

Compile semaphore programs:

```bash
gcc filename.c -pthread -lrt -o output
./output
```

---

## ?? Running Shell Scripts

Give execution permission:

```bash
chmod +x script.sh
```

Run the script:

```bash
./script.sh
```

or

```bash
bash script.sh
```

---

## ?? Learning Outcomes

After completing these practicals, you will understand:

- Linux command line basics
- Shell scripting
- File and directory system calls
- Process creation using `fork()`
- Process hierarchy
- Orphan and Zombie processes
- Multithreading using POSIX Threads
- Synchronization using Mutex and Semaphores
- Inter Process Communication (IPC)
- Shared Memory
- Pipes and Message Queues

---

## ?? Requirements

- Ubuntu/Linux
- GCC Compiler
- Make (optional)
- POSIX Libraries

Install GCC:

```bash
sudo apt update
sudo apt install build-essential
```

---

## ?? Contributions

Contributions are welcome!

If you'd like to improve any solution or add additional examples:

1. Fork the repository
2. Create a new branch
3. Commit your changes
4. Open a Pull Request

---

## ? Support

If you found this repository helpful:

- ? Star the repository
- ?? Fork it
- ?? Share it with classmates

---

## ?? Disclaimer

This repository is intended **only for educational and learning purposes**. Students are encouraged to understand the concepts and implement the programs themselves rather than directly copying the solutions.

---

## ????? Author

Takudzwa Vhurepi

GitHub: https://github.com/yourusername

---

Happy Coding! ??
"# Linux-Shell-Scripting-CSE325" 
