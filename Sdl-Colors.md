Colors
======

A sequence of color. The sequence can safely mix tables and hexadecimal values.

Table
-----

### SYNOPSIS

    local sequence = {
        c1, c2, ..., cn
    }

### FIELDS

-   **c1** to **cn**, a [Color (table)](Sdl-ColorTable) or [Color (hexadecimal)](Sdl-ColorHex)

### EXAMPLE

    local colors = { { r = 10, g = 10, b = 60 }, 0xffbbcc }
