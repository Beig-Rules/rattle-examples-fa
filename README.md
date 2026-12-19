# 🐍 Rattle by Example — مثال‌های Rattle

**Small, contract-first samples for [Rattle](https://github.com/anthropics/rattle), Anthropic's Rust-like verified language — with Persian/English explanations.**

[![Latest release](https://img.shields.io/github/v/release/Beig-Rules/rattle-examples-fa)](https://github.com/Beig-Rules/rattle-examples-fa/releases/latest)
[![License: MIT](https://img.shields.io/badge/license-MIT-green.svg)](LICENSE)
[![Stars](https://img.shields.io/github/stars/Beig-Rules/rattle-examples-fa?style=social)](https://github.com/Beig-Rules/rattle-examples-fa)

> [!WARNING]
> **Honest status.** Rattle is a research preview: not maintained, not security
> audited, x86-64 Linux only, no release binaries. Bootstrapping its compiler
> takes 4–6 hours on 12 cores with 32 GiB of memory — more than our machine
> has — so **these examples were not compiled or proved by us**. Their syntax
> follows upstream's own guide and agent skill at commit `3237c1496bb7`
> (17 Dec 2026), and every pattern is traced to its upstream source in each
> example's README. If you have a machine that can build Rattle, building
> these and reporting the open goals is the most valuable contribution here.

Rattle looks like Rust, but functions carry `requires` / `ensures` contracts
written in AnTT, a proof assistant. The compiler turns contracts into proof
obligations and carries the guarantee down to the executable's bytes. These
examples keep the code tiny so the contract is the interesting part.

## Examples

| # | Example | Contract idea |
|---|---|---|
| 01 | [Saturating addition](examples/01-saturating-add) | Result equals a mathematical model; overflow saturates |
| 02 | [Binary search](examples/02-binary-search) | Sortedness precondition; hit/miss postconditions |
| 03 | [Persian digit conversion](examples/03-fa-digit) | Codepoint ranges pinned on both sides |
| 04 | [Jalali leap year](examples/04-jalali-leap) | Calendar rule as a spec function (1403 leap, 1404 not) |

Each example is a crate in upstream's layout: `src/lib.rt` (code + contracts),
`specs/Lib.antt` (the mathematical vocabulary), `proofs/` (tactic + invariants),
`BUILD.bazel`.

## Building (on a suitable machine)

You need x86-64 Linux with AVX2, 16 GiB of memory to use the compiler and
32 GiB + rustup to bootstrap it, gcc, and Bazelisk installed as `bazel`.
Upstream's exact commands:

```sh
git clone https://github.com/anthropics/rattle
cd rattle/rattle
(cd ../antt && rustup target add x86_64-unknown-linux-musl)
./bootstrap.sh        # 4-6 hours on 12 cores; result in build/rattle
```

Then clone this repo next to it, adjust the `local_path_override` path in
`MODULE.bazel` if needed, and build an example (building also verifies it):

```sh
bazel build //examples/01-saturating-add:saturating_add
bazel run //examples/02-binary-search:binary_search.dev   # incremental checking
```

## مثال‌ها به فارسی

Rattle زبان تازه‌ی Anthropic است: شبیه Rust، ولی برای هر تابع قرارداد
(`requires` و `ensures`) می‌نویسی و کامپایلر با اثبات ریاضی ثابت می‌کند برنامه
دقیقاً همان کار را می‌کند. این ریپو چهار مثال کوچک دارد: جمع اشباعی، جستجوی
دودویی، تبدیل رقم فارسی و سال کبیسه‌ی جلالی؛ توضیح هر قرارداد به فارسی و
انگلیسی کنار خودش است. صادقانه بگوییم: کامپایلر Rattle برای ساخته‌شدن
۳۲ گیگ رم می‌خواهد و روی ماشین ما ساخته نشده، پس مثال‌ها هنوز کامپایل و
اثبات نشده‌اند؛ سینتکسشان از گاید و اسکیل رسمی خود پروژه برداشته شده است.

---

© 2026 [Beig-Rules](https://github.com/Beig-Rules) — follow for more Persian/RTL and local-first tools ⭐
© ۲۰۲۶ [Beig-Rules](https://github.com/Beig-Rules) — برای ابزارهای فارسی/RTL بیشتر فالو کنید ⭐


📚 **Full A-to-Z guide:** [awesome-rattle — Rattle programming language guide (contracts, AnTT proofs, EN/FA)](https://github.com/Beig-Rules/awesome-rattle) — 12 chapters on Rattle contracts, proofs, AnTT, use cases and project ideas (EN + فارسی).
