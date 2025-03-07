# Overview
- [Library Setup](#library-setup)
- [Display Setup](#display-setup)
    - [Step-1: Create an I2C Callback](#step-1-create-an-i2c-callback)
    - [Step-2: Create a Display Object](#step-2-create-a-display-object)
    - [Step-3: Create a Buffer Array](#step-3-create-a-buffer-array)
    - [Step-4: Initialize the Display](#step-4-initialize-the-display)
- [Example `main.c` Files](#example-mainc-files)
- [Demo and Test Files](#demo-and-test-files)
    - [Test Files Setup](#test-files-setup)
    - [Demo Files Setup](#demo-files-setup)

---

# Library Setup
- Download or clone the repository.
- Navigate to the `lib` folder.
- Copy the `ssd1306.c` and `ssd1306.h` into your project directory.
- Include the `ssd1306.h` in your source file.
- Set up your display by following the [Display Setup](#display-setup) below. See the [Example `main.c` Files](#example-mainc-files) as well.
- Use the provided [library functions](https://github.com/Microesque/SSD1306/wiki/Functions-Manual) to test your display. **Optionally** you can use the [demo](#demo-and-test-files) or [test](#demo-and-test-files) animations.

---

# Display Setup
### <u>Step-1: Create an I2C Callback</u>
Define an I2C callback function with the following prototype:
```C
void i2c_write(uint8_t *data, uint16_t length);
```
You'll need to either create an I2C library or adapt an existing one for your platform. Most embedded systems are shipped with hardware abstraction libraries that can be used with minimal tweaking as shown in the examples below.
> <u>Note:</u>
> The first byte of the data passed to this function will always be the 8-bit I2C write address (i2c_address << 1) of the display. Note that this isn't the original 7-bit address but the I2C write command for that address. This is done to enable support for various I2C libraries, some of which don't have a sequential write or address-data separate write functions. If your I2C library sends the address separately:
> - Read the first `data` byte to get the address. If necessary, shift it to the right by one to get the 7-bit address.
> - Advance the `data` pointer by one, and decrement the `length` by one, and send the data with your library write function.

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
    }
}
```

### <u>Step-2: Create a Display Object</u>
Define an `ssd1306_display` structure for your display. This object will represent your display, and all library functions will require it as their first argument:
```C
static struct ssd1306_display display;
```

### <u>Step-3: Create a Buffer Array</u>
Define a `uint8_t` array for your display. This array will serve as the internal buffer for your display. Use the macros in the header file to declare an array with the appropriate size according to your display type:
```C
/* For 128x64 displays */
static uint8_t display_array[SSD1306_ARRAY_SIZE_64];

/* For 128x32 displays */
static uint8_t display_array[SSD1306_ARRAY_SIZE_32];
```

### <u>Step-4: Initialize the Display</u>
Initialize the `ssd1306_display` structure with the `ssd1306_init()` function. This will initialize both the structure and the physical display:
> <u>The arguments are:</u>
>- **Arg1:** The address of your `ssd1306_display` structure.
>- **Arg2:** The 7-bit I2C address of your display.
>- **Arg3:** The Type of your display. Use the `ssd1306_display_type` enum from the header file:
>   - `SSD1306_DISPLAY_TYPE_32` for 128x32 displays.
>   - `SSD1306_DISPLAY_TYPE_64` for 128x64 displays.
>- **Arg4:** The address of your `display_array`.
>- **Arg5:** The address of your `i2c_write` function
```C
/* 128x64 display with the address 0x3C */
ssd1306_init(&display,
             0x3C,
             SSD1306_DISPLAY_TYPE_64,
             display_array,
             i2c_write);
```
```C
/* 128x32 display with the address 0x3C */
ssd1306_init(&display,
             0x3C,
             SSD1306_DISPLAY_TYPE_32,
             display_array,
             i2c_write);
```

---

# Example `main.c` Files
Below are example `main.c` files demonstrating the minimum code required to display a circle in the center of a **128x64** display with the I2C address `0x3C`:
> <u>Note:</u>
> For **128x32** displays, simply adjust the display initialization and the circle shape accordingly.

**`Example - Discrete I2C Functions (Start/Stop/Write):`**
```C
/* Other includes... */

#include "ssd1306.h"

/* I2C callback definition */
void i2c_write(uint8_t *data, uint16_t length) {
    I2C1_Start();
    for (uint16_t i = 0; i < length; i++) {
        I2C1_Write(data[i]);
    }
    I2C1_Stop();
}

int main(void) {
    /* System setup... */

    /* Display initialization */
    static struct ssd1306_display display;
    static uint8_t display_array[SSD1306_ARRAY_SIZE_64];
    ssd1306_init(&display,
                 0x3C,
                 SSD1306_DISPLAY_TYPE_64,
                 display_array,
                 i2c_write);

    /* Draw a circle at (64, 32) with a radius of 30 */
    ssd1306_draw_circle(&display, 64, 32, 30);
    ssd1306_display_update(&display);
    while (1);
}
```

**`Example - STM32 HAL Library:`**
```C
/* Other includes... */

#include "ssd1306.h"

/* I2C callback definition */
void i2c_write(uint8_t *data, uint16_t length) {
    /* Send display commands (first byte is 8-bit write address) */
    uint8_t address = *data;
    HAL_I2C_Master_Transmit(&hi2c1, address, ++data, --length, 1000);
}

int main(void) {
    /* System setup... */

    /* Display initialization */
    static struct ssd1306_display display;
    static uint8_t display_array[SSD1306_ARRAY_SIZE_64];
    ssd1306_init(&display,
                 0x3C,
                 SSD1306_DISPLAY_TYPE_64,
                 display_array,
                 i2c_write);

    /* Draw a circle at (64, 32) with a radius of 30 */
    ssd1306_draw_circle(&display, 64, 32, 30);
    ssd1306_display_update(&display);
    while (1);
}
```

**`Example - PIC16/18 MCC Library:`**
```C
/* Other includes... */

#include "ssd1306.h"

/* I2C callback definition */
void i2c_write(uint8_t *data, uint16_t length) {
    /* Send display commands (first byte is 8-bit write address) */
    uint8_t address = *data >> 1;
    if (I2C1_Host.Write(address, ++data, --length)) {
        uint8_t wait_counter = 100;
        while (I2C1_Host.IsBusy()) {
            I2C1_Host.Tasks();
            wait_counter--;
        }
    }
}

void main(void) {
    /* System setup... */

    /* Display initialization */
    static struct ssd1306_display display;
    static uint8_t display_array[SSD1306_ARRAY_SIZE_64];
    ssd1306_init(&display,
                 0x3C,
                 SSD1306_DISPLAY_TYPE_64,
                 display_array,
                 i2c_write);

    /* Draw a circle at (64, 32) with a radius of 30 */
    ssd1306_draw_circle(&display, 64, 32, 30);
    ssd1306_display_update(&display);
    while (1);
}
```
<div style="text-align: left;">
<img src=".\images\Setup-Guide\Setup-Guide_1.png" alt="img" width="400">
</div>

---

# Demo and Test Files
The library also includes `demo` and `test` animations:
- `Demo` files include various cool animations that can be performed with the library.
- `Test` files include lazily written test animations for each library function. These aren't unit tests, but simple animations.

> <u>Note:</u>
> Instead of a manual setup like shown below, you have the option to put the entire repository into your project instead.

### <u>Demo Files Setup</u>
- Follow the [Library Setup](#library-setup).
- Navigate to the `demo` folder and copy the `ssd1306_demo.c` and `ssd1306_demo.h` into your project the same way.
- Open the `ssd1306_demo.h` and update the include path for the `ssd1306.h`:
```C
/* Original */
#include "../ssd1306.h"

/* Change to */
#include "ssd1306.h"
```
- Include the `ssd1306_demo.h` in your source file and call one of the demo functions listed in the header file (all demo functions are infinite loops):
><u>Note:</u> Demo functions take a display object and an arbitrary delay number. Read the function descriptions.
```C
#include "ssd1306_demo.h"

/* In your main.c after display initializations */
ssd1306_demo_1(&display, 0);
```

### <u>Test Files Setup</u>
- Follow the [Library Setup](#library-setup).
- Navigate to the `test` folder and copy the `ssd1306_test.c` and `ssd1306_test.h` into your project the same way.
- Open the `ssd1306_test.h` and update the include path for the `ssd1306.h`:
```C
/* Original */
#include "../ssd1306.h"

/* Change to */
#include "ssd1306.h"
```
- Include the `ssd1306_test.h` in your source file and call one of the test functions listed in the header file (all test functions are infinite loops):
><u>Note:</u> Test functions take a display object and an arbitrary delay number. Read the function descriptions.
```C
#include "ssd1306_test.h"

/* In your main.c after display initializations */
ssd1306_test_draw_shifts(&display, 0);
```