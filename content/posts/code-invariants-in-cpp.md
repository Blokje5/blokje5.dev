---
draft: false
date: 2026-07-15T13:40:20+02:00
title: "Code invariants in C++"
tags: ["cpp", "assembly", "compilers", "clang"]
abstract: "C++ (and C) get a bad reputation for undefined behaviour. Under undefined behaviour the programming specification doesn't mandate any behaviour, so the compiler is free to decide what the program does. This can lead to serious issues, such as critical security flaws or segfaults. But it also enables performance optimisations that are not possible in languages that enforce runtime checks to prevent undefined behaviour. In this post I will give some examples on how you can influence the compiler to optimise the code, while still maintaining certain invariants (e.g. x > 0) for the code"
---

[SECTION 1 TODO: Link Heartbleed, Link Legend of Zelda video. I should also expand on other languages + add a section on observable behaviour; DONE:  Additionally why does UB exist https://en.algorithmica.org/hpc/compilation/contracts/ is relevant to add.]
What is Undefined Behaviour (UB)? UB occurs when a program contains code for which the programming specification doesn't mandata what the resulting behaviour is. The compiler is therefore free to decide what happens. Examples
of UB (in C and C++) include integer overflows, dividing an integer by zero, dereferencing a null pointer, dangling pointers, indexing an array beyond it's bounds and data races. Most of these can lead to unexpected and undesirable behaviour. Indexing an array beyond its bounds can lead to a reading data beyond it's limits, which can have serious security consequences. For example Heartbleed abused the fact that the OpenSSL TLS module trusted the passed length field and allowed for reading private keys, session cookies, etc. as there was nothing preventing an out-of-bound read. On the lighter side UB has also lead to more humerous examples. For example, speed runs of the Legend of Zelda: Ocarina of Time rely on dangling pointers: the game still holds pointers to entities that get overwritten with different data. The player base has figured out ways to fill the dangling pointer with data that allows the player to directly teleport to the end credits.

UB can lead to some very surprising results. However, UB also has some advantages: The compiler is free to define what happens. A simple example:

```c++
int f(int* p) {
    int x = *p; // Undefined Behaviour

    if (!p) return 0;

    return x;
}
```

In the above example undefined behaviour would occur if `p` is null. The compiler is therefore free to decide what to do, and often the compiler chooses to assume that no null pointer dereference can occur (it would crash the program if it does). The compiler is therefore also free to optimise the branch away.

If we analyze this program in C++ with optimisations enabled (> -O2) this is the [resulting assembly](https://godbolt.org/z/c8TvMM5P9):

```asm
f(int*):
        mov     eax, DWORD PTR [rdi]
        ret
````

Compare that to the [result without optimisations](https://godbolt.org/z/GPWdvsoq6):

```asm
f(int*):
        push    rbp
        mov     rbp, rsp
        mov     QWORD PTR [rbp-24], rdi
        mov     rax, QWORD PTR [rbp-24]
        mov     eax, DWORD PTR [rax]
        mov     DWORD PTR [rbp-4], eax
        cmp     QWORD PTR [rbp-24], 0
        jne     .L2
        mov     eax, 0
        jmp     .L3
.L2:
        mov     eax, DWORD PTR [rbp-4]
.L3:
        pop     rbp
        ret
```

The compiler can remove the entire branch as the instruction before triggers UB if the branch would be true. Given that in UB the compiler is free to decide what to do, it decided the best course of action was to assume it can never occur.

So why does UB exist in programming specifications? Some code will almost always be an unintentional bug: division by zero for example. Division by zero will lead to the CPU triggering a hardware trap (captured as FPE_INTDIV in Linux). Dereferincing a null pointer will lead to a dereference of memory adress 0, which will (eventually) cause a SIGSEGV error from linux. A compiler could have introduced fallback behaviour for these constructions (e.g. returning 0 when dividing by zero), but in the end this leads to a hidden bug (and non-obvious outcomes). Additionally, the fallback behaviour incurs overhead. Historically, compiler implementations also handled hardware implementation differences as undefined behaviour. For example, signed overflow behaviour could lead to a hardware trap or wrapping could be handled by the hardware. Therefore, signed overflow is UB. While programming specifications also include the concept of implementation-defined behaviour, that also implies the behaviour is fully documented for all hardware the compiler targets and therefore is way more complex to achieve.

[SECTION 2 TODO: link contract programming, make a simple example case e.g. with length of array, maybe the Photon Databricks Paper example of compute kernels, worth mentioning: https://en.cppreference.com/cpp/numeric/simd]
However, while this optimisations can be exploited for performance gains, they do risk program crashes or worse. This is obviously undesirable and a large reason why modern languages have decided to move away from UB and instead let the compiler add guards, such as bound checking of arrays, into the language. However, this does come at the cost of potentially decreased performance. E.g. Java always has to perform null checks to ensure any access to an null object leads to a safe NullPointerException (instead of e.g. a program crash).

Ideally we would love to be able to determine beforehand if our program would be able to reach a state where undefined behaviour would be triggered. E.g. if we could ensure our function is never called with a null pointer we can safely optimise all guards away without worrying that we ever crash the program. The good news: we can achieve this (or come close to achieving this) using a technique called contract programming.

Contract programming treats the relationship between a function and it's caller as a formal relationship. The caller is expected to respect certain invariants (e.g. never call a function with a null pointer, or ensure that all passed integers are positive). But assuming these invariants holds is obviously gonna lead to bugs when the caller isn't aware of the contract.

[Section 3 Assert Assume Example, make it a step by step example (is this to complex though)]
So instead we can write code that asserts on these invariants. As an example let's take a look at a simple function:

```c++
int bucket(int x) {
    return x % 16;
}
```

This code simply buckets an integer. Variations of this code can be found e.g. in Radix Sort, Sharding algorithms, indexing files, etc. There are a few issues with this simple snippet right now:

1. Divide by zero is UB (and most likely the compiler asusmes it will be not equal to 0).
2. Dividing by negative number is a separate case that the compiler needs to deal with. C++ has a "truncate to zero behaviour" where negative numbers are rounded up towards zero (e.g. -7 % 2 = -3, unrounded values -3.5).

Probably the intent of the creator of the function here is to support only positive numbers.

The first improvement we can do is to ensure the contract is explicit.

```c++
int bucket(int x) {
    assert(x > 0);
    return x % 16;
}
```

The code now has a way to prevent the input and output from being mismatched given that we are running on a build that has assertions enabled. It provides a clear
contract to the caller: x should be greater than zero.

[Compiling that code](https://godbolt.org/z/YMPsoqf5f) would give the following assembly:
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

The algorithm in assembly essentially calculates a bias (0 for postive numbers, 15 for negative numbers) using a branchless algorithm as C++ has to truncate towards zero.
The bias is then added to the value, anded with 15 and substracted from the remaining value, which should give the modulo.

To translate the assembly line by line:
1. Load the x value into the edx register
2. Shift edx right by 31 bits, filling edx with the sign bit, all zeroes for non-negative x, all 1 for negative x.
3. Shift right again, but doing a logical right shift of 28, leaving 4 bits set and the rest all zeroes. This calculates the bias (15 for negative numbers)
4. Lea (load effective address) is used as a trick for addition by the compiler here. lea can add two numbers and store it in a register in a single instruction, otherwise an add and mov instruction would be needed. In this case it adds the lower 32-bit parts (rdi and rdx) of the numbers we computed before. This adds the bias to the original number, which is what we are interested in.
5. Next the result of the addition is ANDed with the bias (e.g. for negative numbers (x + 15) & 15)
6. Subtract the bias again (which was calculated and stored in edx)

This is a lot of instructions to deal with negative numbers (and C++'s behaviour to truncate to zero). But our intent was to make sure that the caller would only pass non-negative values.

There are two problems:
1. The contract is only enabled when assertions are enabled.
2. The compiler is not aware of the contract.


[TODO think were to place this discusssion section]
For the first problem it depends on how much controle you have over the caller. Are you developing an internal library? If so most likely it is feasable to run
exhaustive testing on assert builds (using techniques such as Property Based Testing and Fuzzing) to validate that no input to the program leads to an invalid contract
with the function.

But if you are developing an external library? Honestly, this might not be the right approach. You will move the responsibility of validation to other engineers who might not be aware of the need to validate all inputs via assertion builds.
And keeping assertions on negates all the performance benefits, it just introduces a runtime safety check.

Note that for the first we could also signal the intent by using unsigned integers. This would also provide the right hints to the compiler.
The problem is a bit contrived in that sense, but e.g. you can imagine a situation where the input type is given as an integer and you don't want to cast the integer to an unsigned int.

To signal the intent to the compiler we can use a new attribute in C++ (since C++ 23): [assume](https://en.cppreference.com/cpp/language/attributes/assume):

```c++
int bucket(int x) {
    assert(x > 0);
    [[assume(x > 0)]];
    return x % 16;
}
```

As stated in the documentation this does exactly what we intend: It provides hints to the compiler that it can assume x > 0 and use that information to potentially optimise the code.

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

Now we can actually use the regular modulo calculation: AND the number with the bias directly. We don't have to deal with C++'s truncation towards zero and the compiler is now assuming no negative numbers will be passed.

We can see the impact using a benchmark. The example below uses the [Google C++ Benchmark library](https://github.com/google/benchmark):


```c++
#include <benchmark/benchmark.h>
#include <cassert>

int bucket1(int x) { return x % 16; }

int bucket2(int x) {
  assert(x > 0);
  return x % 16;
}

int bucket3(int x) {
  assert(x > 0);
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
