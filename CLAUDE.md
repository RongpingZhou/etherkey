# CLAUDE.md

This file provides guidance to Claude Code (claude.ai/code) when working with code in this repository.

## What this is

Teensy (3.x / 4.1) firmware that acts as a USB HID keyboard to a target machine. The Teensy is controlled over a separate hardware UART (`Serial1`: pin 0 RX, pin 1 TX, 57600 baud) from a USB-to-UART adapter or a Raspberry Pi. This is a fork of `Flowm/etherkey` (the `upstream` remote). The fork changes how long keys are held so the device can act as the "real-world" keyboard in a reinforcement-learning benchmark (see the paper and `RongpingZhou/real_world_program` linked in README.md).

## Build / flash

There is no CLI build, linter or test suite in this repo; `arduino-cli` and `teensy_loader_cli` are not installed. Firmware is built and uploaded with Arduino IDE 2 and Teensyduino:

- Open `etherkey/etherkey.ino`.
- Tools > Board > Teensy 4.1.
- Tools > USB Type > `Keyboard` (or `Serial + Keyboard + Mouse + Joystick`).
- Click Verify, then Upload, then press the button on the Teensy.

Keep Tools > Keyboard Layout on US English. Only basic ASCII crosses the serial link, and the target host's layout decides which character a keycode produces.

To test by hand, open a serial terminal on the UART adapter at 57600 baud (for example `cu -l /dev/ttyUSB0 -s 57600`). `tools/usb-serial` and `tools/usb-serial-echo` are separate sketches for debugging the serial link, and they run at **115200** baud, not 57600.

## Firmware architecture (`etherkey/`)

- **One translation unit:** the Arduino IDE joins all `.ino` files in the sketch folder, starting with `etherkey.ino`. `usb-keyboard.ino` uses globals defined in `etherkey.ino` (`kbd_buff`, `kbd_idx`, `crs_idx`, `mode_strings`, `selectMode`, `key_pressing`, `clear_serial_buffer()`) with no `extern` declarations. Moving code into `.cpp` files would break this.
- **Modes:** `loop()` reads one byte at a time from `HWSERIAL` and dispatches it by mode: Command (1, the default), Interactive (2) or Debug (3). `Ctrl+Q` (`PREFIX` = 17) followed by a digit switches modes (`mode_select`).
- **Command mode:** `command_mode` collects a line in `kbd_buff`, keeping a cursor and handling the arrow keys. On Enter it calls `c_parse`, which dispatches on the first word: `SendRaw`, `Send`, or a bare keyname, `Sleep`/`Delay` or `UCL`/`UCW` through `c_parse_ext`. `c_send` handles the AutoHotkey-style syntax (`!+^#` modifiers, `{Keyname}`, `{x N}` repeats), which README.md documents in full.
- **String switches:** `str2int` in `utils.h` is a `constexpr` Bernstein hash, so `switch (str2int(s)) { case str2int("send"): ... }` can switch on strings. Command words match case-sensitively; only the case variants listed in the code are accepted. Keynames are lowercased before matching. A new command or keyname needs a new `case str2int("...")` entry.
- **Serial output helpers:** `utils.ino` provides `SerialPrintf`/`SerialPrintfln`, which use a 128-byte buffer, plus ANSI cursor and clear helpers, all written to `HWSERIAL`. `usb-keyboard.h` defines `HWSERIAL` as `Serial1` before it includes `utils.h`.

## Branches and key-press timing (important)

The fork's branches mainly differ in when keys are released:

- **`discrete_action`** (the current branch): `usb_send_key` only *presses* keys. `c_parse` sets `key_pressing = true`, sends the line, then busy-waits a fixed number of microseconds, discarding any serial input that arrives. The wait is timed from after the keys are pressed. If the timer starts before the press, anything slow in between shortens the hold: with `MYDEBUG` on, the debug prints block on the 57600-baud UART and once cut a 67 ms hold to about 48 ms. It then calls `Keyboard.releaseAll()` and prints `Released` on the serial port. Clients can treat `Released` as the acknowledgement. While `key_pressing` is set, `loop()` does not read input. So one command line is one discrete action: every key in it is held down together for the hold duration. Repeats such as `{x 10}` do not produce separate keystrokes. Keys sent in Interactive mode are never released on this branch.
- **`continuous_action`**: `usb_send_key` calls `releaseAll()` straight after each press. There is no hold window.

The hold duration is the constant in the `while (micros() - start <= ...)` loop in `c_parse`. Release tags record which value was used, and README.md tells users which tag to check out:

| Tag | Hold duration |
|---|---|
| `discrete_action/v1.0`–`v1.2` | 50 ms |
| `discrete_action/v1.3` | 67 ms (one frame at 60 FPS) |
| `discrete_action/v1.4`–`v1.6` | 116.24 ms (the mean from "Observations on Typing from 136 Million Keystrokes", CHI '18) |

If you change this value, update the "Version" section and the `git checkout <tag>` instructions in README.md to match. Release tags follow the pattern `<branch>/vX.Y`.

## Clients (`client/`)

These are example host-side senders, not a maintained package. `teensy-usb.py` and `EtherkeyClient.py` are Python 2 (`print` statements). `keystrokes.py` is Python 3 and needs `pyserial`. All of them first send `\x11` and then `1` to enter Command mode, then write lines such as `Send {up}\n`. The real experiment controller lives in the separate `real_world_program` repository.
