
<h1 >SDL.glGetCurrentWindow<a href="#Sdl-glGetCurrentWindow_SDLglGetCurrentWindow" class="wiki-anchor">&para;</a></h1>


	<p>Get the current window.</p>


<h2 >Function<a href="#Sdl-glGetCurrentWindow_Function" class="wiki-anchor">&para;</a></h2>


<h3 >SYNOPSIS<a href="#Sdl-glGetCurrentWindow_SYNOPSIS" class="wiki-anchor">&para;</a></h3>


<pre><code class="Lua syntaxhl"><span class="CodeRay">win, err = <span class="keyword">function</span> SDL.<span class="function">glGetCurrentWindow</span>()
</span></code></pre>

<h3 >RETURNS<a href="#Sdl-glGetCurrentWindow_RETURNS" class="wiki-anchor">&para;</a></h3>


	<ul>
	<li>win, the window object or nil on failure (see <a href="Sdl-WindowObject" class="wiki-page">WindowObject</a>)</li>
		<li>err, the error message</li>
	</ul>