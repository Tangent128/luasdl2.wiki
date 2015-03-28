
<h1 >Renderer:copy<a href="#Sdl-RendererCopy_Renderercopy" class="wiki-anchor">&para;</a></h1>


	<p>Copy a texture to the renderer.</p>


<h2 >Method<a href="#Sdl-RendererCopy_Method" class="wiki-anchor">&para;</a></h2>


<h3 >SYNOPSIS<a href="#Sdl-RendererCopy_SYNOPSIS" class="wiki-anchor">&para;</a></h3>


<pre><code class="Lua syntaxhl"><span class="CodeRay">ret, err = <span class="keyword">function</span> Renderer:<span class="function">copy</span>(texture, srcrect, dstrect)
</span></code></pre>

<h3 >ARGUMENTS<a href="#Sdl-RendererCopy_ARGUMENTS" class="wiki-anchor">&para;</a></h3>


	<ul>
	<li>texture, the texture to copy (see <a href="Sdl-TextureObject" class="wiki-page">Texture</a>)</li>
		<li>srcrect, (optional) the source rectangle (see <a href="Sdl-Rect" class="wiki-page">Rect</a>)</li>
		<li>dstrect, (optional) the destination rectangle (see <a href="Sdl-Rect" class="wiki-page">Rect</a>)</li>
	</ul>


<h3 >RETURNS<a href="#Sdl-RendererCopy_RETURNS" class="wiki-anchor">&para;</a></h3>


	<ul>
	<li>ret, true on success or false</li>
		<li>err, the error message</li>
	</ul>