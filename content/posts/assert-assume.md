---
draft: false
date: 2026-07-15T13:40:20+02:00
title: "Signaling intent to the compiler using [[assume]] in C++"
tags: ["cpp", "assembly", "compilers", "clang", "gcc"]
abstract: "C++ (and C) get a bad reputation for undefined behaviour. Under undefined behaviour the programming specification doesn't mandate any behaviour, so the compiler is free to decide what the program does. This can lead to serious issues, such as critical security flaws or segfaults. But it also enables performance optimisations that are not possible in languages that enforce runtime checks to prevent undefined behaviour. In this post I will give some examples on how you can influence the compiler to optimise the code, while still maintaining certain invariants (e.g. x > 0) for the code"
---

## Introduction

In this blogpost I will walk through an example of using the [[assume]] attribute (introduced in C++23) to signal the correct intent to the compiler. This is great in combination with assert. You can validate in an assert build
that certain code paths aren't excercised and use assume to signal to the compiler that it can make certain assumptions (and optimise the code). I'll walk through the generated assembly along the way to show you the impact of these optimisations.

As an initial example we will walk through a case where code is compiled that ends up dealing with negative numbers, while the programmer intended for a domain tof all postive numbers. By adding the right constrainst the compiler can optimise the code more.

> All examples have been compiled with Compiler Explorer using GCC. All code has been compiled with -DNDEBUG, which means assertions are disabled.


## Code Invariants

Code aims to solve a problem. Our goal as programmers is to solve the problem with our code. Often however, we intend for our code to have certain invariants in place. We make assumptions about the possible input and what domain they come from. This is a very important
concept in code. Having our invariants clearly expressed in code makes it clear to the caller under what circumstances this code can be used, what valid input looks like, and what the expected outcome is. Additionally, it guards against incorrect usage of the functin. Not having these invariants in place creates functions that are easy to misuse. At best this is a nuisance for the caller, at worst a source of security vulnerabilities. Tthink e.g. reading beyond the range of an array because the length is an unvalidated user-specified parameter.

As an (slightly contrived) example let's take a look at a simple function:

```c++
int bucket(int x) {
    return x % 16;
}
```

This code simply buckets an integer. Variations of this code can be found e.g. in Radix Sort, Sharding algorithms, indexing files, etc.

There are a few issues with this simple snippet right now. The main issue is the "truncate to zero behaviour"  C++ has to deal with if the x is negative. Negative numbers are rounded up towards zero (e.g. -7 / 2 = -3, unrounded values -3.5). The programmer probably intended for the domain to be all positive numbers (that fit in an int) as it often doesn't make sense to bucket a negative value. But right now nothing expresses this invariant.

Let's remedy this. We should be able to express our invariants. We are gonna achieve this (or come close to achieving this) using a technique called [contract programming](https://en.wikipedia.org/wiki/Design_by_contract).

[Contract programming](https://en.wikipedia.org/wiki/Design_by_contract) treats the relationship between a function and it's caller as a formal relationship. The caller is expected to respect certain invariants (e.g. never call a function with a null pointer, or ensure that all passed integers are positive). But assuming these invariants holds is obviously gonna lead to bugs when the caller isn't aware of the contract. So instead we can write code that asserts on these invariants.

Probably the intent of the creator of the function here is to support only positive numbers. So let's ensure our code creates an invariant for the caller. The caller should be aware of any issues in their call to the function.
One of the classical ways to achieve this is to use assertions. Let's ensure the contract is explicit:

```c++
int bucket(int x) {
    assert(x >=  0);
    return x % 16;
}
```

The code now has a way to prevent the input and output from being mismatched given that we are running on a build that has assertions enabled. It provides a clear contract to the caller: x should be greater than zero. If assertions are enabled (Debug builds by default), the compiler would insert a check for x > 0. This is a runtime check that adds overhead to the execution of the function.

## Is that all?

[TODO add a comparison between assertions on and assertions off]

[Compiling that code](https://godbolt.org/z/YMPsoqf5f) would give the following assembly (with -DNDEBUG so assertions are disabled):
```asm
"bucket(int)":
        mov     edx, edi
        sar     edx, 31
        shr     edx, 28
        lea     eax, [rdi+rdx]
        and     eax, 15
        sub     eax, edx
        ret
```

The algorithm in assembly essentially calculates a bias (0 for non-negative numbers, 15 for negative numbers) using a branchless algorithm as C++ has to truncate towards zero.
The bias is then added to the value, anded with 15 and substracted from the remaining value, which should give the modulo.

To translate the assembly line by line:
1. Load the x value into the edx register from the edi register.
2. Shift edx right by 31 bits, filling edx with the sign bit, all zeroes for non-negative x, all 1 for negative x.
3. Shift right again, but doing a logical right shift of 28, leaving 4 bits set and the rest all zeroes. This calculates the bias (15 for negative numbers)
4. Lea (load effective address) is used as a trick for addition by the compiler here. lea can add two numbers and store it in a register in a single instruction, otherwise an add and mov instruction would be needed. In this case it adds the lower 32-bit parts (edi and edx) of the numbers we computed before. This adds the bias to the original number, which is what we are interested in.
5. Next the result of the addition is ANDed with the Mmsk (e.g. for negative numbers (x + 15) & 15)
6. Subtract the bias again (which was calculated and stored in edx)

This is a lot of instructions to deal with negative numbers (and C++'s behaviour to truncate to zero). But our intent was to make sure that the caller would only pass non-negative values. There is a big problem: the compiler is not aware of the contract.

To signal the intent to the compiler we can use a new attribute in C++ (since C++ 23): [assume](https://en.cppreference.com/cpp/language/attributes/assume).

```c++
int bucket(int x) {
    assert(x >=  0);
    [[assume(x > 0)]];
    return x % 16;
}
```

As stated in the documentation this does exactly what we intend: It provides hints to the compiler that it can assume x >= 0 and use that information to potentially optimise the code.

> For the bucket function we could also signal the intent by using unsigned integers. This would also provide the right hints to the compiler. The problem is a bit contrived in that sense, but e.g. you can imagine a situation where the input type is given as an integer and you don't want to cast the integer to an unsigned int.


Before C++ 23 you would have to rely on clang's `__builtin_assume` function or build an equivalent yourself:

```c++
void assume(bool pred) {
    if (!pred)
        __builtin_unreachable();
}
```

This would return the [following assembly](https://godbolt.org/z/8GxzoehM8):

```asm
bucket(int):
        mov     eax, edi
        and     eax, 15
        ret
```

Now we can actually use the regular modulo calculation: AND the number with the mask directly. We don't have to deal with C++'s truncation towards zero and the compiler is now assuming no negative numbers will be passed.

This does have a side effect: calling the function with negative numbers now becomes undefined behaviour. Our asserts should guard against that: running the build with asserts enabled (in e.g. CI) to help catch incorrect calls of the function early and guard at the boundaries.

We can see the impact of assume using a benchmark. The example below uses the [Google C++ Benchmark library](https://github.com/google/benchmark):


```c++
#include <benchmark/benchmark.h>
#include <cassert>

int bucket1(int x) { return x % 16; }

int bucket2(int x) {
  assert(x >=  0);
  return x % 16;
}

int bucket3(int x) {
  assert(x >=  0);
  [[assume(x > 0)]];
  return x % 16;
}

static void BM_Bucket(benchmark::State &state) {
  int x = static_cast<int>(state.range(0));
  for (auto _ : state) {
    benchmark::DoNotOptimize(x);
    x = bucket1(x) + 17;
  }
}

BENCHMARK(BM_Bucket)->Arg(9);

static void BM_BucketAssert(benchmark::State &state) {
  int x = static_cast<int>(state.range(0));
  for (auto _ : state) {
    benchmark::DoNotOptimize(x);
    x = bucket2(x) + 17;
  }
}

BENCHMARK(BM_BucketAssert)->Arg(9);

static void BM_BucketAssertAssume(benchmark::State &state) {
  int x = static_cast<int>(state.range(0));
  for (auto _ : state) {
    benchmark::DoNotOptimize(x);
    x = bucket3(x) + 17;
  }
}

BENCHMARK(BM_BucketAssertAssume)->Arg(9);

BENCHMARK_MAIN();
```

Note that you have to be careful in writing the benchmark loop. It is very easy for the compiler to hoist the computation out of the loop.

For example results, this is what I got running these tests on my Apple M4 Max:


```console
Run on (14 X 24 MHz CPU s)
CPU Caches:
  L1 Data 64 KiB
  L1 Instruction 128 KiB
  L2 Unified 4096 KiB (x14)
Load Average: 2.56, 2.39, 2.77
------------------------------------------------------------------
Benchmark                        Time             CPU   Iterations
------------------------------------------------------------------
BM_Bucket/9                   1.99 ns         1.99 ns    326766303
BM_BucketAssert/9             1.98 ns         1.98 ns    353508721
BM_BucketAssertAssume/9       1.14 ns         1.14 ns    583906900
```

A small but noticable impact.
