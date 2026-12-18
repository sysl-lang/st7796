# st7796

The ST7796 and ST7796S TFT controller — 320×480 over SPI — in sysl, with no C and no dependency on any
particular microcontroller.

```
dependencies {
  st7796 { git = "github.com/sysl-lang/st7796", version = "0.1.2" }
}
```

## Three functions are the whole hardware interface

A `Panel` is built from three function pointers the caller supplies. That is all this package knows
about how bytes reach the display:

```sysl
import sh.sysl.st7796

var display = panel(&send_cmd, &send_pixels, &delay_ms, Rotation.Landscape)

init(&display)
clear(&display, BLUE)
fill_rect(&display, 10, 10, 100, 40, WHITE)
```

Where the caller writes, for its own chip:

```sysl
send_cmd(c: u8, params: *const u8, n: usize)
    dc_low(); cs_low(); spi_write_byte(c); dc_high()
    for i in 0..<n do spi_write_byte(params[i])
    cs_high()

send_pixels(data: *const u8, n: usize)
    dc_high(); cs_low()
    for i in 0..<n do spi_write_byte(data[i])
    cs_high()

delay_ms(ms: u32) = sleep_ms(ms)
```

**It is deliberately not an SPI abstraction.** No shared bus trait has to exist for this package to
work, and if one is introduced later the caller wires it to these three without this package changing.

**`delay_ms` is the third because the datasheet demands it.** A reset needs 120 ms before anything else
is legal and sleep-out needs another 120 ms; a caller that skips them gets a display that initialises
intermittently, which is the worst way for this to fail. Making the driver ask for the wait is what
stops it being forgotten.

## Why pointer-and-length rather than a slice

Because the alternative allocates. A `&Fn` closure is a trait object, and the compiler cannot know
whether one holds on to a slice it was handed — so every parameter array in the driver is promoted to
the heap to outlive its frame. A display driver that allocates on every command is not one you want on
a board with 520 KB and no operating system, so the module declares `@no_alloc` and the callbacks take
a pointer and a length.

The cost is that a `*extern` cannot capture, so a caller's implementation reaches its SPI instance
through module storage. On an embedded target there is one display, so that is what the code looks
like anyway.

## What it draws

Three primitives, and they are **diagnostics, not a graphics API**:

- `clear(colour)`
- `fill_rect(x, y, w, h, colour)`
- `fill(count, colour)` against a window you set yourself

**Use a real rasterizer for drawing.** These exist so that a board can show something before any
graphics library is involved, and so that the driver can be proved. Anything more here would become a
second drawing API competing with the one you actually want, after which nobody can tell which to
reach for.

## The seam with a rasterizer

A 2D graphics library draws into 32-bit ARGB; this panel wants 16-bit RGB565. `push_argb32` converts
as it pushes:

```sysl
push_argb32(&display, band)
```

**The conversion lives here rather than in the rasterizer's binding**, so that binding can stay a
faithful binding, and this is the only place the two ever touch. Converting *during* the push is what
avoids a second full-size buffer — which matters, because a 320×480 surface at 32bpp is 600 KiB, more
than an RP2350 has. Render a horizontal band, hand it here, reuse it.

The byte order is **B, G, R, A**, which is what a little-endian machine's 32-bit ARGB looks like in
memory. Alpha is ignored: the panel has nothing to blend against, and a band arriving here has already
been composited.

## Rotation

`Rotation.Portrait` is the panel's own 320×480. The landscape values exchange the axes and are 480×320,
and `width` and `height` on the `Panel` report what the rotation made them, so you draw in coordinates
you can see.

Every rotation sets the BGR bit, because these panels are wired that way. A driver that leaves it clear
shows red and blue exchanged — which reads as a colour bug in whatever is drawing, and is not one.

## Tests

```
sysl test .
```

26 of them, and **no board is involved**: a `Panel` whose three functions record what they were handed
is a complete test double, so the init sequence, the window arithmetic, the pixel counting and the
colour conversion are all checked on a desktop. That is as much the reason for the three-callback shape
as portability is.

What they cannot check is whether the panel *likes* what it is sent. A wrong gamma byte, a missing
unlock or a rotation that mirrors the picture all produce a green suite and a bad display; only
hardware settles those.

## What is out of scope

- **Board wiring.** Which GPIO is chip-select, which SPI instance, how `send_cmd` is implemented: that
  is board glue and belongs in the program, not here. Letting it in is how this would quietly become a
  package for one board.
- **Touch.** The panels this was written against usually carry a capacitive touch controller on a
  separate I²C part. Its own package.
- **Anything above `fill_rect`.** See above.

## Still to do

A fixed 1-bit font, so that a board can print a boot message without a graphics library. The card that
scopes this package asks for one and it is not here yet.

## Licence

ISC.
