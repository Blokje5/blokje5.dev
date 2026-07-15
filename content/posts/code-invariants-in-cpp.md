---
draft: true
date: 2026-07-15T13:40:20+02:00
title: "Code invariants in C++"
tags: ["cpp", "assembly", "compilers", "clang"]
abstract: "C++ (and C) get a bad reputation for undefined behaviour, where the compiler is free to decide what the program does. This can lead to serious issues, such as critical security flaws. But it also enables performance optimisations that are not possible in other languages. In this post I will give some examples on how you can influence the compiler to optimise the code, given certain invariants (e.g. x > 0)."
---
