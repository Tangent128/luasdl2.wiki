
<h1 >SDL.window<a href="#Sdl-WindowFlags_SDLwindow" class="wiki-anchor">&para;</a></h1>


	<p>An enumeration of window states.</p>


<h2 >Enum<a href="#Sdl-WindowFlags_Enum" class="wiki-anchor">&para;</a></h2>


<h3 >SYNOPSIS<a href="#Sdl-WindowFlags_SYNOPSIS" class="wiki-anchor">&para;</a></h3>


<pre><code class="Lua syntaxhl"><span class="CodeRay">SDL.window = <span class="map"><span class="delimiter">{</span>
    Fullscreen,
    Desktop,
    OpenGL,
    Shown,
    Hidden,
    Borderless,
    Resizable,
    Minimized,
    Maximized,
    InputGrabbed,
    InputFocused,
    MouseFocused,
    Foreign
<span class="delimiter">}</span></span>
</span></code></pre>

<h3 >VALUES<a href="#Sdl-WindowFlags_VALUES" class="wiki-anchor">&para;</a></h3>


	<ul>
	<li><strong>Fullscreen</strong>, fullscreen window</li>
		<li><strong>Desktop</strong>, fullscreen window at the current desktop resolution</li>
		<li><strong>OpenGL</strong>, window usable with OpenGL context</li>
		<li><strong>Shown</strong>, window is visible</li>
		<li><strong>Hidden</strong>, window is not visible</li>
		<li><strong>Borderless</strong>, no window decoration</li>
		<li><strong>Resizable</strong>, window can be resized</li>
		<li><strong>Minimized</strong>, window is minimized</li>
		<li><strong>Maximized</strong>, window is maximized</li>
		<li><strong>InputGrabbed</strong>, window has grabbed input focus</li>
		<li><strong>InputFocused</strong>, window has input focus</li>
		<li><strong>MouseFocused</strong>, window has mouse focus</li>
		<li><strong>Foreign</strong>, window not created by SDL</li>
	</ul>