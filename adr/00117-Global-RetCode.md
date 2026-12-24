# 00117 Global: RetCode

Date: 2026-12-24
Tags: ret, errors, framework, mcp
Maintainers: Igor Korsukov

## Status: Proposed

## Context

`Ret` used to carry an integer code. The ranges of those integers lived in `muse::Ret::Code`. That enum is part of Muse Framework, and the framework is shared by MuseScore Studio, Audacity, and other products. The enum still named product modules: `NotationFirst`, `ConverterFirst`, `EngravingFirst`, `ProjectFirst`, `MuseSoundsFirst`.

A new module had to take a range from that list. Playback needed codes, and `Ret::Code` had no `PlaybackFirst`. Adding the range in the framework would have made every product inherit a MuseScore module. Leaving the ranges in documentation would have left the next module to guess the last used number. A shared application header, or a registration step at startup, would have pulled product modules toward one global place.

The integer was also a weak identity. A caller that needed to branch switched on the number. The text lived somewhere else, often in a `switch` inside `make_ret`. MCP sends `ret.toString()` to the model. A failed command with no text arrives as `"[3] "`. The model cannot tell what `"[3] "` means: the number is an internal code, and the description is empty. A bare code such as `NotAllowed` also does not say whether the project is closed or nothing is selected. ADR 00113 and ADR 00116 need a failed command to carry that reason.

`Ret::code()` returns the code by value. A code is copied, compared, logged, and serialized. The identity has to stay cheap to copy.

## Decision

A result code is a `RetCode`. Its identity is the string `"module/key"`, for example `"playback/not-inited"`. The module name is the range. The framework does not assign numbers to product modules.

`RetCode` stores that string in a fixed buffer of 64 characters. Copying a code does not allocate. `module()` and `key()` are views into that buffer. The module and the key are both required, and neither may contain `/`. A code longer than the buffer is rejected.

Success is the key `success`. The framework codes live in the `global` module: `global/success`, `global/not-allowed`, `global/cancel`, and the rest of the former coarse integers. A module declares its own codes in its own header.

A `Ret` carries a `RetCode` and a `TranslatableString`. The code is the stable identity. The text is the description a user or a model can read. Standard results such as `NotAllowedRet` keep the code and the text together.

Integer codes remain available while `MUSE_MODULE_GLOBAL_RETCODE_AS_INT` is on. A new code may also carry the old integer, so existing call sites can keep comparing numbers during the transition. The string is the identity of a new code. An integer-only code is still accepted from old data: `fromString` reads both `"9"` and `"playback/not-inited"`.

## Consequences

* A module can add a code without editing `muse::Ret::Code` and without choosing a free integer.
* Logs, msgpack, and MCP see `"playback/not-inited"` instead of a product-specific number.
* `Ret::code()` stays a cheap value. The 64-character limit is part of the type.
* Two string codes are equal when their `"module/key"` values are equal.
* The code and the description can be declared together. A module no longer needs a separate `switch` whose only job is to recover the text.
* Old integer checks keep working while the compatibility option is on. New code should compare `RetCode` values, or the string form.
* Framework headers no longer need a new range for each product module. The old ranges stay only as long as the integer compatibility layer stays.

## Alternatives

Keep integer ranges, close the framework enum at `CodeLast = 10000`, and let each module compute `Last + offset + local`. Not taken. The range is still a number that someone has to reserve, and two modules can pick the same offset.

Store `module` and `key` as two `std::string` values. Not taken. `Ret::code()` returns by value, and a string longer than the small-string buffer allocates on every copy.

Store two fixed arrays, one for the module and one for the key. Not taken. The identity on the wire and in the log is one string, `"module/key"`. One buffer keeps that form and one length limit.

Hold `std::string_view` into static literals. Not taken. `fromString`, msgpack, and `QVariant` must own the characters after the source string is gone.

Use the English text as the code. Not taken. The text is a description and may be translated. The code has to stay stable.

Register ranges at application startup, or put them in a shared application module. Not taken. A reusable engine would then depend on that application module.

Follow `std::error_code` and `std::error_category`. Not taken. That keeps a category plus an integer, and the integer still needs a home.

## Implementation

`RetCode` is declared in `muse/framework/global/types/ret.h`.

```cpp
ret_decl Ret ret(RetCode("playback", "not-inited"), TranslatableString("playback", "Not inited"));
```

The same code can be written as one string:

```cpp
RetCode code("playback/not-inited");
```

A standard failure already has both parts:

```cpp
return NotAllowedRet;
```
