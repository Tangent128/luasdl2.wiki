
<h1 >SDL.joystickIsHaptic<a href="#Sdl-joystickIsHaptic_SDLjoystickIsHaptic" class="wiki-anchor">&para;</a></h1>


	<p>Check if the joystick is an haptic device.</p>


<h2 >Function<a href="#Sdl-joystickIsHaptic_Function" class="wiki-anchor">&para;</a></h2>


<h3 >SYNOPSIS<a href="#Sdl-joystickIsHaptic_SYNOPSIS" class="wiki-anchor">&para;</a></h3>


<pre><code class="Lua syntaxhl"><span class="CodeRay">status, err = <span class="keyword">function</span> SDL.<span class="function">joystickIsHaptic</span>(joy)
</span></code></pre>

<h3 >ARGUMENTS<a href="#Sdl-joystickIsHaptic_ARGUMENTS" class="wiki-anchor">&para;</a></h3>


	<ul>
	<li>joy, the joystick (see <a href="Sdl-JoystickObject" class="wiki-page">Joystick</a>)</li>
	</ul>


<h3 >RETURNS<a href="#Sdl-joystickIsHaptic_RETURNS" class="wiki-anchor">&para;</a></h3>


	<ul>
	<li>status, true or nil on failure</li>
		<li>err, the error message</li>
	</ul>