
<h1 >Surface:setPalette<a href="#Sdl-SurfaceSetPalette_SurfacesetPalette" class="wiki-anchor">&para;</a></h1>


	<p>Set the palette for the surface.</p>


<h2 >Method<a href="#Sdl-SurfaceSetPalette_Method" class="wiki-anchor">&para;</a></h2>


<h3 >SYNOPSIS<a href="#Sdl-SurfaceSetPalette_SYNOPSIS" class="wiki-anchor">&para;</a></h3>


<pre><code class="Lua syntaxhl"><span class="CodeRay">ret, err = <span class="keyword">function</span> Surface:<span class="function">setPalette</span>(colors)
</span></code></pre>

<h3 >ARGUMENTS<a href="#Sdl-SurfaceSetPalette_ARGUMENTS" class="wiki-anchor">&para;</a></h3>


	<ul>
	<li>colors, a sequence of colors (see <a href="Sdl-Colors" class="wiki-page">Colors</a>)</li>
	</ul>


<h3 >RETURNS<a href="#Sdl-SurfaceSetPalette_RETURNS" class="wiki-anchor">&para;</a></h3>


	<ul>
	<li>ret, true on success or false</li>
		<li>err, the error message</li>
	</ul>