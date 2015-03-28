
<h1 >Renderer:setDrawBlendMode<a href="#Sdl-RendererSetDrawBlendMode_RenderersetDrawBlendMode" class="wiki-anchor">&para;</a></h1>


	<p>Set the draw blend mode.</p>


<h2 >Method<a href="#Sdl-RendererSetDrawBlendMode_Method" class="wiki-anchor">&para;</a></h2>


<h3 >SYNOPSIS<a href="#Sdl-RendererSetDrawBlendMode_SYNOPSIS" class="wiki-anchor">&para;</a></h3>


<pre><code class="Lua syntaxhl"><span class="CodeRay">ret, err = <span class="keyword">function</span> Renderer:<span class="function">setDrawBlendMode</span>(mode)
</span></code></pre>

<h3 >ARGUMENTS<a href="#Sdl-RendererSetDrawBlendMode_ARGUMENTS" class="wiki-anchor">&para;</a></h3>


	<ul>
	<li>mode, the mode (see <a href="Sdl-BlendMode" class="wiki-page">SDL.blendMode</a>)</li>
	</ul>


<h3 >RETURNS<a href="#Sdl-RendererSetDrawBlendMode_RETURNS" class="wiki-anchor">&para;</a></h3>


	<ul>
	<li>ret, true on success or false</li>
		<li>err, the error message</li>
	</ul>