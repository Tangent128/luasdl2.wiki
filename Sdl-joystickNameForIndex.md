
<h1 >SDL.joystickNameForIndex<a href="#Sdl-joystickNameForIndex_SDLjoystickNameForIndex" class="wiki-anchor">&para;</a></h1>


	<p>Get the joystick name from an index.</p>


<h2 >Function<a href="#Sdl-joystickNameForIndex_Function" class="wiki-anchor">&para;</a></h2>


<h3 >SYNOPSIS<a href="#Sdl-joystickNameForIndex_SYNOPSIS" class="wiki-anchor">&para;</a></h3>


<pre><code class="Lua syntaxhl"><span class="CodeRay">name, err = <span class="keyword">function</span> SDL.<span class="function">joystickNameForIndex</span>(index)
</span></code></pre>

<h3 >ARGUMENTS<a href="#Sdl-joystickNameForIndex_ARGUMENTS" class="wiki-anchor">&para;</a></h3>


	<ul>
	<li>index, the joystick index</li>
	</ul>


<h3 >RETURNS<a href="#Sdl-joystickNameForIndex_RETURNS" class="wiki-anchor">&para;</a></h3>


	<ul>
	<li>name, the joystick name or nil on failure</li>
		<li>err, the error message</li>
	</ul>