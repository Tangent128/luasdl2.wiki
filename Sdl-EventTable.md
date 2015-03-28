
<h1 >Event</h1>


<ul class="toc right"><li><a >Event</a><ul><li><a >Table</a><ul><li><a >SYNOPSIS</a></li><li><a >FIELDS</a><ul><li><a >WindowEvent</a></li><li><a >KeyDown, KeyUp</a></li><li><a >TextEditing</a></li><li><a >TextInput</a></li><li><a >MouseMotion</a></li><li><a >MouseButtonDown, MouseButtonUp</a></li><li><a >MouseWheel</a></li><li><a >JoyAxisMotion</a></li><li><a >JoyBallMotion</a></li><li><a >JoyHatMotion</a></li><li><a >JoyButtonDown, JoyButtonUp</a></li><li><a >JoyDeviceAdded, JoyDeviceRemoved</a></li></ul></li></ul></li></ul></li></ul>


<p>This is the table used for handling events. Fields are dynamically set depending on the type of event.</p>


<h2 >Table</h2>


<h3 >SYNOPSIS</h3>


<pre><code class="Lua syntaxhl"><span class="CodeRay"><span class="keyword">local</span> <span class="local-variable">event</span> = <span class="map"><span class="delimiter">{</span>
<span class="predefined">type</span>,
    ...
<span class="delimiter">}</span></span>
</span></code></pre>

<h3 >FIELDS</h3>


<ul>
<li><strong>type</strong>, the type of the event (see <a href="Sdl-EventType" class="wiki-page">SDL.event</a>)</li>
<li><strong>...</strong>, the other fields defined for the specific event type</li>
</ul>


<h4 >WindowEvent</h4>


<ul>
<li><strong>windowID</strong>, the window id</li>
<li><strong>event</strong>, the type of window event (see <a href="Sdl-EventWindow" class="wiki-page">SDL.eventWindow</a>)</li>
</ul>


<h4 >KeyDown, KeyUp</h4>


<ul>
<li><strong>windowID</strong>, the window id</li>
<li><strong>state</strong>, the button state</li>
<li><strong>repeat</strong>, the repeat state</li>
<li><strong>keysym</strong>, a table

<ul>
<li><strong>scancode</strong>, the scancode (see <a href="Sdl-Scancode" class="wiki-page">SDL.scancode</a>)</li>
<li><strong>sym</strong>, the key symbol (see <a href="Sdl-Key" class="wiki-page">SDL.key</a>)</li>
<li><strong>mod</strong>, a table enumeration (see <a href="Sdl-Keymod" class="wiki-page">SDL.keymod</a>)</li>
</ul></li>
</ul>


<h4 >TextEditing</h4>


<ul>
<li><strong>windowID</strong>, the window id</li>
<li><strong>text</strong>, the text as string</li>
<li><strong>start</strong>, the location to begin editing from as integer</li>
<li><strong>length</strong>, length of text as integer</li>
</ul>


<h4 >TextInput</h4>


<ul>
<li><strong>windowID</strong>, the window id</li>
<li><strong>text</strong>, the UTF-8 string text</li>
</ul>


<h4 >MouseMotion</h4>


<ul>
<li><strong>windowID</strong>, the window id</li>
<li><strong>x</strong>, x coordinate, relative to window </li>
<li><strong>y</strong>, y coordinate, relative to window</li>
<li><strong>xrel</strong>, relative motion in the x direction</li>
<li><strong>yrel</strong>, relative motion in the y direction</li>
<li><strong>which</strong>, the instance id</li>
<li><strong>state</strong>, a table enumeration of all buttons pressed (see [[SDL-MouseMask|SDL.mouseMask)</li>
</ul>


<h4 >MouseButtonDown, MouseButtonUp</h4>


<ul>
<li><strong>windowID</strong>, the window id</li>
<li><strong>x</strong>, x coordinate, relative to window </li>
<li><strong>y</strong>, y coordinate, relative to window</li>
<li><strong>button</strong>, the mouse button (see <a href="Sdl-MouseButton" class="wiki-page">SDL.mouseButton</a>)</li>
<li><strong>state</strong>, true if pressed</li>
</ul>


<h4 >MouseWheel</h4>


<ul>
<li><strong>windowID</strong>, the window id</li>
<li><strong>which</strong>, which wheel</li>
<li><strong>x</strong>, the amount scrolled horizontally</li>
<li><strong>y</strong>, the amount scrolled vertically</li>
</ul>


<h4 >JoyAxisMotion</h4>


<ul>
<li><strong>which</strong>, the joystick id</li>
<li><strong>axis</strong>, the axis index number</li>
<li><strong>value</strong>, the value (from -32768 to 32767)</li>
</ul>


<h4 >JoyBallMotion</h4>


<ul>
<li><strong>which</strong>, the joystick id</li>
<li><strong>ball</strong>, the ball number</li>
<li><strong>xrel</strong>, the relative motion in the x direction</li>
<li><strong>yrel</strong>, the relative motion in the y direction</li>
</ul>


<h4 >JoyHatMotion</h4>


<ul>
<li><strong>which</strong>, the joystick id</li>
<li><strong>hat</strong>, the hat number</li>
<li><strong>value</strong>, the value (see <a href="Sdl-JoystickHat" class="wiki-page">SDL.joyHat</a>)</li>
</ul>


<h4 >JoyButtonDown, JoyButtonUp</h4>


<ul>
<li><strong>which</strong>, the joystick id</li>
<li><strong>button</strong>, the button number</li>
<li><strong>state</strong>, the state as boolean</li>
</ul>


<h4 >JoyDeviceAdded, JoyDeviceRemoved</h4>


<ul>
<li><strong>which</strong>, the joystick id which has been added or removed</li>
</ul>