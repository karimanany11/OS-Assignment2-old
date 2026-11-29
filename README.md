# OS-Assignment2

Lab 5 examples for CSE233 (Operating Systems): creating processes with `fork()`, plus the jobs of the linker and the loader, written in C.

## Description

The repository holds the C programs from Lab 5, a Makefile that builds them, and `answers.txt`, which explains every example and the jobs of the linker and the loader.

| File | What it does |
|------|--------------|
| `process_creation.c` | Creates a child process with `fork()`. Parent and child each print their PID |
| `file1.c` | Defines the `hello()` function |
| `file2.c` | Declares `hello()` and calls it from `main()`. Shows how the linker joins files |
| `simple_program.c` | Prints one line. Used with `ldd` to show the shared libraries the loader loads |
| `Makefile` | Builds, runs and cleans all programs |
| `answers.txt` | Assignment answers |
| `LICENSE` | MIT License |

## Installation

You need Linux (e.g. Ubuntu) with GCC and Make:

```bash
sudo apt install gcc make
```

Clone the repository:

```bash
git clone https://github.com/karimanany11/OS-Assignment2.git
cd OS-Assignment2
```

## Usage

Build all programs:

```bash
make
```

Run all programs, and `ldd` on `simple_program`:

```bash
make run
```

Or run each one by hand:

```bash
./process_creation
./output_program
./simple_program
ldd ./simple_program
```

Delete the compiled programs:

```bash
make clean
```

Expected output:

```
This is the parent process. PID: 294
This is the child process. PID: 295
Hello from file1!
This is a simple program.
```

## Process commands (Lab 5, exercises 2–4)

```bash
sleep 300 &              # start a process in the background
jobs                     # list background jobs
ps aux | grep sleep      # find its PID
kill -STOP <PID>         # pause it
kill -CONT <PID>         # resume it
kill <PID>               # stop it
```

## Author

Karim Shaban Eid — CSE233 Operating Systems

## License

[MIT](LICENSE)
