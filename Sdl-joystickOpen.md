
<h1 >SDL.joystickOpen<a href="#Sdl-joystickOpen_SDLjoystickOpen" class="wiki-anchor">&para;</a></h1>


	<p>Open a joystick by index.</p>


<h2 >Function<a href="#Sdl-joystickOpen_Function" class="wiki-anchor">&para;</a></h2>


<h3 >SYNOPSIS<a href="#Sdl-joystickOpen_SYNOPSIS" class="wiki-anchor">&para;</a></h3>


<pre><code class="Lua syntaxhl"><span class="CodeRay">joy, err = <span class="keyword">function</span> SDL.<span class="function">joystickOpen</span>(index)
</span></code></pre>

<h3 >ARGUMENTS<a href="#Sdl-joystickOpen_ARGUMENTS" class="wiki-anchor">&para;</a></h3>


	<ul>
	<li>index, the joystick index</li>
	</ul>


<h3 >RETURNS<a href="#Sdl-joystickOpen_RETURNS" class="wiki-anchor">&para;</a></h3>


	<ul>
	<li>joy, the joystick object or nil on failure (see <a href="Sdl-JoystickObject" class="wiki-page">Joystick</a>)</li>
		<li>err, the error message</li>
	</ul>