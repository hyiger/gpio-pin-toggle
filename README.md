# gpio-pin-toggle

A single static page that toggles the pins on an [Original Prusa GPIO "Hackerboard"](https://www.prusa3d.com/product/gpio-hackerboard-set/)
straight from Chrome, over the printer's USB serial connection. No install, no server, no dependencies.

**Live: https://hyiger.github.io/gpio-pin-toggle/**

Built for a Prusa CORE One, and it should work on any Buddy-firmware printer that supports the
hackerboard (MK4/MK4S, XL, CORE One).

## Use it

1. USB-C from the computer to the **lower** USB port on the printer — the one just above the
   Wi-Fi module. The upper port is the USB host port for flash drives and won't work.
2. Open the page in desktop Chrome or Edge.
3. **Connect to printer**, and pick the `/dev/tty.usbmodem…` (macOS) or `COM…` (Windows) entry.
4. Choose a pin and press the button.

Chrome remembers the port per site, so after the first time it's one click. The page holds the
serial port open while it's in the foreground — close the tab or hit Disconnect to release it.

## What it sends

The panel on the page mirrors this live for whichever pin is selected:

| Command | Meaning |
| --- | --- |
| `M262 P<n> B0` | configure pin *n* as an output |
| `M264 P<n> B1` | turn the pin on |
| `M264 P<n> B0` | turn the pin off |

On connect it sends the `M262` then an `M264 … B0`, so the pin starts in a known-off state and
the on-screen label always matches the hardware. Switching pins mid-session turns the old pin off
first. Explicit `M264` writes are used rather than the firmware's own `M265` toggle, so the
displayed state can't drift out of sync if a command is ever dropped.

## Pin behaviour

Pins **0–3** are open-drain, and the polarity trips people up: *on* means the pin is pulled to
**ground**, *off* means it floats. If you're driving something that needs a defined high, it wants
a pull-up. Pins **4–7** are configurable in/out and drive a real level — on is 3.3 V, off is 0 V.
The page adjusts its wording to match whichever you pick.

No pin supports PWM. The board is an I²C port expander, so the outputs are latches with no timer
hardware behind them — on/off only. For dimming or servos, use a pin as an enable line for an
external PWM source.

## Notes

- Requires the Web Serial API: desktop Chrome/Edge 89+. Not available in Safari, Firefox, or on
  mobile.
- Serving over HTTPS (as GitHub Pages does) or `http://localhost` is required. Opening the file
  directly with `file://` can work but permission persistence is unreliable.
- Commands are queued by the printer's planner like any other G-code, so a toggle sent during a
  print lands when the queue reaches it.
- Clicking a line in the G-code panel copies it, which is handy for pasting into PrusaSlicer's
  custom or layer-change G-code.

## Reference

- [GPIO Module — Prusa Knowledge Base](https://help.prusa3d.com/article/gpio-module_734695)
- [Web Serial API — Chrome for Developers](https://developer.chrome.com/docs/capabilities/serial)
