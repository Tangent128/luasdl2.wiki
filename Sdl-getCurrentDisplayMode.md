
<h1 >SDL.getCurrentDisplayMode<a href="#Sdl-getCurrentDisplayMode_SDLgetCurrentDisplayMode" class="wiki-anchor">&para;</a></h1>


	<p>Get the current display mode.</p>


<h2 >Function<a href="#Sdl-getCurrentDisplayMode_Function" class="wiki-anchor">&para;</a></h2>


<h3 >SYNOPSIS<a href="#Sdl-getCurrentDisplayMode_SYNOPSIS" class="wiki-anchor">&para;</a></h3>


<pre><code class="Lua syntaxhl"><span class="CodeRay">mode, err = <span class="keyword">function</span> SDL.<span class="function">getCurrentDisplayMode</span>(index)
</span></code></pre>

<h3 >ARGUMENTS<a href="#Sdl-getCurrentDisplayMode_ARGUMENTS" class="wiki-anchor">&para;</a></h3>


	<ul>
	<li>index, the display index</li>
	</ul>


<h3 >RETURNS<a href="#Sdl-getCurrentDisplayMode_RETURNS" class="wiki-anchor">&para;</a></h3>


	<ul>
	<li>mode, the display mode or nil (see <a href="Sdl-DisplayMode" class="wiki-page">DisplayMode</a>)</li>
		<li>err, the error message</li>
	</ul>