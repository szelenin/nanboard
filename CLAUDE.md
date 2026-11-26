# nanboard — notes for Claude

This repo follows the nandland Go Board FPGA tutorials (iCE40 HX1K) with the open-source toolchain.
The person using it may be a beginner: explain what each step does and what they should see.

## Setting up a new computer

- Follow `README.md`. It lists only steps that were actually verified. On a platform the README
  doesn't cover (Windows, Linux x86, Intel Mac), say so, use Apio's own docs, and tell the user
  which steps are unverified.
- Raspberry Pi / linux-aarch64: Apio does not work there; use the OSS CAD Suite path in the README.
- Commands that need a password (`sudo`, installers) — give the user the exact command to run themselves.

## Before uploading

1. Run `apio devices scan-usb` and confirm `0403:6010 FTDI Dual RS232-HS` is listed.
2. If it isn't, but the board's LEDs are on: suspect a **charge-only USB cable** first (the cable that
   shipped with our board was one) — ask for a different mini-USB data cable before chasing drivers.
   On macOS, also ask whether an "Allow accessory to connect?" prompt appeared.
3. `apio upload` overwrites the board's flash (including the factory demo). Ask before the first upload.

A good upload ends with `VERIFY OK` and `cdone: high`; `flash ID: 0xFF…` is harmless.
You cannot see the board — ask the user to test it (e.g. Project 1: each push button lights the LED above it).

## Conventions

- One folder per tutorial project (`projectN-name/`), Verilog only, with a symlink to the shared
  `Go_Board_Constraints.pcf` and an `apio.ini` (see "Starting a new project" in the README).
- When a new step is verified on real hardware, add it to the README. Don't document unverified steps.
