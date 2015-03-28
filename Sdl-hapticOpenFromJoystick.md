
<h1 >SDL.hapticOpenFromJoystick</h1>


<p>Open a haptic device from a joystick.</p>


<h2 >Function</h2>


<h3 >SYNOPSIS</h3>


<pre><code class="Lua syntaxhl"><span class="CodeRay">ht, err = <span class="keyword">function</span> SDL.<span class="function">hapticOpenFromJoystick</span>(joy)
</span></code></pre>

<h3 >ARGUMENTS</h3>


<ul>
<li>joy, the joystick (see <a href="Sdl-JoystickObject" class="wiki-page">Joystick</a>)</li>
</ul>


<h3 >RETURNS</h3>


<ul>
<li>ht, the haptic object (see <a href="Sdl-HapticObject" class="wiki-page">Haptic</a>)</li>
<li>err, the error message</li>
</ul>