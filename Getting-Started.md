# Overview
- [Internal Buffer](#internal-buffer)
- [Function Types](#function-types)
- [Buffer Mode](#buffer-mode)
- [Display Border](#display-border)
- [Default Configurations](#default-configurations)
- [Drawing Example](#drawing-example)

---

# Internal Buffer
This library only supports communication via I2C, which comes with certain limitations. Unfortunately, the SSD1306 driver is read-only in serial mode and does not provide a method to write to a single pixel. As a result, the library has to use an internal buffer to store the contents of the display. The internal buffer contents can be pushed onto the display via an `ssd1306_display_update()` function call.

This approach is usually preferred for displays anyways, as updating of individual pixels cause artifacts and tearing to the human eye, but for simpler projects with limited memory, no-buffer version of the library is not available.

A `128x64` display requires an additional `1026 bytes` of memory for the buffer.

A `128x32` display requires an additional `514 bytes` of memory for the buffer.

---

# Function Types
This is an object-oriented library, meaning that the displays are represented by objects, and all operations are performed via function calls.

All library functions require the address of an `ssd1306_display` structure for their first argument. This structure represents your display, and the operations performed will only affect the display passed to any given function.

Before using any other library function, an `ssd1306_display` structure should be initialized by calling the `ssd1306_init()` function with the appropriate arguments (refer to [Setup Guide](https://github.com/Microesque/SSD1306/wiki/Setup-Guide)).

There are four categories of functions (refer to [Functions Manual](https://github.com/Microesque/SSD1306/wiki/Functions-Manual)). These are:
- `Initialization Functions`
- `Display Functions`
- `Draw Functions`
- `Getter/Setter Functions`

>- `Initialization Functions` are used to initialize the `ssd1306_display` structures as well as their physical display.
>- `Display Functions` are used to send hardware commands to the display. Since these are hardware commands, they don't affect the buffer in any way and will take effect immediately without the need to update the display.
>- `Draw Functions` are used to manipulate the internal buffer. These operations won't be visible until the physical display is updated with the internal buffer contents by calling the `ssd1306_display_update()` function.
>- `Getter/Setter Functions` are used to read and configure various display properties. Directly manipulating the `ssd1306_display` structure is not recommended.

All functions are named for convenience when using IntelliSense:
- `Display Functions` begin with `ssd1306_display_...`
- `Draw Functions` begin with `ssd1306_draw_...`
- `Getter Functions` begin with `ssd1306_get_...`
- `Setter Functions` begin with `ssd1306_set_...`

---

# Buffer Mode
Clearing the display is just as important as drawing on it. Instead of providing separate functions to do both, like `ssd1306_draw_circle()` and `ssd1306_clear_circle()`, displays are given the property `buffer mode`.

`Buffer mode` can be assigned to `draw` or `clear` modes with the `ssd1306_set_buffer_mode()` function (use the `ssd1306_buffer_mode` enums from the header file):
```C
/* Set buffer to 'draw' mode */
ssd1306_buffer_mode(&display, SSD1306_BUFFER_MODE_DRAW);

/* Set buffer to 'clear' mode */
ssd1306_buffer_mode(&display, SSD1306_BUFFER_MODE_CLEAR);

/* Invert the buffer mode */
ssd1306_buffer_mode_inverse(&display);
```

When set to `draw` mode, all `Draw Functions` will turn the pixels on as expected; when set to `clear` mode, all `Draw Functions` will clear the pixels instead.

The `clear` mode allows the ability to clear a circle from a filled area, clear text from a filled box, or draw the inverse of an image, etc.

---

# Display Border
This library defines the top-left corner of the screen as the origin (0, 0), with coordinates increasing to the right and downward.

All `Draw Functions` support drawing to any coordinates, including negative or out-of-bounds. Pixels outside the display area are automatically clipped, eliminating the need for user-implemented safety checks. This also means that you can draw objects half in frame without issues.

The ability to change the display borders is also implemented. Displays are given the property `draw border`; this border represents a rectangle where any attempts to draw pixels outside of its area will be ignored.

The `draw border` can be set with the `ssd1306_set_draw_border()` function:
><u>Note:</u>
>The border can't be larger than the actual display. Any border ranges that exceed the display's edges will be automatically limited to that edge. 
```C
/* Set the rectangle border from (5, 5) to (50, 20) */
ssd1306_set_draw_border(&display, 5, 5, 50, 20);
```

If you tried to fill the entire display with an image after the code line above, only the part of the image that falls within the rectangle's area would be drawn, and the rest of the image would be clipped.

Note that, after setting the border, the contents of the display that remain beyond the rectangle aren't cleared. The border only clips the subsequent draws after it is set.

The border can be easily reset back to the display limits with the `ssd1306_set_draw_border_reset()` function:
```C
/* Reset the border back to display edges */
ssd1306_set_draw_border_reset(&display);
```

---

# Default Configurations
By default, the display may not be configured properly for your project, such as the contents being upside down or the display being too bright. All display settings can be adjusted with functions, but if you only need to configure these once, you can directly change the default configurations instead.

The library provides the ability to change the default configurations done by the `Initialization Functions`. You can find the default configurations in the `ssd1306.h` file. Scroll to the `Library Setup` section where the configurations are defined as macros. Make sure to follow the descriptions and the valid range of values.

The changes made to these macros will be global, affecting all display instances. If separate configurations are required, use the library functions instead.

If you're unsure about any of the configurations, you can leave them as is. The default configurations represent the normal behavior you'd expect from the display.

---

# Drawing Example
<strong><u>Minimum steps to draw something:</u></strong>
- Follow the [Setup Guide](https://github.com/Microesque/SSD1306/wiki/Setup-Guide) to initialize your display.
- Call any of the `Draw Functions` to draw on the buffer.
- Call the `ssd1306_display_update()` to push the buffer onto the display.

<strong><u>Example for displaying a circle:</u></strong>

```C
/* Other includes... */

#include "ssd1306.h"

void i2c_write(uint8_t *data, uint16_t length) {
    /* Your I2C write implementation */
}

void main(void) {
    /* System setup... */

    /* Initialize a 128x64 display (address 0x3C) */
    static struct ssd1306_display display;
    static uint8_t display_array[SSD1306_ARRAY_SIZE_64];
    ssd1306_init(&display, 0x3C, SSD1306_DISPLAY_TYPE_64, display_array, i2c_write);

    /* Draw a circle at (15, 15) with a radius of 10 */
    ssd1306_draw_circle(&display, 15, 15, 10);

    /* Update the display */
    ssd1306_display_update(&display);

    /* Other code... */
}
```