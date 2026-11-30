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
8. screenshots -- my screenshots

## Screenshots

fork:

![fork](screenshots/Ubuntu%2064-bit%20karim%20-%20VMware%20Workstation%2017%20Player%2011_30_2026%206_33_41%20PM.png)

sleep and jobs:

![sleep and jobs](screenshots/Ubuntu%2064-bit%20karim%20-%20VMware%20Workstation%2017%20Player%2011_30_2026%206_33_48%20PM.png)

ps and kill:

![ps and kill](screenshots/Ubuntu%2064-bit%20karim%20-%20VMware%20Workstation%2017%20Player%2011_30_2026%206_33_54%20PM.png)

kill -STOP and kill -CONT:

![kill -STOP and kill -CONT](screenshots/Ubuntu%2064-bit%20karim%20-%20VMware%20Workstation%2017%20Player%2011_30_2026%206_33_59%20PM.png)

linker (file1.c and file2.c):

![linker (file1.c and file2.c)](screenshots/Ubuntu%2064-bit%20karim%20-%20VMware%20Workstation%2017%20Player%2011_30_2026%206_34_04%20PM.png)

ldd:

![ldd](screenshots/Ubuntu%2064-bit%20karim%20-%20VMware%20Workstation%2017%20Player%2011_30_2026%206_34_09%20PM.png)

makefile:

![makefile](screenshots/Ubuntu%2064-bit%20karim%20-%20VMware%20Workstation%2017%20Player%2011_30_2026%206_34_13%20PM.png)

make and make run:

![make and make run](screenshots/Ubuntu%2064-bit%20karim%20-%20VMware%20Workstation%2017%20Player%2011_30_2026%206_34_19%20PM.png)

ls -l:

![ls -l](screenshots/Ubuntu%2064-bit%20karim%20-%20VMware%20Workstation%2017%20Player%2011_30_2026%206_34_24%20PM.png)

## Author
Karim Shaban Eid 24100428

## License
MIT License
