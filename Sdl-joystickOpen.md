
<h1 >SDL.joystickOpen</h1>


<p>Open a joystick by index.</p>


<h2 >Function</h2>


<h3 >SYNOPSIS</h3>


<pre><code class="Lua syntaxhl"><span class="CodeRay">joy, err = <span class="keyword">function</span> SDL.<span class="function">joystickOpen</span>(index)
</span></code></pre>

<h3 >ARGUMENTS</h3>


<ul>
<li>index, the joystick index</li>
</ul>


<h3 >RETURNS</h3>


<ul>
<li>joy, the joystick object or nil on failure (see <a href="Sdl-JoystickObject" class="wiki-page">Joystick</a>)</li>
<li>err, the error message</li>
</ul>