
<h1 >Event<a href="#Sdl-EventTable_Event" class="wiki-anchor">&para;</a></h1>


	<ul class="toc right"><li><a href="#Sdl-EventTable_Event">Event</a><ul><li><a href="#Sdl-EventTable_Table">Table</a><ul><li><a href="#Sdl-EventTable_SYNOPSIS">SYNOPSIS</a></li><li><a href="#Sdl-EventTable_FIELDS">FIELDS</a><ul><li><a href="#Sdl-EventTable_WindowEvent">WindowEvent</a></li><li><a href="#Sdl-EventTable_KeyDown-KeyUp">KeyDown, KeyUp</a></li><li><a href="#Sdl-EventTable_TextEditing">TextEditing</a></li><li><a href="#Sdl-EventTable_TextInput">TextInput</a></li><li><a href="#Sdl-EventTable_MouseMotion">MouseMotion</a></li><li><a href="#Sdl-EventTable_MouseButtonDown-MouseButtonUp">MouseButtonDown, MouseButtonUp</a></li><li><a href="#Sdl-EventTable_MouseWheel">MouseWheel</a></li><li><a href="#Sdl-EventTable_JoyAxisMotion">JoyAxisMotion</a></li><li><a href="#Sdl-EventTable_JoyBallMotion">JoyBallMotion</a></li><li><a href="#Sdl-EventTable_JoyHatMotion">JoyHatMotion</a></li><li><a href="#Sdl-EventTable_JoyButtonDown-JoyButtonUp">JoyButtonDown, JoyButtonUp</a></li><li><a href="#Sdl-EventTable_JoyDeviceAdded-JoyDeviceRemoved">JoyDeviceAdded, JoyDeviceRemoved</a></li></ul></li></ul></li></ul></li></ul>


	<p>This is the table used for handling events. Fields are dynamically set depending on the type of event.</p>


<h2 >Table<a href="#Sdl-EventTable_Table" class="wiki-anchor">&para;</a></h2>


<h3 >SYNOPSIS<a href="#Sdl-EventTable_SYNOPSIS" class="wiki-anchor">&para;</a></h3>


<pre><code class="Lua syntaxhl"><span class="CodeRay"><span class="keyword">local</span> <span class="local-variable">event</span> = <span class="map"><span class="delimiter">{</span>
    <span class="predefined">type</span>,
    ...
<span class="delimiter">}</span></span>
</span></code></pre>

<h3 >FIELDS<a href="#Sdl-EventTable_FIELDS" class="wiki-anchor">&para;</a></h3>


	<ul>
	<li><strong>type</strong>, the type of the event (see <a href="Sdl-EventType" class="wiki-page">SDL.event</a>)</li>
		<li><strong>...</strong>, the other fields defined for the specific event type</li>
	</ul>


<h4 >WindowEvent<a href="#Sdl-EventTable_WindowEvent" class="wiki-anchor">&para;</a></h4>


	<ul>
	<li><strong>windowID</strong>, the window id</li>
		<li><strong>event</strong>, the type of window event (see <a href="Sdl-EventWindow" class="wiki-page">SDL.eventWindow</a>)</li>
	</ul>


<h4 >KeyDown, KeyUp<a href="#Sdl-EventTable_KeyDown-KeyUp" class="wiki-anchor">&para;</a></h4>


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


<h4 >TextEditing<a href="#Sdl-EventTable_TextEditing" class="wiki-anchor">&para;</a></h4>


	<ul>
	<li><strong>windowID</strong>, the window id</li>
		<li><strong>text</strong>, the text as string</li>
		<li><strong>start</strong>, the location to begin editing from as integer</li>
		<li><strong>length</strong>, length of text as integer</li>
	</ul>


<h4 >TextInput<a href="#Sdl-EventTable_TextInput" class="wiki-anchor">&para;</a></h4>


	<ul>
	<li><strong>windowID</strong>, the window id</li>
		<li><strong>text</strong>, the UTF-8 string text</li>
	</ul>


<h4 >MouseMotion<a href="#Sdl-EventTable_MouseMotion" class="wiki-anchor">&para;</a></h4>


	<ul>
	<li><strong>windowID</strong>, the window id</li>
		<li><strong>x</strong>, x coordinate, relative to window </li>
		<li><strong>y</strong>, y coordinate, relative to window</li>
		<li><strong>xrel</strong>, relative motion in the x direction</li>
		<li><strong>yrel</strong>, relative motion in the y direction</li>
		<li><strong>which</strong>, the instance id</li>
		<li><strong>state</strong>, a table enumeration of all buttons pressed (see [[SDL-MouseMask|SDL.mouseMask)</li>
	</ul>


<h4 >MouseButtonDown, MouseButtonUp<a href="#Sdl-EventTable_MouseButtonDown-MouseButtonUp" class="wiki-anchor">&para;</a></h4>


	<ul>
	<li><strong>windowID</strong>, the window id</li>
		<li><strong>x</strong>, x coordinate, relative to window </li>
		<li><strong>y</strong>, y coordinate, relative to window</li>
		<li><strong>button</strong>, the mouse button (see <a href="Sdl-MouseButton" class="wiki-page">SDL.mouseButton</a>)</li>
		<li><strong>state</strong>, true if pressed</li>
	</ul>


<h4 >MouseWheel<a href="#Sdl-EventTable_MouseWheel" class="wiki-anchor">&para;</a></h4>


	<ul>
	<li><strong>windowID</strong>, the window id</li>
		<li><strong>which</strong>, which wheel</li>
		<li><strong>x</strong>, the amount scrolled horizontally</li>
		<li><strong>y</strong>, the amount scrolled vertically</li>
	</ul>


<h4 >JoyAxisMotion<a href="#Sdl-EventTable_JoyAxisMotion" class="wiki-anchor">&para;</a></h4>


	<ul>
	<li><strong>which</strong>, the joystick id</li>
		<li><strong>axis</strong>, the axis index number</li>
		<li><strong>value</strong>, the value (from -32768 to 32767)</li>
	</ul>


<h4 >JoyBallMotion<a href="#Sdl-EventTable_JoyBallMotion" class="wiki-anchor">&para;</a></h4>


	<ul>
	<li><strong>which</strong>, the joystick id</li>
		<li><strong>ball</strong>, the ball number</li>
		<li><strong>xrel</strong>, the relative motion in the x direction</li>
		<li><strong>yrel</strong>, the relative motion in the y direction</li>
	</ul>


<h4 >JoyHatMotion<a href="#Sdl-EventTable_JoyHatMotion" class="wiki-anchor">&para;</a></h4>


	<ul>
	<li><strong>which</strong>, the joystick id</li>
		<li><strong>hat</strong>, the hat number</li>
		<li><strong>value</strong>, the value (see <a href="Sdl-JoystickHat" class="wiki-page">SDL.joyHat</a>)</li>
	</ul>


<h4 >JoyButtonDown, JoyButtonUp<a href="#Sdl-EventTable_JoyButtonDown-JoyButtonUp" class="wiki-anchor">&para;</a></h4>


	<ul>
	<li><strong>which</strong>, the joystick id</li>
		<li><strong>button</strong>, the button number</li>
		<li><strong>state</strong>, the state as boolean</li>
	</ul>


<h4 >JoyDeviceAdded, JoyDeviceRemoved<a href="#Sdl-EventTable_JoyDeviceAdded-JoyDeviceRemoved" class="wiki-anchor">&para;</a></h4>


	<ul>
	<li><strong>which</strong>, the joystick id which has been added or removed</li>
	</ul>