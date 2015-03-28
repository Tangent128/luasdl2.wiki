
<h1 >Joystick:getBall<a href="#Sdl-JoystickGetBall_JoystickgetBall" class="wiki-anchor">&para;</a></h1>


	<p>Get the ball position.</p>


<h2 >Method<a href="#Sdl-JoystickGetBall_Method" class="wiki-anchor">&para;</a></h2>


<h3 >SYNOPSIS<a href="#Sdl-JoystickGetBall_SYNOPSIS" class="wiki-anchor">&para;</a></h3>


<pre><code class="Lua syntaxhl"><span class="CodeRay">x, y, err = <span class="keyword">function</span> Joystick:<span class="function">getBall</span>(ball)
</span></code></pre>

<h3 >ARGUMENTS<a href="#Sdl-JoystickGetBall_ARGUMENTS" class="wiki-anchor">&para;</a></h3>


	<ul>
	<li>ball, the ball number</li>
	</ul>


<h3 >RETURNS<a href="#Sdl-JoystickGetBall_RETURNS" class="wiki-anchor">&para;</a></h3>


	<ul>
	<li>x, the x or nil on failure</li>
		<li>y, the y or nil on failure</li>
		<li>err, the error message</li>
	</ul>