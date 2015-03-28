
<h1 >SDL.loadBMP_RW<a href="#Sdl-loadBMP_RW_SDLloadBMP_RW" class="wiki-anchor">&para;</a></h1>


	<p>Load a BMP file as a surface from a RWops.</p>


<h2 >Function<a href="#Sdl-loadBMP_RW_Function" class="wiki-anchor">&para;</a></h2>


<h3 >SYNOPSIS<a href="#Sdl-loadBMP_RW_SYNOPSIS" class="wiki-anchor">&para;</a></h3>


<pre><code class="Lua syntaxhl"><span class="CodeRay">surface, err = <span class="keyword">function</span> SDL.<span class="function">loadBMP_RW</span>(rw)
</span></code></pre>

<h3 >ARGUMENTS<a href="#Sdl-loadBMP_RW_ARGUMENTS" class="wiki-anchor">&para;</a></h3>


	<ul>
	<li>rw, the RWops (see <a href="#Sdl-RWopsObject" class="wiki-page">RWops</a>)</li>
	</ul>


<h3 >RETURNS<a href="#Sdl-loadBMP_RW_RETURNS" class="wiki-anchor">&para;</a></h3>


	<ul>
	<li>surface, the surface or nil on failure (see <a href="Sdl-SurfaceObject" class="wiki-page">Surface</a>)</li>
		<li>err, the error message</li>
	</ul>