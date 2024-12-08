# Overview
- [Initialization Functions](#initialization-functions)
    - [ssd1306_init()](#ssd1306_init)
    - [ssd1306_reinit()](#ssd1306_reinit)
- [Display Functions](#display-functions)
    - [ssd1306_display_update()](#ssd1306_display_update)
- [Draw Functions](#draw-functions)
- [Getter/Setter Functions](#gettersetter-functions)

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