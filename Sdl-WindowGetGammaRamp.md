Window:getGammaRamp
===================

Use this function to get the gamma ramp for a window.

Method
------

### SYNOPSIS

    gamma = function Window:getGammaRamp()

### RETURNS

-   gamma, a sequence table with 3 tables of 256 integers in the following order: red, green blue

### EXAMPLES

    local gamma = win:getGammaRamp()

    print("Red")
    for i = 1, 256 do
    print(string.format("%d", gamma[1][i]))
    end

    print("Green")
    for i = 1, 256 do
    print(string.format("%d", gamma[2][i]))
    end

    print("Blue")
    for i = 1, 256 do
    print(string.format("%d", gamma[3][i]))
    end
