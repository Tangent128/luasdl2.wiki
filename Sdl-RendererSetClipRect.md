
<h1 >Renderer:setClipRect<a href="#Sdl-RendererSetClipRect_RenderersetClipRect" class="wiki-anchor">&para;</a></h1>


	<p>Set the clipping rectangle.</p>


<h2 >Method<a href="#Sdl-RendererSetClipRect_Method" class="wiki-anchor">&para;</a></h2>


<h3 >SYNOPSIS<a href="#Sdl-RendererSetClipRect_SYNOPSIS" class="wiki-anchor">&para;</a></h3>


<pre><code class="Lua syntaxhl"><span class="CodeRay">ret, err = <span class="keyword">function</span> Renderer:<span class="function">setClipRect</span>(rect)
</span></code></pre>

<h3 >ARGUMENTS<a href="#Sdl-RendererSetClipRect_ARGUMENTS" class="wiki-anchor">&para;</a></h3>


	<ul>
	<li>rect, the rectangle (see <a href="Sdl-Rect" class="wiki-page">Rect</a>)</li>
	</ul>


<h3 >RETURNS<a href="#Sdl-RendererSetClipRect_RETURNS" class="wiki-anchor">&para;</a></h3>


	<ul>
	<li>ret, true on success or false</li>
		<li>err, the error message</li>
	</ul>