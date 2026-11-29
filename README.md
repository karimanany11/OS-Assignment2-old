# OS Assignment 2

CSE233 Operating Systems - Assignment 2 (Basic forks and C style development)

This repo has the code examples from Lab 5. There are 4 C files, a makefile to compile them, and answers.txt where I explained each example and answered the linker and loader questions.

## Files

- process_creation.c : fork() example, the parent and the child each print their PID
- file1.c : has the hello() function
- file2.c : main() that calls hello() from file1.c
- simple_program.c : prints one line, I used it with ldd
- Makefile : compiles everything
- answers.txt : my answers
- LICENSE : MIT license

## Installation

You need gcc and make. I used Ubuntu:

```
sudo apt install gcc make
```

Then clone the repo:

```
git clone https://github.com/karimanany11/OS-Assignment2.git
cd OS-Assignment2
```

## Usage

To compile all programs:

```
make
```

To run them (it also runs ldd on simple_program):

```
make run
```

To delete the compiled files:

```
make clean
```

You can also compile each one by hand:

```
gcc process_creation.c -o process_creation
./process_creation

gcc file1.c file2.c -o output_program
./output_program

gcc simple_program.c -o simple_program
./simple_program
ldd simple_program
```

## Lab 5 commands (exercises 2 to 4)

```
sleep 300 &
jobs
ps aux | grep sleep
kill -STOP <PID>
kill -CONT <PID>
kill <PID>
```

## Author

Karim Shaban Eid

## License

MIT, see the LICENSE file.
