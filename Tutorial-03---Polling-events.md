Tutorial 03 - Polling events
============================

There are many ways to poll input events.
The blocking function [SDL.waitEvent](Sdl-waitEvent) will wait indefinitely until an event happens.
The non-blocking function [SDL.pollEvent](Sdl-pollEvent) will iterate over all ready events.

Except if you really need synchronous scenarios, [SDL.pollEvent](Sdl-pollEvent) should be used.

Download full example: [03-events.tgz](file/03-events.tgz)

Reading events
--------------

To read events, call [SDL.pollEvent](Sdl-pollEvent) in a for loop. It returns a table with the information about the event. See [Event](Sdl-EventTable) for more information about the events.

```lua
while running do
    -- Iterate over all events, this function does not block.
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
    -- To avoid wasting processor time waiting for events by constantly spinning in a loop.
    -- The actual code may contain drawing the next frame here (or maybe at the beginning of the loop). Perhaps you will need a variable instead of a constant, or just use a timer.
    SDL.delay(100)
end
```
In this example we check the event's type and then log information about select event types.
