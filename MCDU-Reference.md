## New page template
```lua
-------------------------------------------------------------------------------
-- A32NX Freeware Project
-- Copyright (C) 2020
-------------------------------------------------------------------------------
-- LICENSE: GNU General Public License v3.0
--
--    This program is free software: you can redistribute it and/or modify
--    it under the terms of the GNU General Public License as published by
--    the Free Software Foundation, either version 3 of the License, or
--    (at your option) any later version.
--
--    Please check the LICENSE file in the root of the repository for further
--    details or check <https://www.gnu.org/licenses/>
-------------------------------------------------------------------------------

local THIS_PAGE = MCDU_Page:new({id=502})

function THIS_PAGE:render(mcdu_data)
    self:set_title(mcdu_data, "MY TITLE")

    self:set_line(mcdu_data, MCDU_LEFT, 4, "PAGE NOT YET IMPLEMENTED", MCDU_LARGE, ECAM_MAGENTA)
end

mcdu_pages[THIS_PAGE.id] = THIS_PAGE
```

## Base class for pages

```lua 
function MCDU_Page:new (o)
```
The constructor for the class

```lua 
function MCDU_Page:render(mcdu_data)
```
This is the main method of a page: it draws everything and it is called every time the MCDU screen is refreshed (i.e., every 1 second or when necessary due to external events). You **MUST** implement this method.

```lua 
function MCDU_Page:L1(mcdu_data)
function MCDU_Page:L2(mcdu_data)
function MCDU_Page:L3(mcdu_data)
function MCDU_Page:L4(mcdu_data)
function MCDU_Page:L5(mcdu_data)
function MCDU_Page:L6(mcdu_data)
function MCDU_Page:R1(mcdu_data)
function MCDU_Page:R2(mcdu_data)
function MCDU_Page:R3(mcdu_data)
function MCDU_Page:R4(mcdu_data)
function MCDU_Page:R5(mcdu_data)
function MCDU_Page:R6(mcdu_data)
```
Left/Right buttons callbacks, they are called when the user presses the button. You may or may not implement them. The default action is "do nothing" and it shows "NOT ALLOWED" in the scratchpad.

```lua 
function MCDU_Page:Slew_Left(mcdu_data)
function MCDU_Page:Slew_Right(mcdu_data)
function MCDU_Page:Slew_Up(mcdu_data)
function MCDU_Page:Slew_Down(mcdu_data)
```
Arrow buttons callbacks, they are called when the user presses the button. You may or may not implement them. The default action is "do nothing" and it shows "NOT ALLOWED" in the scratchpad.

```lua
function MCDU_Page:set_line(mcdu_data, align, idx, text, size, color)
```
Called inside `render()` draw something on the `idx`-th line of the MCDU. You should not override this method usually.

Parameters:
 * `align`: can be `MCDU_LEFT`, `MCDU_RIGHT`, or `MCDU_CENTER` (see note* for the use of CENTER)
 * `idx`: the line where you want to print, in the range [1;6]
 * `text`: the text to print
 * `size`: it can be MCDU_SMALL or `MCDU_LARGE`. **Note**: you can print both large and text, it changes the line where to print. Printing in small, it prints just over the corresponding large line. In order to print a small text inside the big row, you have to use the function `mcdu_format_force_to_small`.
 * `color`: any usual color of `global_constants.lua`. If not provided, default is ECAM_WHITE.


```lua
function MCDU_Page:new_multi_line(mcdu_data, align, idx, size)
```
Start (or reset) a new multi-line environment (see `MCDU_Page:set_line` for parameters).

```lua
function MCDU_Page:add_multi_line(mcdu_data, align, idx, text, size, color)
```
Add a new component to the multi-line environment (see `MCDU_Page:set_line` for parameters).

```lua
function MCDU_Page:set_title(mcdu_data, text, color)
```
Set a MCDU_LARGE title for the page all with the same color and aligned at center. It replaces any previous title.
 * `text`: the text of your title
 * `color`: any usual color of `global_constants.lua`. If not provided, default is ECAM_WHITE.

```lua
function MCDU_Page:set_small_title(mcdu_data, text, color)
```
Set a MCDU_SMALL title for the page all with the same color and aligned at center. It replaces any previous title.
 * `text`: the text of your title
 * `color`: any usual color of `global_constants.lua`. If not provided, default is ECAM_WHITE.

```lua
function MCDU_Page:set_multi_title(mcdu_data, array_text_color)
```
Set a title composed of a mix of small/large or different colors. It replaces any previous title. 
Parameters:
 * `array_text_color`: it is a table in the format `{{txt="TEST", col=ECAM_GREEN, size=MCDU_SMALL}, ...}`

```lua
function MCDU_Page:set_lr_arrows(mcdu_data, value)
```
It shows the left-right arrows on the top-right of the MCDU
 * `value`: A boolean value: do you want the l/r arrows or not?

```lua
function MCDU_Page:set_updn_arrows_bottom(mcdu_data, value)
```
It shows the up-down arrows on the bottom-right of the MCDU
 * `value`: A boolean value: do you want the u/d arrows or not?
**NOTE**: This is subject to change very soon to allow separate up and down

```lua
function MCDU_Page:exec_render(mcdu_data)
function MCDU_Page:press_button(mcdu_data, val)
```
These are for internal use only. You should not override these methods usually.

## Common helper functions - Inputs
See `MCDU/inputs.lua`.

```lua
function mcdu_get_entry_simple(mcdu_data, expected_formats, preserve_entry)
```
...

```lua
function mcdu_get_entry(mcdu_data, format_a, format_b, dont_reset_entry)
```
...

## Common helper functions - Data Format
See `MCDU/format.lua`.

```lua
function mcdu_format_force_to_small(text)
```
Change the string `text` with a special representation that allows the letters to be printed in MCDU_SMALL even if declared as MCDU_LARGE. This is useful when you have mixed large/small text or in some pages where small text is printed on MCDU_LARGE lines. It returns a string.

```lua
function mcdu_lat_lon_to_str(lat, lon)
```
Convert a lat/lon in floating point format to the string format used by MCDU. It returns a string.


## Common helper functions - Pages & Messages
See `MCDU/common_MCDU.lua`.

```lua
function mcdu_open_page(mcdu_data, id)
```
Open the page with number `id`.

```lua
function mcdu_force_update(mcdu_data)
```
Force a page update (usually not needed to do it manually).

```lua
function mcdu_send_message(mcdu_data, message)
```
Send a new message to the scratchpad.
