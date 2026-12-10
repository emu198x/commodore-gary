# commodore-gary

Commodore's Gary: the Amiga's central address decoder, as a Rust crate you
can use on its own.

| Crate | Registry |
|---|---|
| [`emu198x-commodore-gary`](https://github.com/emu198x/commodore-gary/tree/main/crates/emu198x-commodore-gary) | [crates.io](https://crates.io/crates/emu198x-commodore-gary) |

Part of [Emu198x](https://emu198x.github.io/), a family of cycle-accurate
retro-computing emulators. The Amiga machines use it.

## What it models

Gary takes a 24-bit address and says which chip or memory region answers the
bus cycle. It is a pure decoder: it holds a few configuration flags and no
other state.

- **Always present:** CIA-A, CIA-B, the custom registers, chip RAM, the
  autoconfig window and Kickstart ROM.
- **Model-dependent, switched on by the caller:** slow RAM, the Gayle
  aperture, the two PCMCIA apertures, the DMAC, the motherboard resource
  registers, the battery-backed clock and an optional extended-ROM window
  (`$E00000` or `$F00000`).
- **Priority:** when two ranges overlap, the higher-priority chip select
  wins. The order is listed in the documentation for `Gary::decode`.

The crate knows nothing about the rest of the machine. The caller supplies
the address and acts on the answer.

The source describes Gary as a discrete PAL or custom gate array on the
A500, A1000 and A2000, with the decode moving into Gayle or Fat Gary on
later models. The crate models one decoder, set up with flags, and makes no
distinction between those parts. I have not checked whether any of them
decode differently.

## Using it

```rust
use emu198x_commodore_gary::{ChipSelect, Gary};

let mut gary = Gary::new();
gary.set_slow_ram_present(true);

assert_eq!(gary.decode(0x00BF_E001), ChipSelect::CiaA);
assert_eq!(gary.decode(0x00C0_0000), ChipSelect::SlowRam);
```

The [API documentation](https://docs.rs/emu198x-commodore-gary) is on
docs.rs.

## How it is checked

Each row is a group of tests in
[`tests/`](https://github.com/emu198x/commodore-gary/tree/main/crates/emu198x-commodore-gary/tests).
The test file's own description says what it covers; it names no outside
source.

| Area | Checked against |
|---|---|
| Address-decode truth tables for an A500 with slow RAM, an A1200 and an A3000 | The test's own tables, written to lock in the decode priority order. No outside source is named. |

No test here compares the crate with a reference emulator or with a
recording from a real Amiga.

## Known accuracy bugs

Every Emu198x chip shares one issue tracker, in the
[emulator's repository](https://github.com/emu198x/emu198x/issues?q=is%3Aissue%20is%3Aopen%20label%3Achip%3Acommodore-gary),
where Gary's issues carry the `chip:commodore-gary` label. This list was
last checked against it on 10 December 2026.

- **An A500 answers at fewer addresses than real hardware.** Custom
  registers also answer across `$C80000-$DBFFFF` and `$DE0000-$DFFFFF`, and
  Kickstart also appears at `$E00000-$E7FFFF`. This crate decodes custom
  registers only at `$DFFxxx` and has no ROM decode at `$E00000`. A500
  photographs confirm the hardware behaviour. The report suggests checking
  the A2000 and A500+ boards separately.
  ([emu198x#2480](https://github.com/emu198x/emu198x/issues/2480))

## Uncertainties

These are places where I don't know that the crate is right.

Nothing is recorded as uncertain.

## Not modelled

- **Checks made before the 24-bit decode.** Interrupt acknowledge, fast RAM
  and the Fat Gary 24-bit gate are the caller's job. The crate masks the
  address to 24 bits and decodes what is left.

## Reporting a difference from real hardware

Open an issue on
[emu198x/emu198x](https://github.com/emu198x/emu198x/issues/new/choose),
whether you use this crate on its own or inside the emulator. This
repository takes pull requests but not issues, so that every report is in
one place and nobody has to know which chip is at fault before filing.

The most useful reports name the Amiga model and revision, include the
program or address sequence, and say what real hardware does and how you
know: a manual page, a recording, or a test from a suite such as vAmigaTS.

## Contributing

See the [contributing guide](https://github.com/emu198x/.github/blob/main/CONTRIBUTING.md).
A fix should cite the hardware source it follows and come with a test that
fails without it.

## Releases and licence

The crate is versioned on its own and bumps only when it changes; see the
[changelog](https://github.com/emu198x/commodore-gary/blob/main/crates/emu198x-commodore-gary/CHANGELOG.md).
Releases go through release-plz: merging its release pull request tags the
crate and publishes it.

Licensed GPL-2.0-or-later.
