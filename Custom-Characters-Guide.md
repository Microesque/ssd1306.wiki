Custom characters allow you to display unique characters, or characters that don't exist in your font. Like font characters, they use the cursor and automatically advance it as they are printed. They are also affected by the font scaling the same way, so they behave exactly like normal font characters.

Note that you don't need to have a font defined to use custom characters. Meaning, you could print anything just by using custom characters.

Creating and displaying custom characters is straightforward. The only real hurdle is creating the bitmap and the glyph for the characters. Below is an example walkthrough of the process.

---

Imagine that you are trying to display a smiley face like this:
<div style="text-align: left;">
<img src="./images/Custom_Character_1.png" alt="img" width="550">
</div>

We need to create an `ssd1306_custom_char` structure for this character. The structure members are:
```C
struct ssd1306_custom_char {
    uint8_t *bitmap;    /* Pointer to the bitmap of the character */
    uint8_t width;      /* Width of the bitmap */
    uint8_t height;     /* Height of the bitmap */
    int8_t x_offset;    /* x offset of the bitmap */
    int8_t y_offset;    /* y offset of the bitmap */
    uint8_t x_advance;  /* Cursor advance amount after printing */
};
```

First, imagine the same characters on a grid and mark the smallest possible rectangle that covers your custom character. Here it's marked with yellow.
<div style="text-align: left;">
<img src="./images/Custom_Character_2.png" alt="img" width="1100">
</div>

The `bitmap` can be obtained by iterating over the pixels within the rectangle. Start from the top left until you reach the bottom right as shown. `1` means the pixel is on, and `0` means the pixel is off. After the iteration, package these bits into bytes from left to right. If the last byte can't be completed, pad it with zeroes. These bytes will be your bitmap array in order.
<div style="text-align: left;">
<img src="./images/Custom_Character_3.png" alt="img" width="1100">
</div>

To find the rest of the structure members, mark the position of:
- `red` : The current cursor (after the character `O` in this case)
- `pink` : Where you want the cursor to be after printing your custom character
- `blue` : Top left pixel of your rectangle

The member values are found as:
- `width` and `height` values are the width and height of the yellow rectangle.
- `x_offset` is the horizontal distance between the current cursor and the top left of your bitmap.
- `y_offset` is the vertical distance between the current cursor and the top left of your bitmap.
- `x_advance` is the horizontal distance between the current cursor and the cursor after printing.
<div style="text-align: left;">
<img src="./images/Custom_Character_4.png" alt="img" width="1100">
</div>

The final structure after finding these values:
```C
uint8_t smiley_bitmap[] = {
    0b01010010, 0b10000001, 0b00010111, 0b00000000
};
struct ssd1306_custom_char smiley_char = {
    smiley_bitmap, 5, 5, 0, -4, 6
}
```

To print the custom character, use the `ssd1306_draw_char_custom()` function. The arguments are:
>- **Arg1:** The address of your `ssd1306_display` structure.
>- **Arg2:** The address of your `ssd1306_custom_char` structure.
```C
ssd1306_draw_char_custom(&display, &smiley_char);
```

The final source code looks like:
```C
uint8_t smiley_bitmap[] = {
    0b01010010, 0b10000001, 0b00010111, 0b00000000
};
struct ssd1306_custom_char smiley_char = {
    smiley_bitmap, 5, 5, 0, -4, 6
};

ssd1306_draw_str(&display, "HELLO");
ssd1306_draw_char_custom(&display, &smiley_char);
ssd1306_display_update(&display);
```
