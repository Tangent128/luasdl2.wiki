Window:setHitTest
=====================

Use this function to set the [Window][]'s SDL_WindowHitTest callback.  See [SDL_SetWindowHitTest](https://wiki.libsdl.org/SDL_SetWindowHitTest) for more details.

It is highly recommended that this function is only called from the main thread, i.e. the thread that initializes video and calls SDL_PollEvent.

Available for SDL >= 2.0.4 and Lua >= 5.2.

Method
------

### Synopsis:

    ok, err = function Window:setHitTest(callback)

### Arguments:

-   callback, the HitTest callback function or nil to clear the callback

### Returns:

-   ok, true if the method succeeded or nil otherwise
-   err, the error message if the method failed

Window HitTest Callback
-----------------------

The callback used in Window:setHitTest().

### Synopsis:

    result = function callback(win, point)

### Arguments:

-   win, the [Window][] being hit-tested.
-   point, a [Rect](SDL-Rect) describing the point being tested.

### Returns:

-   result, a [SDL.hitTestResult](SDL-HitTestResult) indicating the hit test result

[Window]: SDL-WindowObject