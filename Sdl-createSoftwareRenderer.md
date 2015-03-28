
<h1 >SDL.createSoftwareRenderer<a href="#Sdl-createSoftwareRenderer_SDLcreateSoftwareRenderer" class="wiki-anchor">&para;</a></h1>


	<p>Create a software renderer.</p>


<h2 >Function<a href="#Sdl-createSoftwareRenderer_Function" class="wiki-anchor">&para;</a></h2>


<h3 >SYNOPSIS<a href="#Sdl-createSoftwareRenderer_SYNOPSIS" class="wiki-anchor">&para;</a></h3>


<pre><code class="Lua syntaxhl"><span class="CodeRay">rdr, err = <span class="keyword">function</span> SDL.<span class="function">createSoftwareRenderer</span>(surface)
</span></code></pre>

<h3 >ARGUMENTS<a href="#Sdl-createSoftwareRenderer_ARGUMENTS" class="wiki-anchor">&para;</a></h3>


	<ul>
	<li>surface, the surface (see <a href="Sdl-SurfaceObject" class="wiki-page">Surface</a>)</li>
	</ul>


<h3 >RETURNS<a href="#Sdl-createSoftwareRenderer_RETURNS" class="wiki-anchor">&para;</a></h3>


	<ul>
	<li>rdr, the renderer or nil on failure (see <a href="Sdl-RendererObject" class="wiki-page">Renderer</a>)</li>
		<li>err, the error message</li>
	</ul>