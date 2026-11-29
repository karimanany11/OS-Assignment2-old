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

## License
MIT License
