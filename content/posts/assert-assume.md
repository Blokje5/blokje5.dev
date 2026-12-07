---
draft: false
date: 2026-07-15T13:40:20+02:00
title: "Signaling intent to the compiler using [[assume]] in C++"
tags: ["cpp", "assembly", "compilers", "gcc"]
abstract: "C++ (and C) get a bad reputation for undefined behaviour. Under undefined behaviour the programming specification doesn't mandate any behaviour, so the compiler is free to decide what the program does. This can lead to serious issues, such as critical security flaws or segfaults. But it also enables performance optimisations that are not possible in languages that enforce runtime checks to prevent undefined behaviour. In this post I will give some examples on how you can influence the compiler to optimise the code, while still maintaining certain invariants (e.g. x > 0) for the code"
---

## Introduction

In this blogpost I will walk through an example of using the [[assume]] attribute (introduced in C++23) to signal the correct intent to the compiler. This is great in combination with assert. You can validate in an assert build
that certain code paths aren't exercised and use assume to signal to the compiler that it can make certain assumptions (and optimise the code). I'll walk through the generated assembly along the way to show you the impact of these optimisations.

As an initial example we will walk through a case where code is compiled that ends up dealing with negative numbers, while the programmer intended for a domain of all positive numbers. By adding the right constraints the compiler can optimise the code more.

> All examples have been compiled with Compiler Explorer using GCC.


## Code Invariants

Code aims to solve a problem. Our goal as programmers is to solve the problem with our code. Often however, we intend for our code to have certain invariants in place. We make assumptions about the possible input and what domain they come from. This is a very important
concept in code. Having our invariants clearly expressed in code makes it clear to the caller under what circumstances this code can be used, what valid input looks like, and what the expected outcome is. Additionally, it guards against incorrect usage of the function. Not having these invariants in place creates functions that are easy to misuse. At best this is a nuisance for the caller, at worst a source of security vulnerabilities. Think e.g. reading beyond the range of an array because the length is an unvalidated user-specified parameter.

As an (slightly contrived) example let's take a look at a simple function:

```c++
int bucket(int x) {
    return x % 16;
}
```

This code simply buckets an integer. Variations of this code can be found e.g. in Radix Sort, Sharding algorithms, indexing files, etc.

There are a few issues with this simple snippet right now. The main issue is the "truncate to zero behaviour"  C++ has to deal with if the x is negative. Negative numbers are rounded up towards zero (e.g. -7 / 2 = -3, unrounded values -3.5). The programmer probably intended for the domain to be all positive numbers (that fit in an int) as it often doesn't make sense to bucket a negative value. But right now nothing expresses this invariant.

Let's remedy this. We should be able to express our invariants. We are gonna achieve this (or come close to achieving this) using a technique called [contract programming](https://en.wikipedia.org/wiki/Design_by_contract).

[Contract programming](https://en.wikipedia.org/wiki/Design_by_contract) treats the relationship between a function and its caller as a formal relationship. The caller is expected to respect certain invariants (e.g. never call a function with a null pointer, or ensure that all passed integers are positive). But assuming these invariants hold is obviously gonna lead to bugs when the caller isn't aware of the contract. So instead we can write code that asserts on these invariants.

Probably the intent of the creator of the function here is to support only positive numbers. So let's ensure our code creates an invariant for the caller. The caller should be aware of any issues in their call to the function.
One of the classical ways to achieve this is to use assertions. Let's ensure the contract is explicit:

```c++
int bucket(int x) {
    assert(x >= 0);
    return x % 16;
}
```

The code now has a way to prevent the input and output from being mismatched given that we are running on a build that has assertions enabled. It provides a clear contract to the caller: x should be greater than zero. If assertions are enabled (Debug builds by default), the compiler would insert a check for x >= 0. This is a runtime check that adds overhead to the execution of the function.

## Is that all?

[Compiling that code](https://godbolt.org/z/cYh85YK3a) would give the following assembly (with -DNDEBUG so assertions are disabled):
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
The bias is then added to the value, anded with 15 and subtracted from the remaining value, which should give the modulo.

To translate the assembly line by line:
1. Load the x value into the edx register from the edi register.
2. Shift edx right by 31 bits, filling edx with the sign bit, all zeroes for non-negative x, all 1 for negative x.
3. Shift right again, but doing a logical right shift of 28, leaving 4 bits set and the rest all zeroes. This calculates the bias (15 for negative numbers)
4. Lea (load effective address) is used as a trick for addition by the compiler here. lea can add two numbers and store it in a register in a single instruction, otherwise an add and mov instruction would be needed. In this case it adds the lower 32-bit parts (edi and edx) of the numbers we computed before. This adds the bias to the original number, which is what we are interested in.
5. Next the result of the addition is ANDed with the mask (e.g. for negative numbers (x + 15) & 15)
6. Subtract the bias again (which was calculated and stored in edx)

This is a lot of instructions to deal with negative numbers (and C++'s behaviour to truncate to zero). But our intent was to make sure that the caller would only pass non-negative values. There is a big problem: the compiler is not aware of the contract. Part of that is because we compiled with `-DNDEBUG` so the assertion is removed. The [same assembly with -DNDEBUG absent](https://godbolt.org/z/aW4jzrWbr) removes the assembly lines related to dealing with negative numbers:

```asm
.LC0:
        .string "int bucket(int)"
.LC1:
        .string "/app/example.cpp"
.LC2:
        .string "x >= 0"
"bucket(int)":
        test    edi, edi
        js      .L7
        mov     eax, edi
        and     eax, 15
        ret
.L7:
        push    rax
        mov     ecx, OFFSET FLAT:.LC0
        mov     edx, 4
        mov     esi, OFFSET FLAT:.LC1
        mov     edi, OFFSET FLAT:.LC2
        call    "__assert_fail"
```

Now the compiler can actually use the regular modulo calculation: AND the number with the mask directly. There is no need to deal with C++'s truncation towards zero and the compiler is now assuming no negative numbers will be passed.
The cost is clear though: There is a guard that tests (in runtime) whether x >= 0 and if the test fails, calls `__assert_fail`. There is a reason assert builds are often CI-only: they help guard against incorrect calls of certain functions but the cost in production is heavy.
It would lead to similar performance costs languages like Java pay for e.g. no nil pointer dereferences (i.e. always guarding against nil).

Ideally we need a mechanism to signal our contract to the compiler without having to add a guard at runtime. Assuming we use our assertion builds to ensure our code respects the contract, there is no need to have them enabled in production.
But the compiler still needs some help. That is why we can use a new attribute in C++ (since C++ 23): [assume](https://en.cppreference.com/cpp/language/attributes/assume).

```c++
int bucket(int x) {
    assert(x >= 0);
    [[assume(x >= 0)]];
    return x % 16;
}
```

As stated in the documentation this does exactly what we intend: It provides hints to the compiler that it can assume x >= 0 and use that information to potentially optimise the code. It helps signal our intent, even if the assertions are disabled.

This would return the [following assembly](https://godbolt.org/z/nE6E6Kboc):

```asm
bucket(int):
        mov     eax, edi
        and     eax, 15
        ret
```

As you can see `bucket(int)` now uses the same modulo strategy as with the assertions build, but without the runtime guard and associated overhead. This does have a side effect: calling the function with negative numbers now becomes undefined behaviour. Our asserts should guard against that: running the build with asserts enabled (in e.g. CI) to help catch incorrect calls of the function early and guard at the boundaries.

> For the bucket function we could also signal the intent by using unsigned integers. This would also provide the right hints to the compiler. The problem is a bit contrived in that sense, but e.g. you can imagine a situation where the input type is given as an integer and you don't want to cast the integer to an unsigned int.

Before C++ 23 you would have to rely on clang's `__builtin_assume` function or build an equivalent yourself:

```c++
void assume(bool pred) {
    if (!pred)
        __builtin_unreachable();
}
```




## Benchmarking

We can see the impact of assume using a benchmark. The example below uses the [Google C++ Benchmark library](https://github.com/google/benchmark) to benchmark 3 versions of the same code:

```c++
#include <benchmark/benchmark.h>
#include <cassert>

int bucket1(int x) { return x % 16; }

int bucket2(int x) {
  assert(x >= 0);
  return x % 16;
}

int bucket3(int x) {
  [[assume(x >= 0)]];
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

> Note that you have to be careful in writing the benchmark loop. It is very easy for the compiler to hoist the computation out of the loop.

For example results, this is what I got running these tests on an Ubuntu VM in AWS (assertions enabled):

> This was the CMake configuration: `cmake -B build -DCMAKE_BUILD_TYPE=RelWithDebInfo -DCMAKE_CXX_FLAGS_RELWITHDEBINFO="-O2 -g"`

```console
Running ./build/benchmarkTests
Run on (36 X 3417.48 MHz CPU s)
CPU Caches:
  L1 Data 32 KiB (x18)
  L1 Instruction 32 KiB (x18)
  L2 Unified 1024 KiB (x18)
  L3 Unified 25344 KiB (x1)
Load Average: 0.05, 0.18, 0.15
***WARNING*** Library was built as DEBUG. Timings may be affected.
------------------------------------------------------------------
Benchmark                        Time             CPU   Iterations
------------------------------------------------------------------
BM_Bucket/9                   1.76 ns         1.76 ns    394926764
BM_BucketAssert/9            0.587 ns        0.587 ns   1183165735
BM_BucketAssertAssume/9      0.587 ns        0.587 ns   1193332334
```

A noticeable impact for using assert & assume. Note that the results of the bucket function with `assert` is the same as the assume function if assertions are enabled.

That is due to two effects: The compiler uses the fact that the assertion is in-place to optimise the rest of the code & we run the code with only positive numbers, so the Branch Predictor is able to make perfect predictions.
You can see this by looking at the generated ASM for the benchmark (of the bucket2 and bucket3 functions):

```asm
0000000000000270 <_Z7bucket2i>:
 270:	f3 0f 1e fa          	endbr64
 274:	85 ff                	test   edi,edi
 276:	78 06                	js     27e <_Z7bucket2i+0xe>
 278:	89 f8                	mov    eax,edi
 27a:	83 e0 0f             	and    eax,0xf
 27d:	c3                   	ret
 27e:	50                   	push   rax
 27f:	48 8d 0d 00 00 00 00 	lea    rcx,[rip+0x0]        # 286 <_Z7bucket2i+0x16>
 286:	ba 07 00 00 00       	mov    edx,0x7
 28b:	48 8d 35 00 00 00 00 	lea    rsi,[rip+0x0]        # 292 <_Z7bucket2i+0x22>
 292:	48 8d 3d 00 00 00 00 	lea    rdi,[rip+0x0]        # 299 <_Z7bucket2i+0x29>
 299:	e8 00 00 00 00       	call   29e <_Z7bucket2i+0x2e>
 29e:	66 90                	xchg   ax,ax

00000000000002a0 <_Z7bucket3i>:
 2a0:	f3 0f 1e fa          	endbr64
 2a4:	89 f8                	mov    eax,edi
 2a6:	83 e0 0f             	and    eax,0xf
 2a9:	c3                   	ret

```

We can see that the assembly for bucket2 includes a test condition. But if we run all iterations with x > 0 the branch predictor will quickly learn the correct condition
and the speculative execution will default to the correct path. If we run a release build, the results of the benchmark differ:

```console
Running ./rel/benchmarkTests
Run on (36 X 1672.43 MHz CPU s)
CPU Caches:
  L1 Data 32 KiB (x18)
  L1 Instruction 32 KiB (x18)
  L2 Unified 1024 KiB (x18)
  L3 Unified 25344 KiB (x1)
Load Average: 0.18, 0.14, 0.12
------------------------------------------------------------------
Benchmark                        Time             CPU   Iterations
------------------------------------------------------------------
BM_Bucket/9                   1.76 ns         1.76 ns    395915601
BM_BucketAssert/9             1.77 ns         1.77 ns    398023169
BM_BucketAssertAssume/9      0.587 ns        0.587 ns   1187633545
```

In this case, the assertion is no longer enabled, meaning the compiler is no longer able to make the same optimisations for bucket2.

## Conclusion

I hope in this blog post I was able to explain the impact of using `[[assume]]` in C++, and in what cases it does make sense to use.

As always, benchmark and measure the real impact before you make a change to your code.
