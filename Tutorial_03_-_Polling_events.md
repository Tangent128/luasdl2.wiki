Tutorial 03 - Polling events
============================

There are many ways to poll input events. You can use blocking functions like [SDL.waitEvent](Sdl-waitEvent) or non blocking functions like [SDL.pollEvent](Sdl-pollEvent). The first one will blocks indefinitely until an event comes while the second iterate over all ready events.

Except if you really need synchronous scenarios, one should use [SDL.pollEvent](Sdl-pollEvent).

Reading events
--------------

To read events, just calls [SDL.pollEvent](Sdl-pollEvent) in a for loop. It returns a table with the information about the event. See [Event](Sdl-EventTable) for more information about the events.

        while running do
                --
                -- Iterate over all events, this function does not block.
                --
                for e in SDL.pollEvent() do
                        if e.type == SDL.event.Quit then
                                running = false
                        elseif e.type == SDL.event.KeyDown then
                                print(string.format("key down: %d -> %s", e.keysym.sym, SDL.getKeyName(e.keysym.sym)))
                        elseif e.type == SDL.event.MouseWheel then
                                print(string.format("mouse wheel: %d, x=%d, y=%d", e.which, e.x, e.y))
                        elseif e.type == SDL.event.MouseButtonDown then
                                print(string.format("mouse button down: %d, x=%d, y=%d", e.button, e.x, e.y))
                        elseif e.type == SDL.event.MouseMotion then
                                print(string.format("mouse motion: x=%d, y=%d", e.x, e.y))
                        end
                end
        end

In that example, we check the type of event and then we used the fields available for the more common events.

Full example
------------

Download [03-events.tgz](file/03-events.tgz)
