# Overview
- [General Information](#general-information)
- [Initialization Functions](#initialization-functions)
    - [ssd1306_init()](#ssd1306_init)
    - [ssd1306_reinit()](#ssd1306_reinit)
- [Display Functions](#display-functions)
    - [ssd1306_display_update()](#ssd1306_display_update)
- [Draw Functions](#draw-functions)
- [Getter/Setter Functions](#gettersetter-functions)

---

# General Information

Before using any other function, the display `ssd1306_display` structure should be initialized by calling the `ssd1306_init()` function with the appropriate arguments (refer to [Setup Guide](https://github.com/Microesque/SSD1306/wiki/Setup-Guide)).


This is an object-oriented library, so all library functions require the address of an `ssd1306_display` structure for their first argument. This structure represents your display, and the operations performed will only affect the display passed to the given function.

There are mainly four categories of functions. These are:
>- Initialization Functions
>- Display Functions
>- Draw Functions
>- Getter/Setter Functions

- `Initialization Functions` are used to initialize the `ssd1306_display` structures as well as their physical display.

- `Display Functions` are used to send hardware commands to the display. Since these are hardware commands, they don't affect the buffer in any way and will take effect immediately without the need to update the display.

- `Draw Functions` are used to manipulate the internal buffer. These operations won't be visible until the physical display is updated with the internal buffer contents by calling the `ssd1306_display_update()` function.

- `Getter/Setter Functions` are used to read and configure various display properties. Directly manipulating the `ssd1306_display` structure is not recommended.

---

# Initialization Functions

### <u>ssd1306_init()</u>
```C
/**
 * @param display Pointer to the ssd1306_display structure.
 * @param i2c_address 7-bit address of the display.
 * @param display_type Type of the display (128x32 or 128x64).
 * @param array Pointer to the array that'll be used as the buffer for the
 * display. Use the macros in the header file to declare an array with the
 * appropriate size according to the display type.
 * @param i2c_write Pointer to the function that writes a stream of data onto
 * the I2C bus.
 */
void ssd1306_init(struct ssd1306_display *display, uint8_t i2c_address, enum ssd1306_display_type display_type, uint8_t *array, void (*i2c_write)(uint8_t *data, uint16_t length));
```

### <u>ssd1306_reinit()</u>
```C
/**
 * @param display Pointer to the ssd1306_display structure.
 */
void ssd1306_reinit(struct ssd1306_display *display);
```

---

# Display Functions

### <u>ssd1306_display_update()</u>
```C
/**
 * @param display Pointer to the ssd1306_display structure.
 */
void ssd1306_display_update(struct ssd1306_display *display);
```

---

# Draw Functions

---

# Getter/Setter Functions