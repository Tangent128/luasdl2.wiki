
<h1 >Renderer:setViewport<a href="#Sdl-RendererSetViewport_RenderersetViewport" class="wiki-anchor">&para;</a></h1>


	<p>Set the view port.</p>


<h2 >Method<a href="#Sdl-RendererSetViewport_Method" class="wiki-anchor">&para;</a></h2>


<h3 >SYNOPSIS<a href="#Sdl-RendererSetViewport_SYNOPSIS" class="wiki-anchor">&para;</a></h3>


<pre><code class="Lua syntaxhl"><span class="CodeRay">ret, err = <span class="keyword">function</span> Renderer:<span class="function">setViewport</span>(rect)
</span></code></pre>

<h3 >ARGUMENTS<a href="#Sdl-RendererSetViewport_ARGUMENTS" class="wiki-anchor">&para;</a></h3>


	<ul>
	<li>rect, the rectangle (see <a href="Sdl-Rect" class="wiki-page">Rect</a>)</li>
	</ul>


<h3 >RETURNS<a href="#Sdl-RendererSetViewport_RETURNS" class="wiki-anchor">&para;</a></h3>


	<ul>
	<li>ret, true on success or false</li>
		<li>err, the error message</li>
	</ul>