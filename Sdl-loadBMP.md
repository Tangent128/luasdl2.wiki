
<h1 >SDL.loadBMP<a href="#Sdl-loadBMP_SDLloadBMP" class="wiki-anchor">&para;</a></h1>


	<p>Load a BMP file as a surface.</p>


<h2 >Function<a href="#Sdl-loadBMP_Function" class="wiki-anchor">&para;</a></h2>


<h3 >SYNOPSIS<a href="#Sdl-loadBMP_SYNOPSIS" class="wiki-anchor">&para;</a></h3>


<pre><code class="Lua syntaxhl"><span class="CodeRay">surface, err = <span class="keyword">function</span> SDL.<span class="function">loadBMP</span>(file)
</span></code></pre>

<h3 >ARGUMENTS<a href="#Sdl-loadBMP_ARGUMENTS" class="wiki-anchor">&para;</a></h3>


	<ul>
	<li>file, the path to the file</li>
	</ul>


<h3 >RETURNS<a href="#Sdl-loadBMP_RETURNS" class="wiki-anchor">&para;</a></h3>


	<ul>
	<li>surface, the surface or nil on failure (see <a href="Sdl-SurfaceObject" class="wiki-page">Surface</a>)</li>
		<li>err, the error message</li>
	</ul>