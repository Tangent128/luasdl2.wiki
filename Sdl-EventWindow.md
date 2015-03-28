
<h1 >SDL.eventWindow<a href="#Sdl-EventWindow_SDLeventWindow" class="wiki-anchor">&para;</a></h1>


	<p>Window event.</p>


<h2 >Enum<a href="#Sdl-EventWindow_Enum" class="wiki-anchor">&para;</a></h2>


<h3 >SYNOPSIS<a href="#Sdl-EventWindow_SYNOPSIS" class="wiki-anchor">&para;</a></h3>


<pre><code class="Lua syntaxhl"><span class="CodeRay">SDL.eventWindow = <span class="map"><span class="delimiter">{</span>
    Shown,
    Hidden,
    Exposed,
    Moved,
    Resized,
    SizeChanged,
    Minimized,
    Maximized,
    Restored,
    Enter,
    Leave,
    FocusGained,
    FocusLost,
    Close
<span class="delimiter">}</span></span>
</span></code></pre>

<h3 >VALUES<a href="#Sdl-EventWindow_VALUES" class="wiki-anchor">&para;</a></h3>


	<ul>
	<li><strong>Shown</strong>, SDL_WINDOWEVENT_SHOWN</li>
		<li><strong>Hidden</strong>, SDL_WINDOWEVENT_HIDDEN</li>
		<li><strong>Exposed</strong>, SDL_WINDOWEVENT_EXPOSED</li>
		<li><strong>Moved</strong>, SDL_WINDOWEVENT_MOVED</li>
		<li><strong>Resized</strong>, SDL_WINDOWEVENT_RESIZED</li>
		<li><strong>SizeChanged</strong>, SDL_WINDOWEVENT_SIZE_CHANGED</li>
		<li><strong>Minimized</strong>, SDL_WINDOWEVENT_MINIMIZED</li>
		<li><strong>Maximized</strong>, SDL_WINDOWEVENT_MAXIMIZED</li>
		<li><strong>Restored</strong>, SDL_WINDOWEVENT_RESTORED</li>
		<li><strong>Enter</strong>, SDL_WINDOWEVENT_ENTER</li>
		<li><strong>Leave</strong>, SDL_WINDOWEVENT_LEAVE</li>
		<li><strong>FocusGained</strong>, SDL_WINDOWEVENT_FOCUS_GAINED</li>
		<li><strong>FocusLost</strong>, SDL_WINDOWEVENT_FOCUS_LOST</li>
		<li><strong>Close</strong>, SDL_WINDOWEVENT_CLOSE</li>
	</ul>