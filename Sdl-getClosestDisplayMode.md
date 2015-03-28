
<h1 >SDL.getClosestDisplayMode<a href="#Sdl-getClosestDisplayMode_SDLgetClosestDisplayMode" class="wiki-anchor">&para;</a></h1>


	<p>Get the closest display mode.</p>


<h2 >Function<a href="#Sdl-getClosestDisplayMode_Function" class="wiki-anchor">&para;</a></h2>


<h3 >SYNOPSIS<a href="#Sdl-getClosestDisplayMode_SYNOPSIS" class="wiki-anchor">&para;</a></h3>


<pre><code class="Lua syntaxhl"><span class="CodeRay">mode, err = <span class="keyword">function</span> SDL.<span class="function">getClosestDisplayMode</span>(index, mode)
</span></code></pre>

<h3 >ARGUMENTS<a href="#Sdl-getClosestDisplayMode_ARGUMENTS" class="wiki-anchor">&para;</a></h3>


	<ul>
	<li>index, the display index</li>
		<li>mode, the requested mode (see <a href="Sdl-DisplayMode" class="wiki-page">DisplayMode</a>)</li>
	</ul>


<h3 >RETURNS<a href="#Sdl-getClosestDisplayMode_RETURNS" class="wiki-anchor">&para;</a></h3>


	<ul>
	<li>mode, the closest mode or nil (see <a href="Sdl-DisplayMode" class="wiki-page">DisplayMode</a>)</li>
		<li>err, the error message</li>
	</ul>