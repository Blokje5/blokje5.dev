---
draft: true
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

So instead we can write code that asserts on these invariants:

```c++
void SquareRootArray(int32_t* input, int32_t* out, std::size_t len) {
    assert(len(input) = len)
    assert(len(output) = len)
    for (std::size_t i = 0; i < len; i++) {
        out[i] =
    }
}
```
