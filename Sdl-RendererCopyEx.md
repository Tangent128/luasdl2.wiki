Renderer:copyEx
===============

Copy texture to the renderer. The table may or must have the following fields:

-   **texture**, the texture (see [Texture](Sdl-TextureObject))
-   **source**, (optional) the source rectangle (see [Rect](Sdl-Rect))
-   **destination**, (optional) the destination rectangle (see [Rect](Sdl-Rect))
-   **angle**, (optional) the angle
-   **center**, (optional) the center point (see [Point](Sdl-Point))
-   **flip**, (optional) the flip (see [SDL.rendererFlip](Sdl-RendererFlip))

Method
------

### SYNOPSIS

```lua
ret, err = function Renderer:copyEx({
             texture     = texture,
             source      = {x = 0 , y = 0, w = 10, h = 20},
             destination = nil,                            -- copy to whole destination rectangle
             nil,                                          -- no angle
             nil,                                          -- no center
             flip        = SDL.rendererFlip.Horizontal,    -- do horizontal flip
})
```

### ARGUMENTS

-   params, the parameters

### RETURNS

-   ret, true on success or false
-   err, the error message

