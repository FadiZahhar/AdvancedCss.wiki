CSS (Cascading Style Sheets) units are fundamental when designing and building web layouts. They allow designers and developers to specify dimensions, spacing, font sizes, and other style properties. Understanding the various units available can be key to responsive and flexible design.

Here are the main types of CSS units:

1. **Absolute Units**:
   - `px`: Pixels. They are a dot on the screen, but the size can vary depending on the screen's resolution.
   - `pt`: Points. Generally used for print media. 1pt = 1/72 of an inch.
   - `pc`: Picas. Mostly used in print media. 1pc = 12pt.
   - `mm`: Millimeters.
   - `cm`: Centimeters.
   - `in`: Inches. 1in = 96px = 2.54cm (by default, but can vary based on the device).

2. **Relative Units**:
   - `em`: Relative to the font-size of the element. 1em is equal to the current font size. So if an element has a font size of 16px, then `2em` would be 32px.
   - `rem`: Relative to the font-size of the root element (usually the `<html>` element). If the root font size is 16px, then `2rem` would be 32px, regardless of the local element's font size.
   - `%`: Percentage. Often relative to the parent element's size or some other reference value.
   - `vh`: Viewport Height. 1vh is 1% of the viewport's height.
   - `vw`: Viewport Width. 1vw is 1% of the viewport's width.
   - `vmin`: Smaller of vh and vw. 1vmin is 1% of the smaller dimension between viewport height and width.
   - `vmax`: Larger of vh and vw. 1vmax is 1% of the larger dimension between viewport height and width.
   - `ch`: Relative to the width of the "0" (zero) character of the current font.
   - `ex`: Relative to the height of the "x" character of the current font.

3. **Flexible Units**:
   - `fr`: Represents a fraction of the available space in grid containers.

4. **Resolution Units** (used mainly with media queries):
   - `dpi`: Dots Per Inch.
   - `dpcm`: Dots Per Centimeter.
   - `dppx`: Dots Per Pixel.

When creating responsive designs, it's generally advisable to use relative units like `em`, `rem`, `vh`, and `vw` rather than sticking to absolute units like `px`. This ensures that your designs can adapt to different screen sizes, resolutions, and user preferences. 

However, in some contexts (like defining border widths or shadow offsets), using `px` can be reasonable, because these visual details might be too subtle when solely relying on relative units. 

It's always important to test designs on multiple devices and screen sizes to ensure they work as intended.