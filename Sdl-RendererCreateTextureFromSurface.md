
<h1 >Renderer:createTextureFromSurface<a href="#Sdl-RendererCreateTextureFromSurface_RenderercreateTextureFromSurface" class="wiki-anchor">&para;</a></h1>


	<p>Create a texture from a surface.</p>


<h2 >Method<a href="#Sdl-RendererCreateTextureFromSurface_Method" class="wiki-anchor">&para;</a></h2>


<h3 >SYNOPSIS<a href="#Sdl-RendererCreateTextureFromSurface_SYNOPSIS" class="wiki-anchor">&para;</a></h3>


<pre><code class="Lua syntaxhl"><span class="CodeRay">tex, err = <span class="keyword">function</span> Renderer:<span class="function">createTextureFromSurface</span>(surface)
</span></code></pre>

<h3 >ARGUMENTS<a href="#Sdl-RendererCreateTextureFromSurface_ARGUMENTS" class="wiki-anchor">&para;</a></h3>


	<ul>
	<li>surface, the surface</li>
	</ul>


<h3 >RETURNS<a href="#Sdl-RendererCreateTextureFromSurface_RETURNS" class="wiki-anchor">&para;</a></h3>


	<ul>
	<li>tex, the texture object or nil on failure (see <a href="Sdl-TextureObject" class="wiki-page">Texture</a>)</li>
		<li>err, the error message</li>
	</ul>