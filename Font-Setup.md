# Overview
- [General Considerations](#general-considerations)
- [Library Setup](#library-setup)
- [Font Conversion](#font-conversion)

---

# General Considerations
This library **doesn't** come with a built-in font to keep the code size small.

Currently only the [Adafruit-GFX-Library](https://github.com/adafruit/Adafruit-GFX-Library) font format is supported. The repository provides tools to create custom fonts as well as a handful of pre-made fonts. Follow the setup and conversion steps below to use one of their pre-made fonts with this library.

If you only want to display a word or two, it might be a better idea to display them as [images]() or as [custom characters]() instead of defining an entire font.

You also have the options to magnify fonts using the `ssd1306_set_font_scale()` function, enabling you to use a single font at different sizes without the need to include multiple versions of it.

Some library functions **require** a font to be defined. If used without a font, nothing will be drawn on the screen. These functions are:
- `ssd1306_draw_char()`
- `ssd1306_draw_str()`
- `ssd1306_draw_int32()`
- `ssd1306_draw_float()`
- `ssd1306_draw_printf()`

These functions print at the current cursor location, which can be set using the `ssd1306_set_cursor()` function. The cursor typically represents the bottom-left corner of the next character. Note that this isn't exact, as the font can define offsets in any direction.

The only supported non-printable characters are `\r` and `\n`.

---

# Library Setup
- Navigate to the `Fonts` directory within the [Adafruit-GFX-Library](https://github.com/adafruit/Adafruit-GFX-Library) repository.
- Copy the font of your choosing into your project (`FreeMonoBold9pt7b.h` for example).
- Convert the font using the [conversion](#font-conversion) steps below.
- Include the font header in your source file.<br>
```C
#include "FreeMonoBold9pt7b.h"
```
- Use the `ssd1306_set_font()` with the address of the `ssd1306_font` struct of your font.
```C
ssd1306_set_font(&display, &FreeMonoBold9pt7b);
```
- **Optionally** configure scaling for your font.
```C
ssd1306_set_font_scale(&display, 2);  /* 1 is default */
```
- **Optionally** configure the cursor.
```C
ssd1306_set_cursor(&display, 20, 20);  /* (0, 15) is default */
```

---

# Font Conversion

- Let's consider `FreeMonoBold9pt7b.h` as an example. If you collapse the definitions, the file looks like:
```C
#pragma once
#include <Adafruit_GFX.h>

const uint8_t FreeMonoBold9pt7bBitmaps[] PROGMEM = {...
const GFXglyph FreeMonoBold9pt7bGlyphs[] PROGMEM = {...
const GFXfont FreeMonoBold9pt7b PROGMEM = {...
```

- If your compiler doesn't support `#pragma once`, replace it with a header guard:
```C
#ifndef FREEMONOBOLD9PT7B_H
#define FREEMONOBOLD9PT7B_H

#include <Adafruit_GFX.h>

const uint8_t FreeMonoBold9pt7bBitmaps[] PROGMEM = {...
const GFXglyph FreeMonoBold9pt7bGlyphs[] PROGMEM = {...
const GFXfont FreeMonoBold9pt7b PROGMEM = {...

#endif
```

- Replace the `<Adafruit_GFX.h>` with the library header file path.
```C
#ifndef FREEMONOBOLD9PT7B_H
#define FREEMONOBOLD9PT7B_H

#include "ssd1306.h"

const uint8_t FreeMonoBold9pt7bBitmaps[] PROGMEM = {...
const GFXglyph FreeMonoBold9pt7bGlyphs[] PROGMEM = {...
const GFXfont FreeMonoBold9pt7b PROGMEM = {...

#endif
```

- Replace the structure names with the library structures and remove the `PROGMEM` attribute. If your compiler doesn't store `cosnt` variables in flash by default, you can also add the required attribute for it. At the end the file should look like:
```C
#ifndef FREEMONOBOLD9PT7B_H
#define FREEMONOBOLD9PT7B_H

#include "ssd1306.h"

const uint8_t FreeMonoBold9pt7bBitmaps[] = {...
const struct ssd1306_glyph FreeMonoBold9pt7bGlyphs[] = {...
const struct ssd1306_font FreeMonoBold9pt7b = {...

#endif
```