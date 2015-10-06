Surface:getRawPixel
============

Get the raw (opaque) pixel value as lua-string at specified coordinates.

Method
------

### SYNOPSIS

    local surface = image.load('/path/to/image')
    local value = surface:getRawPixel(5, 10)

### RETURNS

Opaque pixel value as lua binary string. 

### Warning

The opaque pixel value is surface-format dependent as well as architecture-dependent, so the method use is not intended to analyze pixel content (i.e. get RGB-componets), but its valid to test opaque pixels for equality or non-equality.