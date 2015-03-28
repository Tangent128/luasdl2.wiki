
<h1 >SDL.hapticOpenFromJoystick<a href="#Sdl-hapticOpenFromJoystick_SDLhapticOpenFromJoystick" class="wiki-anchor">&para;</a></h1>


	<p>Open a haptic device from a joystick.</p>


<h2 >Function<a href="#Sdl-hapticOpenFromJoystick_Function" class="wiki-anchor">&para;</a></h2>


<h3 >SYNOPSIS<a href="#Sdl-hapticOpenFromJoystick_SYNOPSIS" class="wiki-anchor">&para;</a></h3>


<pre><code class="Lua syntaxhl"><span class="CodeRay">ht, err = <span class="keyword">function</span> SDL.<span class="function">hapticOpenFromJoystick</span>(joy)
</span></code></pre>

<h3 >ARGUMENTS<a href="#Sdl-hapticOpenFromJoystick_ARGUMENTS" class="wiki-anchor">&para;</a></h3>


	<ul>
	<li>joy, the joystick (see <a href="Sdl-JoystickObject" class="wiki-page">Joystick</a>)</li>
	</ul>


<h3 >RETURNS<a href="#Sdl-hapticOpenFromJoystick_RETURNS" class="wiki-anchor">&para;</a></h3>


	<ul>
	<li>ht, the haptic object (see <a href="Sdl-HapticObject" class="wiki-page">Haptic</a>)</li>
		<li>err, the error message</li>
	</ul>