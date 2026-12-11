+++
title = "\"Rust is safe\" stops at extern \"C\""
date = 2026-12-08
description = "Rust's guarantees depend on the declarations at the C boundary. The compiler can't check them. Two small bugs show what that means in practice."
+++

Rust is type safe, memory safe and thread safe. But only up to the border with another language. One wrong declaration there breaks the assumptions the compiler builds on -> you get undefined behaviour!

<!-- more -->

> I once helped debug a project that kept triggering a memory fault on the microcontroller. My colleague and I spent hours stepping through it until we found the cause: writing one field of a C struct also overwrote the next one. Someone had updated a third-party header and forgotten the library. Nothing complained, because the linker only sees symbol names, never the contract behind them.

The same happens whenever Rust and C objects are linked together. An `extern "C"` block is a promise the compiler won't (and cannot) check. If it is wrong, everything still builds.

## Two wrong lines

A C sensor driver:

```c
typedef enum { SENSOR_OFF = 0, SENSOR_IDLE = 1, SENSOR_RUN = 2 } sensor_mode_t;

int32_t sensor_mode(void);   /* returns a sensor_mode_t value */
int32_t sensor_read(uint8_t channel, int16_t *out);
```

A hand-written Rust binding:

```rust
#[repr(C)]
pub enum SensorMode { Off = 0, Idle = 1, Run = 2 }

unsafe extern "C" {
    fn sensor_mode() -> SensorMode;
    fn sensor_read(channel: u8, out: *mut i32) -> i32;
}
```

It compiles, links, and the tests may even pass. Both declarations are wrong.

**Bug 1: the integer width.** C writes two bytes, Rust reads four. With the buffer zeroed, positive values come out right, so the tests pass. But in the field the sensor then reports -5, and Rust sees 65531. No crash and no warning. The wrong value goes straight into the control logic.

**Bug 2: the enum.** A Rust `SensorMode` can only be 0, 1 or 2. Anything else is undefined behaviour the moment Rust reads it. Now the supplier adds `SENSOR_FAULT = 3`, and nobody touches the Rust code:

```rust
match unsafe { sensor_mode() } {
    SensorMode::Off  => power_down(),
    SensorMode::Idle => wait(),
    SensorMode::Run  => sample(),
}
```

The compiler may assume one of these branches always runs. The fault state, where a safe reaction matters most, is the one case this code cannot express. And the `match` itself is perfectly safe Rust. One line in the `extern` block was enough.

## The fix

Take from C only what C guarantees, and convert at the boundary:

```rust
unsafe extern "C" {
    fn sensor_mode() -> i32;
    fn sensor_read(channel: u8, out: *mut i16) -> i32;
}

pub fn mode() -> Result<SensorMode, i32> {
    match unsafe { sensor_mode() } {
        0 => Ok(SensorMode::Off),
        1 => Ok(SensorMode::Idle),
        2 => Ok(SensorMode::Run),
        other => Err(other),
    }
}
```

The new firmware value now arrives as an `Err` that the caller must handle, and you can test it.

> Since the [2024 edition](https://doc.rust-lang.org/edition-guide/rust-2024/unsafe-extern.html), Rust requires `unsafe extern "C"`. I like that change: the declaration itself is a claim only you can vouch for.

## What I recommend

Hardly any embedded or safety project will be Rust only. "We use Rust" says nothing about the boundary; an assessor will ask why your declarations are correct on your compiler and target.

bindgen and cbindgen help, and would have prevented Bug 1. But they read the C source, never the binary. So:

- **Review the generated code.** It is code like any other.
- **Test and compare the C/Rust sizes, signedness, offsets and enum values on the real target.** On the host, these tests tell you very little.
- **Keep `unsafe` in one thin layer** that validates every raw value and hands out safe Rust types. Everything above runs under `#![forbid(unsafe_code)]`.

Rust is safe up to the last line the compiler can check. In a mixed code base, that line is your `extern` block.

If you want a second pair of eyes on your binding: I audit Rust and C bindings at a fixed price. [See how it works](@/rust-c-interop.md).
