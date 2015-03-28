
<h1 >SDL.event<a href="#Sdl-EventType_SDLevent" class="wiki-anchor">&para;</a></h1>


	<p>Type of event.</p>


<h2 >Enum<a href="#Sdl-EventType_Enum" class="wiki-anchor">&para;</a></h2>


<h3 >SYNOPSIS<a href="#Sdl-EventType_SYNOPSIS" class="wiki-anchor">&para;</a></h3>


<pre><code class="Lua syntaxhl"><span class="CodeRay">SDL.event = <span class="map"><span class="delimiter">{</span>
    First,
    Quit,
    AppTerminating,
    AppLowMemory,
    AppWillEnterBackground,
    AppDidEnterBackground,
    AppWillEnterForeground,
    AppDidEnterForeground,
    WindowEvent,
    KeyDown,
    KeyUp,
    TextEditing,
    TextInput,
    MouseMotion,
    MouseButtonDown,
    MouseButtonUp,
    MouseWheel,
    JoyAxisMotion,
    JoyBallMotion,
    JoyHatMotion,
    JoyButtonDown,
    JoyButtonUp,
    JoyDeviceAdded,
    JoyDeviceRemoved,
    ControllerAxisMotion,
    ControllerButtonDown,
    ControllerButtonUp,
    ControllerDeviceAdded,
    ControllerDeviceRemoved,
    ControllerDeviceRemapped,
    FingerDown,
    FingerUp,
    FingerMotion,
    DollarGesture,
    DollarRecord,
    MultiGesture,
    ClipboardUpdate,
    DropFile,
    UserEvent,
    Last,
<span class="delimiter">}</span></span>
</span></code></pre>

<h3 >VALUES<a href="#Sdl-EventType_VALUES" class="wiki-anchor">&para;</a></h3>


	<ul>
	<li><strong>First</strong>, SDL_FIRSTEVENT</li>
		<li><strong>Quit</strong>, SDL_QUIT</li>
		<li><strong>AppTerminating</strong>, SDL_APP_TERMINATING</li>
		<li><strong>AppLowMemory</strong>, SDL_APP_LOWMEMORY</li>
		<li><strong>AppWillEnterBackground</strong>, SDL_APP_WILLENTERBACKGROUND</li>
		<li><strong>AppDidEnterBackground</strong>, SDL_APP_DIDENTERBACKGROUND</li>
		<li><strong>AppWillEnterForeground</strong>, SDL_APP_WILLENTERFOREGROUND</li>
		<li><strong>AppDidEnterForeground</strong>, SDL_APP_DIDENTERFOREGROUND</li>
		<li><strong>WindowEvent</strong>, SDL_WINDOWEVENT</li>
		<li><strong>KeyDown</strong>, SDL_KEYDOWN</li>
		<li><strong>KeyUp</strong>, SDL_KEYUP</li>
		<li><strong>TextEditing</strong>, SDL_TEXTEDITING</li>
		<li><strong>TextInput</strong>, SDL_TEXTINPUT</li>
		<li><strong>MouseMotion</strong>, SDL_MOUSEMOTION</li>
		<li><strong>MouseButtonDown</strong>, SDL_MOUSEBUTTONDOWN</li>
		<li><strong>MouseButtonUp</strong>, SDL_MOUSEBUTTONUP</li>
		<li><strong>MouseWheel</strong>, SDL_MOUSEWHEEL</li>
		<li><strong>JoyAxisMotion</strong>, SDL_JOYAXISMOTION</li>
		<li><strong>JoyBallMotion</strong>, SDL_JOYBALLMOTION</li>
		<li><strong>JoyHatMotion</strong>, SDL_JOYHATMOTION</li>
		<li><strong>JoyButtonDown</strong>, SDL_JOYBUTTONDOWN</li>
		<li><strong>JoyButtonUp</strong>, SDL_JOYBUTTONUP</li>
		<li><strong>JoyDeviceAdded</strong>, SDL_JOYDEVICEADDED</li>
		<li><strong>JoyDeviceRemoved</strong>, SDL_JOYDEVICEREMOVED</li>
		<li><strong>ControllerAxisMotion</strong>, SDL_CONTROLLERAXISMOTION</li>
		<li><strong>ControllerButtonDown</strong>, SDL_CONTROLLERBUTTONDOWN</li>
		<li><strong>ControllerButtonUp</strong>, SDL_CONTROLLERBUTTONUP</li>
		<li><strong>ControllerDeviceAdded</strong>, SDL_CONTROLLERDEVICEADDED</li>
		<li><strong>ControllerDeviceRemoved</strong>, SDL_CONTROLLERDEVICEREMOVED</li>
		<li><strong>ControllerDeviceRemapped</strong>, SDL_CONTROLLERDEVICEREMAPPED</li>
		<li><strong>FingerDown</strong>, SDL_FINGERDOWN</li>
		<li><strong>FingerUp</strong>, SDL_FINGERUP</li>
		<li><strong>FingerMotion</strong>, SDL_FINGERMOTION</li>
		<li><strong>DollarGesture</strong>, SDL_DOLLARGESTURE</li>
		<li><strong>DollarRecord</strong>, SDL_DOLLARRECORD</li>
		<li><strong>MultiGesture</strong>, SDL_MULTIGESTURE</li>
		<li><strong>ClipboardUpdate</strong>, SDL_CLIPBOARDUPDATE</li>
		<li><strong>DropFile</strong>, SDL_DROPFILE</li>
		<li><strong>UserEvent</strong>, SDL_USEREVENT</li>
		<li><strong>Last</strong>, SDL_LASTEVENT</li>
	</ul>