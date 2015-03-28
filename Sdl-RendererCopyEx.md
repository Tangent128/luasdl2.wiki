
<h1 >Renderer:copyEx<a href="#Sdl-RendererCopyEx_RenderercopyEx" class="wiki-anchor">&para;</a></h1>


	<p>Copy texture to the renderer. The table may or must have the following fields:</p>


	<ul>
	<li><strong>texture</strong>, the texture (see <a href="Sdl-TextureObject" class="wiki-page">Texture</a>)</li>
		<li><strong>source</strong>, (optional) the source rectangle (see <a href="Sdl-Rect" class="wiki-page">Rect</a>)</li>
		<li><strong>destination</strong>, (optional) the destination rectangle (see <a href="Sdl-Rect" class="wiki-page">Rect</a>)</li>
		<li><strong>angle</strong>, (optional) the angle</li>
		<li><strong>center</strong>, (optional) the center point (see <a href="Sdl-Point" class="wiki-page">Point</a>)</li>
		<li><strong>flip</strong>, (optional) the flip (see <a href="Sdl-RendererFlip" class="wiki-page">SDL.rendererFlip</a>)</li>
	</ul>


<h2 >Method<a href="#Sdl-RendererCopyEx_Method" class="wiki-anchor">&para;</a></h2>


<h3 >SYNOPSIS<a href="#Sdl-RendererCopyEx_SYNOPSIS" class="wiki-anchor">&para;</a></h3>


<pre><code class="Lua syntaxhl"><span class="CodeRay">ret, err = <span class="keyword">function</span> Renderer:<span class="function">copyEx</span>(params)
</span></code></pre>

<h3 >ARGUMENTS<a href="#Sdl-RendererCopyEx_ARGUMENTS" class="wiki-anchor">&para;</a></h3>


	<ul>
	<li>params, the parameters</li>
	</ul>


<h3 >RETURNS<a href="#Sdl-RendererCopyEx_RETURNS" class="wiki-anchor">&para;</a></h3>


	<ul>
	<li>ret, true on success or false</li>
		<li>err, the error message</li>
	</ul>