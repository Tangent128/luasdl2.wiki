
<h1 >SDL.createRGBSurface<a href="#Sdl-createRGBSurface_SDLcreateRGBSurface" class="wiki-anchor">&para;</a></h1>


	<p>Create a surface</p>


<h2 >Function<a href="#Sdl-createRGBSurface_Function" class="wiki-anchor">&para;</a></h2>


<h3 >SYNOPSIS<a href="#Sdl-createRGBSurface_SYNOPSIS" class="wiki-anchor">&para;</a></h3>


<pre><code class="Lua syntaxhl"><span class="CodeRay">surface, err = <span class="keyword">function</span> SDL.<span class="function">createRGBSurface</span>(width, height, depth, rmask, gmask, bmask, amask)
</span></code></pre>

<h3 >ARGUMENTS<a href="#Sdl-createRGBSurface_ARGUMENTS" class="wiki-anchor">&para;</a></h3>


	<ul>
	<li>width, the width</li>
		<li>height, the height</li>
		<li>depth, (optional) the depth</li>
		<li>rmask, (optional) the red mask</li>
		<li>gmask, (optional) the green mask</li>
		<li>bmask, (optional) the blue mask</li>
		<li>amask, (optional) the alpha mask</li>
	</ul>


<h3 >RETURNS<a href="#Sdl-createRGBSurface_RETURNS" class="wiki-anchor">&para;</a></h3>


	<ul>
	<li>surface, the surface or nil on failure (see <a href="Sdl-SurfaceObject" class="wiki-page">Surface</a>)</li>
		<li>err, the error message</li>
	</ul>


<h3 >EXAMPLE<a href="#Sdl-createRGBSurface_EXAMPLE" class="wiki-anchor">&para;</a></h3>


<pre><code class="Lua syntaxhl"><span class="CodeRay"><span class="keyword">local</span> <span class="local-variable">s</span>, <span class="local-variable">err</span> = SDL.createRGBSurface(<span class="integer">100</span>, <span class="integer">100</span>, <span class="integer">32</span>)
</span></code></pre>