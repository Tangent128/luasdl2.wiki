ttf.open
========

Open a font by path.

Function
--------

### SYNOPSIS

    f, err = function ttf.open(path)

### ARGUMENTS

-   path, the path to the font file

### RETURNS

-   f, the font object or nil on failure (see [Font](Ttf-FontObject))
-   err, the error message

ttf.open
========

Open a font by RWops.

Function
--------

### SYNOPSIS

    f, err = function ttf.open(rwops)

### ARGUMENTS

-   rwops, the RWops (see RWops)

### RETURNS

-   f, the font object or nil on failure (see [Font](Ttf-FontObject))
-   err, the error message

