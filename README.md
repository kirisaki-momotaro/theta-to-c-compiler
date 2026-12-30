# Theta-to-C Compiler

**Technical University of Crete (TUC) · Spring 2022 assignment**<br>
ΠΛΗ 402 · Theory of Computation · [Assignment in Greek](theory2022s-project-v1.pdf)

I built a compiler that reads a program in Theta, the language defined for this assignment, and writes C source code. The repository includes both the original examples and their generated C files.

## One loop in two languages

This loop from the quicksort example moves through an array until it reaches the pivot condition or the upper bound.

[Theta input](correct1.th#L36)

```text
while(a[i] <= a[pivot] and i < high):
```

[Generated C](correct1.c#L48)

```c
while(a[i] <= a[pivot] && i < high){
```

The [Flex lexer](mylexer.l#L44) labels the word `and` as `KW_AND`. The [Bison grammar](myanalyzer.y#L338) combines the expressions on either side and uses the [code generator](cgen.c#L28) to put `&&` between them. The same grammar turns Theta’s loop body into a C block.

## Examples from the lab

- **Quicksort** · [Theta](correct1.th) → [C](correct1.c). The example uses arrays, nested loops, a swap function and recursive calls.
- **Bookstore** · [Theta](correct2.th) → [C](correct2.c). This example shows how `comp` types become C structures. The generated C compiles, but the bookstore program crashes at runtime.

The examples use code provided in the course lab materials. The bookstore example builds on `bookstore.th`.

## Build and translate

Run `make` with Flex, Bison, GCC and the Flex library installed. The [Makefile](Makefile) builds `mycomp`, then translates `correct1.th` and overwrites `correct1.c`.
