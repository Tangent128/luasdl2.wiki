
<h1 >SDL.createColorCursor<a href="#Sdl-createColorCursor_SDLcreateColorCursor" class="wiki-anchor">&para;</a></h1>


	<p>Create a cursor.</p>


<h2 >Function<a href="#Sdl-createColorCursor_Function" class="wiki-anchor">&para;</a></h2>


<h3 >SYNOPSIS<a href="#Sdl-createColorCursor_SYNOPSIS" class="wiki-anchor">&para;</a></h3>


<pre><code class="Lua syntaxhl"><span class="CodeRay">cursor, err = <span class="keyword">function</span> SDL.<span class="function">createColorCursor</span>(s, hotx, hoty)
</span></code></pre>

<h3 >ARGUMENTS<a href="#Sdl-createColorCursor_ARGUMENTS" class="wiki-anchor">&para;</a></h3>


	<ul>
	<li>s, the surface (see <a href="Sdl-SurfaceObject" class="wiki-page">Surface</a>)</li>
		<li>hotx, the x position of the cursor hot spot</li>
		<li>hoty, the y position of the cursor hot spot</li>
	</ul>


<h3 >RETURNS<a href="#Sdl-createColorCursor_RETURNS" class="wiki-anchor">&para;</a></h3>


	<ul>
	<li>cursor, the cursor object or nil on failure</li>
		<li>err, the error message</li>
	</ul>