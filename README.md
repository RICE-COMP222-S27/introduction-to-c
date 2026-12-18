# Exercises

## C Survival Skills (Part 1)

This exercise builds on the information in the "C Survival Skills,
Part 1" section of the tutorial page.
You may want to refer back to that section as you work on this
exercise.

### Survival Skills Exercise #1

Type or copy-and-paste the following small program source code into a
new file in your editor. Name your program file `silly.c`. Then save the
file and compile and run it.

```
     #include <stdio.h>

     int
     main(void)
     {
             printf("Isn't this a silly program?\n");
             return (0);
     }
```

## C Fundamentals

These exercises build on the information in the "Some C Fundamentals"
section of the tutorial page.
You may want to refer back to that section as you work on these
exercises.

### Fundamentals Exercise #1

Write a recursive factorial function `fact_rec()`.

We have provided test code for you (shown below) in the file named
[fact_rec.c](fact_rec.c).

```
     #include <stdio.h>

     /* Put your function here. */

     int
     main(void)
     {
             int n = 5;

             printf("Factorial of %d is %d.\n", n, fact_rec(n));
             return (0);
     }
```

Compile and run your resulting code several times to make sure it
works with different values of `n`. Nothing yet lets you supply `n`
when you run the program; reading input is the subject of a later
tutorial. For now, edit the `int n = 5;` line in `main()` and recompile
between runs.

### Fundamentals Exercise #2

Write a recursive program for multiplying two non-negative numbers
using only addition.

Name your program file `mult_rec.c`.

### Sample Solutions

1. [fact_rec.c](https://www.clear.rice.edu/comp222/laboratories/lab01/fact_rec.c)
2. [mult_rec.c](https://www.clear.rice.edu/comp222/laboratories/lab01/mult_rec.c)

## Loop-based Programming

These exercises build on the information in the "Alternative:
Loop-based Programming" section of the tutorial page.
You may want to refer back to that section as you work on these
exercises.

### Loop Exercise #1

Write a for-loop factorial function `fact_for()` and a
while-loop version `fact_while()`.

We have provided test code for you (shown below) in the file named
[fact_loop.c](fact_loop.c).

```
     #include <stdio.h>

     /* Put your functions here. */

     int
     main(void)
     {
             int n = 5;

             printf("Factorial of %d is %d = %d.\n", n, fact_for(n), fact_while(n));
             return (0);
     }
```

Compile and run your resulting code several times to make sure it
works with different values of `n`. Nothing yet lets you supply `n`
when you run the program; reading input is the subject of a later
tutorial. For now, edit the `int n = 5;` line in `main()` and recompile
between runs.

### Loop Exercise #2

Write a loop-based program for multiplying two non-negative numbers
using only addition.

Name your program file `mult_loop.c`.

### Sample Solutions

1. [fact_loop.c](https://www.clear.rice.edu/comp222/laboratories/lab01/fact_loop.c)
2. [mult_loop.c](https://www.clear.rice.edu/comp222/laboratories/lab01/mult_loop.c)

## C Survival Skills (Part 2)

These exercises build on the information in the "C Survival Skills,
Part 2" section of the tutorial page.
You may want to refer back to that section as you work on these
exercises.

### Survival Skills Exercise #2

Look at the online Unix manual page for a C library function. For
example, try:

```
     man strcpy
```

or

```
     man fprintf
```

Sometimes, a command in the Unix shell uses the same name as C uses
for a function, and `man` finds the shell-version by default.  So, you
can also specify which *section* of the manual to look in, such
as:

```
     man 3 printf
```

Section 3 of the Unix manual contains documentation on general
programming library functions, and section 1 of the Unix manual
contains documentation on standard Unix shell commands.

You may sometimes notice some (usually small) differences between the
manual pages on different Unix machines, because they are running
slightly different Unix versions (all CLEAR servers are supposed to be
running the same version of Unix).  Similarly, if you search the web
for man pages, you may also see slight differences, as they are from
various Unix versions.

### Survival Skills Exercise #3

Read the RETURN VALUE section of `man 3 printf`. It documents
something about `printf()` that you have not needed until now: like
any other function, it returns a value, and that value is useful.

Using what you find there, write a program named `printf_count.c` that
prints the message from Survival Skills Exercise #1 and then reports
how many characters that message contained. Do not count the
characters yourself, and do not write the number into your program;
let `printf()` tell you.

Start from a copy of the program you wrote for that exercise, so the
message is identical, and leave `silly.c` itself unchanged:

```
     cp silly.c printf_count.c
```
