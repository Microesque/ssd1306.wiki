# Overview
- [General Considerations](#general-considerations)
- [Same I2C Bus with Different Addresses](#same-i2c-bus-with-different-addresses)
- [Multiple I2C Busses](#multiple-i2c-busses)
- [Same I2C Bus with a Multiplexer (e.g., TCA9548A)](#i2c-multiplexers-eg-tca9548a)

---

# General Considerations
Since this is an object-oriented library, setting up multiple displays is as simple as initializing multiple display objects. There are some things to consider however:
- Unfortunately, the `SSD1306` driver only supports two possible addresses (either `0x3C` or `0x3D`). Meaning, you can have at most two independent displays per I2C bus.
- If you want to show the same content on multiple displays, initializing a single display is all you need. Connect the displays on the same I2C bus, and make sure they have the same address.
- If you want independent buffer contents for each display, define a separate buffer array for each one. However, if memory is limited, you have the option to share a single buffer across multiple displays. The `display` and `getter/setter` functions will operate independently, even with a shared buffer. However, the `draw` functions will affect all displays sharing the buffer. To display different content on shared displays, you'll need to clear and redraw the entire buffer for each display after updating one.

---

# Same I2C Bus with Different Addresses
To use multiple displays with different addresses on the same I2C bus, simply initialize the displays with the same `i2c_write()` implementation.
```C
/* Your i2c_write() implementation */

static struct ssd1306_display display1;  /* 128x64 - I2C address 0x3C */
static struct ssd1306_display display2;  /* 128x64 - I2C address 0x3D */

/* display1 */
static uint8_t display_array1[SSD1306_ARRAY_SIZE_64];
ssd1306_init(&display1, 0x3C, SSD1306_DISPLAY_TYPE_64, display_array1, i2c_write);

/* display2 */
static uint8_t display_array2[SSD1306_ARRAY_SIZE_64];
ssd1306_init(&display2, 0x3D, SSD1306_DISPLAY_TYPE_64, display_array2, i2c_write);
```

---

# Multiple I2C Busses
To use multiple displays with different I2C buses, simply define separate `i2c_write()` functions for each I2C hardware.
```C
/* Your i2c1_write() implementation for I2C1 module */

/* Your i2c2_write() implementation for I2C2 module */

static struct ssd1306_display display1;  /* 128x64 - I2C address 0x3C */
static struct ssd1306_display display2;  /* 128x64 - I2C address 0x3C */

/* display1 */
static uint8_t display_array1[SSD1306_ARRAY_SIZE_64];
ssd1306_init(&display1, 0x3C, SSD1306_DISPLAY_TYPE_64, display_array1, i2c1_write);

/* display2 */
static uint8_t display_array2[SSD1306_ARRAY_SIZE_64];
ssd1306_init(&display2, 0x3C, SSD1306_DISPLAY_TYPE_64, display_array2, i2c2_write);
```

---

# I2C Multiplexers (e.g., TCA9548A)
The simplest way to overcome the "maximum two displays per I2C bus" limit is by using an I2C multiplexer. An I2C multiplexer sits between the master and slave devices, routing communication between multiple I2C buses through its channels.

Below is an example of managing 4 displays independently with a single I2C bus. The example uses an STM32 microcontroller with a popular `TCA9548A` I2C multiplexer breakout board.

### <u>TCA9548A Overview</u>
Below are the pin descriptions for `TCA9548A`. These breakout boards come with pull-up/pull-down resistors on some of the pins, but we'll connect all lines accordingly for demonstration purposes.
| Pin       | Description              |
| --------- | ------------------------ |
| **VCC**   | Supply voltage           |
| **GND**   | Ground                   |
| **SDA**   | Serial data source       |
| **SCL**   | Serial clock source      |
| **RESET** | Active-low reset input   |
| **Ax**    | Address inputs           |
| **SDx**   | Serial data channel 0-7  |
| **SCx**   | Serial clock channel 0-7 |

The working principle of `TCA9548A` is straightforward. It is an I2C-controlled device with a single 8-bit register. Each bit in the register corresponds to the selected or deselected state of one of the eight multiplexed I2C channels. Selecting a channel directs all bidirectional serial communication from the source to that channel.

The diagrams from the [datasheet](https://www.ti.com/lit/ds/symlink/`TCA9548A`.pdf) illustrate the complete I2C transaction required to select and deselect channels.
<div style="text-align: left;">
<img src="./images/I2C_Multiplexer_Transaction.png" alt="img" width="700">
</div>

### <u>Circuit Diagram</u>
<div style="text-align: left;">
<img src="./images/I2C_Multiplexer_Diagram.png" alt="img" width="1000">
</div>

> <u>Notes:</u>
> - The STM32 micro has internal pull-ups for its SDA and SCL lines, so no external resistors are required.
> - All **Ax** pins of the `TCA9548A` are tied to ground, so the resulting 7-bit address for it is `0x70`.
> - `Display-1` and `Display-2` are connected to channel 7 of the `TCA9548A`, while `Display-3` and `Display-4` are connected to channel 6. 

### <u>Source Code</u>
```C
/* Other includes... */

#include "ssd1306.h"

void i2c_write_c7(uint8_t *data, uint16_t length) {
	/* Select TCA9548A channel 7 */
	uint8_t channel = (1 << 7);
    HAL_I2C_Master_Transmit(&hi2c1, (0x70 << 1), &channel, 1, 1000);

    /* Send display commands (first byte is 8-bit write address) */
    uint8_t address = *data;
    HAL_I2C_Master_Transmit(&hi2c1, address, ++data, --length, 1000);
}

void i2c_write_c6(uint8_t *data, uint16_t length) {
	/* Select TCA9548A channel 6 */
	uint8_t channel = (1 << 6);
    HAL_I2C_Master_Transmit(&hi2c1, (0x70 << 1), &channel, 1, 1000);

    /* Send display commands (first byte is 8-bit write address) */
    uint8_t address = *data;
    HAL_I2C_Master_Transmit(&hi2c1, address, ++data, --length, 1000);
}

int main(void) {
    /* System setup... */

    /* Display-1 */
	static struct ssd1306_display display1;
	static uint8_t display_array1[SSD1306_ARRAY_SIZE_64];
	ssd1306_init(&display1, 0x3C, SSD1306_DISPLAY_TYPE_64 display_array1, i2c_write_c7);

    /* Display-2 */
	static struct ssd1306_display display2;
	static uint8_t display_array2[SSD1306_ARRAY_SIZE_64];
	ssd1306_init(&display2, 0x3D, SSD1306_DISPLAY_TYPE_64 display_array2, i2c_write_c7);

    /* Display-3 */
	static struct ssd1306_display display3;
	static uint8_t display_array3[SSD1306_ARRAY_SIZE_64];
	ssd1306_init(&display3, 0x3C, SSD1306_DISPLAY_TYPE_64 display_array3, i2c_write_c6);

    /* Display-4 */
	static struct ssd1306_display display4;
	static uint8_t display_array4[SSD1306_ARRAY_SIZE_64];
	ssd1306_init(&display4, 0x3D, SSD1306_DISPLAY_TYPE_64 display_array4, i2c_write_c6);

    /* Draw functions... */
}
```