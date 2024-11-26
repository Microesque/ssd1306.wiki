# Overview
- [Library Setup](#library-setup)
- [Display Setup](#display-setup)
    - [Step-1: Create an I2C Callback](#step-1-create-an-i2c-callback)
    - [Step-2: Create a Display Object](#step-2-create-a-display-object)
    - [Step-3: Create a Buffer Array](#step-3-create-a-buffer-array)
    - [Step-4: Initialize the Display](#step-4-initialize-the-display)
- [Example `main.c` Files](#example-mainc-files)

---

# Library Setup
- Download or clone the repository.
- Navigate to the `lib` folder.
- Copy the `ssd1306.c` and `ssd1306.h` into your project directory.
- Update your include paths (if necessary).
- Include the `ssd1306.h` in your source file.
- Set up your display by following the [Display Setup](#display-setup) below. See the complete [examples](#example-mainc-files) as well.
- Use the provided [library functions]() to test your display. You can **optionally** use the [demo]() or [test]() animations.

---

# Display Setup
### <u>Step-1: Create an I2C Callback</u>
Define an I2C callback function with the signature `void i2c_write(uint8_t *data, uint16_t length);`. You'll need to either create an I2C library or modify a built-in/existing one for your platform. Most embedded systems are shipped with hardware abstraction libraries that can be used with minimal tweaking as shown in the examples below.
> <u>Note:</u>
> The first byte of the data passed to this function will always be the 8-bit I2C write address (i2c_address << 1) of the display. Note that this isn't the original 7-bit address but the I2C write command for that address. This is done to enable support for various I2C libraries, some of which don't have a sequential write or address-data separate write functions. If your I2C library sends the address separately:
> - Read the first byte, and if necessary, shift it to the right by one to get the 7-bit address.
> - Advance the data pointer by one, and decrement the length by one, and send the data with your library write function.

**`Example - Discrete I2C Functions (Start/Stop/Write):`**
```C
void i2c_write(uint8_t *data, uint16_t length) {
    I2C1_Start();
    for (uint16_t i = 0; i < length; i++) {
        I2C1_Write(data[i]);
    }
    I2C1_Stop();
}
```

**`Example - STM32 HAL Library:`**&nbsp;&nbsp;[(Source)](https://wiki.st.com/stm32mcu/wiki/Getting_started_with_I2C)
```C
void i2c_write(uint8_t *data, uint16_t length) {
    /* Send display commands (first byte is 8-bit write address) */
    uint8_t address = *data;
    HAL_I2C_Master_Transmit(&hi2c1, address, ++data, --length, 1000);
    
    /* Error handling */
    if (status != HAL_OK) {
    }
}
```

**`Example - PIC16/18 MCC Library:`**&nbsp;&nbsp;[(Source)](https://onlinedocs.microchip.com/oxy/GUID-420E6AAC-9141-47BF-A4C7-A6EA17246D0D-en-US-23/GUID-9123ED22-5064-448E-AB55-11C967BB20A4.html)
```C
void i2c_write(uint8_t *data, uint16_t length) {
    /* Send display commands (first byte is 8-bit write address) */
    uint8_t address = *data >> 1;
    if (I2C1_Host.Write(address, ++data, --length)) {
        uint8_t wait_counter = 100;
        while (I2C1_Host.IsBusy()) {
            I2C1_Host.Tasks();
            wait_counter--;
        }

        /* Error handling */
        if (I2C1_Host.ErrorGet() != I2C_ERROR_NONE) {
        }
    }
}
```

### <u>Step-2: Create a Display Object</u>
Define an `ssd1306_display` structure for your display. This object will represent your display, and all library functions require it as their first argument.
```C
static struct ssd1306_display display;
```

### <u>Step-3: Create a Buffer Array</u>
Define a `uint8_t` array for your display. This array will serve as the internal buffer for your display. Use the macros in the header file to declare an array with the appropriate size according to your display type.
```C
/* For 128x64 displays */
static uint8_t display_array[SSD1306_ARRAY_SIZE_64];

/* For 128x32 displays */
static uint8_t display_array[SSD1306_ARRAY_SIZE_32];
```

### <u>Step-4: Initialize the Display</u>
Initialize the display by calling `ssd1306_init()`. This will initialize both the structure and the physical display.
> <u>The arguments are:</u>
>- **Arg1:** The address of your `ssd1306_display` structure.
>- **Arg2:** 7-bit address of your display.
>- **Arg3:** Type of the display. Use the `ssd1306_display_type` enum in the header file. `SSD1306_DISPLAY_TYPE_64` for 128x64 displays, `SSD1306_DISPLAY_TYPE_32` for 128x32 displays.
>- **Arg4:** Address of your `display_array`.
>- **Arg4:** Address of your `i2c_write` function
```C
ssd1306_init(&display, 0x3C, SSD1306_DISPLAY_TYPE_64, display_array, i2c_write);
```

---

# Example `main.c` Files
Below are example `main.c` files for an 128x64 display with the I2C address `0x3C`.

**`Example - Discrete I2C Functions (Start/Stop/Write):`**
```C
/* Other includes... */

#include "ssd1306.h"

void i2c_write(uint8_t *data, uint16_t length) {
    I2C1_Start();
    for (uint16_t i = 0; i < length; i++) {
        I2C1_Write(data[i]);
    }
    I2C1_Stop();
}

int main(void) {
	/* System setup... */

    static struct ssd1306_display display;
    static uint8_t display_array[SSD1306_ARRAY_SIZE_64];
    ssd1306_init(&display, 0x3C, SSD1306_DISPLAY_TYPE_64, display_array, i2c_write);

    /* Drawing functions... */
}
```

**`Example - STM32 HAL Library:`**
```C
/* Other includes... */

#include "ssd1306.h"

void i2c_write(uint8_t *data, uint16_t length) {
    /* Send display commands (first byte is 8-bit write address) */
    uint8_t address = *data;
    HAL_I2C_Master_Transmit(&hi2c1, address, ++data, --length, 1000);
    
    /* Error handling */
    if (status != HAL_OK) {
    }
}

int main(void) {
    /* System setup... */

    static struct ssd1306_display display;
    static uint8_t display_array[SSD1306_ARRAY_SIZE_64];
    ssd1306_init(&display, 0x3C, SSD1306_DISPLAY_TYPE_64, display_array, i2c_write);

    /* Draw functions... */
}
```

**`Example - PIC16/18 MCC Library:`**
```C
/* Other includes... */

#include "ssd1306.h"

void i2c_write(uint8_t *data, uint16_t length) {
    /* Send display commands (first byte is 8-bit write address) */
    uint8_t address = *data >> 1;
    if (I2C1_Host.Write(address, ++data, --length)) {
        uint8_t wait_counter = 100;
        while (I2C1_Host.IsBusy()) {
            I2C1_Host.Tasks();
            wait_counter--;
        }

        /* Error handling */
        if (I2C1_Host.ErrorGet() != I2C_ERROR_NONE) {
        }
    }
}

void main(void) {
    /* System setup... */

    static struct ssd1306_display display;
    static uint8_t display_array[SSD1306_ARRAY_SIZE_64];
    ssd1306_init(&display, 0x3C, SSD1306_DISPLAY_TYPE_64, display_array, i2c_write);

    /* Draw functions... */
}
```