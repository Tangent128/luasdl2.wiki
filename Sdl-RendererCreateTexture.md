
<h1 >Renderer:createTexture<a href="#Sdl-RendererCreateTexture_RenderercreateTexture" class="wiki-anchor">&para;</a></h1>


	<p>Create a texture.</p>


<h2 >Method<a href="#Sdl-RendererCreateTexture_Method" class="wiki-anchor">&para;</a></h2>


<h3 >SYNOPSIS<a href="#Sdl-RendererCreateTexture_SYNOPSIS" class="wiki-anchor">&para;</a></h3>


<pre><code class="Lua syntaxhl"><span class="CodeRay">tex, err = <span class="keyword">function</span> Renderer:<span class="function">createTexture</span>(format, access, width, height)
</span></code></pre>

<h3 >ARGUMENTS<a href="#Sdl-RendererCreateTexture_ARGUMENTS" class="wiki-anchor">&para;</a></h3>


	<ul>
	<li>format, the pixel format (see <a href="Sdl-PixelFormat" class="wiki-page">SDL.pixelFormat</a>)</li>
		<li>access, the texture access (see <a href="Sdl-TextureAccess" class="wiki-page">SDL.textureAccess</a>)</li>
		<li>width, the width</li>
		<li>height, the height</li>
	</ul>


<h3 >RETURNS<a href="#Sdl-RendererCreateTexture_RETURNS" class="wiki-anchor">&para;</a></h3>


	<ul>
	<li>tex, the texture or nil on failure (see <a href="Sdl-TextureObject" class="wiki-page">Texture</a>)</li>
		<li>err, the error message</li>
	</ul>