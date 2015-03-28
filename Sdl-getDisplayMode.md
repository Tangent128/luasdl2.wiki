
<h1 >SDL.getDisplayMode<a href="#Sdl-getDisplayMode_SDLgetDisplayMode" class="wiki-anchor">&para;</a></h1>


	<p>Get the display mode.</p>


<h2 >Function<a href="#Sdl-getDisplayMode_Function" class="wiki-anchor">&para;</a></h2>


<h3 >SYNOPSIS<a href="#Sdl-getDisplayMode_SYNOPSIS" class="wiki-anchor">&para;</a></h3>


<pre><code class="Lua syntaxhl"><span class="CodeRay">mode, err = <span class="keyword">function</span> SDL.<span class="function">getDisplayMode</span>(index, modeIndex)
</span></code></pre>

<h3 >ARGUMENTS<a href="#Sdl-getDisplayMode_ARGUMENTS" class="wiki-anchor">&para;</a></h3>


	<ul>
	<li>index, the display index</li>
		<li>modeIndex, the mode index</li>
	</ul>


<h3 >RETURNS<a href="#Sdl-getDisplayMode_RETURNS" class="wiki-anchor">&para;</a></h3>


	<ul>
	<li>mode, the display mode or nil (see <a href="Sdl-DisplayMode" class="wiki-page">DisplayMode</a>)</li>
		<li>err, the error message</li>
	</ul>