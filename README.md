# 🐍 Rattle by Example — مثال‌های Rattle

**Small, contract-first samples for [Rattle](https://github.com/anthropics/rattle), Anthropic's Rust-like verified language — with Persian/English explanations.**

[![Latest release](https://img.shields.io/github/v/release/Beig-Rules/rattle-examples-fa)](https://github.com/Beig-Rules/rattle-examples-fa/releases/latest)
[![License: MIT](https://img.shields.io/badge/license-MIT-green.svg)](LICENSE)
[![Stars](https://img.shields.io/github/stars/Beig-Rules/rattle-examples-fa?style=social)](https://github.com/Beig-Rules/rattle-examples-fa)
[![Prove examples](https://github.com/Beig-Rules/rattle-examples-fa/actions/workflows/prove.yml/badge.svg)](https://github.com/Beig-Rules/rattle-examples-fa/actions/workflows/prove.yml)
[![Proved examples](https://img.shields.io/badge/proved%20examples-7-brightgreen.svg)](#examples)

> [!WARNING]
> **Honest status.** Rattle is a research preview: not maintained, not security
> audited, x86-64 Linux only, and upstream publishes no binaries (bootstrapping
> takes 4–6 hours on 12 cores with 32 GiB). On 2026-12-19 **all seven examples
> were compiled and proved** (CI re-proves them on every push and weekly) (`--proved`, verdict + exit 7) on a 4-core/7 GiB
> VM using the unofficial [rattleup](https://github.com/mikamika06/rattleup)
> prebuilt toolchain (upstream commit `3237c1496bb7`, checksums verified;
> compiler binary itself unverified, library proofs taken on trust from that
> build). Full log: [research/compile-log.md](research/compile-log.md).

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
| 05 | [Ledger core](examples/05-ledger-core) | Balance never negative; money conserved |
| 06 | [Overflow-safe digit parser](examples/06-safe-parser) | Inputs/outputs range-pinned; cannot overflow |
| 07 | [Jalali date validity](examples/07-jalali-date) | Month lengths + Esfand leap rule as a model |

Each example is a crate: `src/main.rt` (contract functions + a test `main` that exits 7),
`specs/Lib.antt` (the mathematical vocabulary), `proofs/` (tactic + invariants),
`BUILD.bazel`.

## Building & proving (the easy way: rattleup)

On x86-64 Linux with AVX2, the unofficial
[rattleup](https://github.com/mikamika06/rattleup) release packages a prebuilt
compiler + recorded library proofs, so no 32 GiB bootstrap is needed:

```sh
curl -fsSL https://raw.githubusercontent.com/mikamika06/rattleup/main/install.sh | sh
export PATH="$HOME/.rattle/bin:$PATH"
rattle-run --proved examples/01-saturating-add
rattle-run --proved --name binary_search examples/02-binary-search
rattle-run --proved examples/03-fa-digit
rattle-run --proved examples/04-jalali-leap
# each prints nothing and exits 7: proved, and the test in main passed
```

(The `| sh` installer verifies the archive checksum; we downloaded and
checked it manually instead — see [research/compile-log.md](research/compile-log.md).
Bootstrapping from upstream source remains the from-scratch route:
`anthropics/rattle`, `rattle/bootstrap.sh`, 4–6 hours on 12 cores / 32 GiB.)

## مثال‌ها به فارسی

Rattle زبان تازه‌ی Anthropic است: شبیه Rust، ولی برای هر تابع قرارداد
(`requires` و `ensures`) می‌نویسی و کامپایلر با اثبات ریاضی ثابت می‌کند برنامه
دقیقاً همان کار را می‌کند. این ریپو هفت مثال کوچک دارد: جمع اشباعی، جستجوی
دودویی، تبدیل رقم فارسی، سال کبیسه‌ی جلالی، هسته‌ی دفترکل (موجودی منفی
نمی‌شود)، پارسِر امن ارقام و اعتبار تاریخ جلالی؛ توضیح هر قرارداد به فارسی و
انگلیسی کنار خودش است. هر هفت مثال در ۱۹ دسامبر ۲۰۲۶ با تولچین آماده‌ی
غیررسمی rattleup کامپایل و اثبات شدند و CI هر هفته دوباره اثباتشان می‌کند.

---

© 2026 [Beig-Rules](https://github.com/Beig-Rules) — follow for more Persian/RTL and local-first tools ⭐
© ۲۰۲۶ [Beig-Rules](https://github.com/Beig-Rules) — برای ابزارهای فارسی/RTL بیشتر فالو کنید ⭐
