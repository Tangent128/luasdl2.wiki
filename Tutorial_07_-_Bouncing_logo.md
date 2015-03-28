Tutorial 07 - Bouncing logo
===========================

-   Tutorial 07 - Bouncing logo
    -   Preparing variables
    -   Getting the logo size
    -   Main loop
    -   Expected output
    -   Full example

The final tutorial expects you to have ran the previous tutorials. In this example, we will just bounce the Lua-SDL2 logo to the window borders.

Preparing variables
-------------------

    local running   = true
    local graphics  = { }
    local pos       = { }
    local dir       = { 1, 1 }
    local width     = 640
    local height    = 480

-   The width, height will be the window size and used to compute the borders boundary,
-   The pos table will be used to determine the Lua-SDL2 logo position,
-   The dir table is the increase position factor

Getting the logo size
---------------------

Now we need to query the logo size to determine the initial position

    local img, ret = image.load("Lua-SDL2.png")
    if not img then
    error(err)
    end

    local logo, err = rdr:createTextureFromSurface(img)
    if not logo then
    error(err)
    end

    -- Store in global graphics
    graphics.win    = win
    graphics.rdr    = rdr
    graphics.logo   = logo

    -- Get the size of the logo
    local f, a, w, h = logo:query()

    pos.x = width / 2 - w / 2
    pos.y = height / 2 - h / 2
    pos.w = 256
    pos.h = 256

Main loop
---------

In the main loop, we just increase the position and test if it goes to a border boundary, in that case we toggle the direction factor.

    while running do
    for e in SDL.pollEvent() do
    if e.type == SDL.event.Quit then
                            running = false
    end
    end

            graphics.rdr:clear()
            graphics.rdr:copy(graphics.logo, nil, pos)
            graphics.rdr:present()

            pos.x = pos.x + dir[1]
            pos.y = pos.y + dir[2]

    if dir[1] > 0 and pos.x > width - 256 then
                    dir[1] = -1
    elseif dir[1] < 0 and pos.x <= 0 then
                    dir[1] = 1
    end

    if dir[2] > 0 and pos.y > height - 256 then
                    dir[2] = -1
    elseif dir[2] < 0 and pos.y <= 0 then
                    dir[2] = 1
    end

            SDL.delay(20)
    end

Expected output
---------------

![](img/screenshot-07.png)

Full example
------------

Download [07-bouncing.tgz](file/07-bouncing.tgz)
