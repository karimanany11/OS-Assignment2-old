# OS-Assignment2

## Description
OS assignment about process creation with fork(), managing processes from the terminal, and what the linker and loader do. It has the C examples from Lab 5 and a makefile to build them.

## Installation
You need GCC and make on Ubuntu Linux:
```
sudo apt install gcc make
```

## Usage
Compile everything with the makefile:
```
make
make run
make clean
```
Or compile and run each program by hand:
```
gcc process_creation.c -o process_creation
./process_creation

gcc file1.c file2.c -o output_program
./output_program

gcc simple_program.c -o simple_program
./simple_program
ldd simple_program
```

## Project Structure
1. process_creation.c -- creates a child process using fork()
2. file1.c -- has the hello() function
3. file2.c -- declares hello() and calls it from main
4. simple_program.c -- simple program used with ldd
5. Makefile -- builds, runs and cleans the programs
6. answers.txt -- my answers for the assignment
7. LICENSE -- license text
8. screenshots/ -- screenshots of compiling and running the programs

## Visuals
Screenshots of compiling and running the programs on Ubuntu (all in the `screenshots/` folder):

### 1. fork() - compiling and running process_creation
![fork() - compiling and running process_creation](screenshots/Ubuntu%2064-bit%20karim%20-%20VMware%20Workstation%2017%20Player%2011_30_2026%206_33_41%20PM.png)

### 2. Starting sleep in the background and listing it with jobs
![Starting sleep in the background and listing it with jobs](screenshots/Ubuntu%2064-bit%20karim%20-%20VMware%20Workstation%2017%20Player%2011_30_2026%206_33_48%20PM.png)

### 3. Finding the PID with ps aux | grep sleep and stopping it with kill
![Finding the PID with ps aux | grep sleep and stopping it with kill](screenshots/Ubuntu%2064-bit%20karim%20-%20VMware%20Workstation%2017%20Player%2011_30_2026%206_33_54%20PM.png)

### 4. Pausing and resuming a process with kill -STOP and kill -CONT
![Pausing and resuming a process with kill -STOP and kill -CONT](screenshots/Ubuntu%2064-bit%20karim%20-%20VMware%20Workstation%2017%20Player%2011_30_2026%206_33_59%20PM.png)

### 5. Linker - compiling file1.c and file2.c, then modifying file1.c and recompiling
![Linker - compiling file1.c and file2.c, then modifying file1.c and recompiling](screenshots/Ubuntu%2064-bit%20karim%20-%20VMware%20Workstation%2017%20Player%2011_30_2026%206_34_04%20PM.png)

### 6. Loader - running simple_program and listing its shared libraries with ldd
![Loader - running simple_program and listing its shared libraries with ldd](screenshots/Ubuntu%2064-bit%20karim%20-%20VMware%20Workstation%2017%20Player%2011_30_2026%206_34_09%20PM.png)

### 7. The Makefile
![The Makefile](screenshots/Ubuntu%2064-bit%20karim%20-%20VMware%20Workstation%2017%20Player%2011_30_2026%206_34_13%20PM.png)

### 8. make clean, make and make run
![make clean, make and make run](screenshots/Ubuntu%2064-bit%20karim%20-%20VMware%20Workstation%2017%20Player%2011_30_2026%206_34_19%20PM.png)

### 9. Project files (ls -l)
![Project files (ls -l)](screenshots/Ubuntu%2064-bit%20karim%20-%20VMware%20Workstation%2017%20Player%2011_30_2026%206_34_24%20PM.png)

## Authors
Karim Shaban Eid (24100428)

## License
MIT License
