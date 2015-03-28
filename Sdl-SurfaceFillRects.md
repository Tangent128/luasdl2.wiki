
<h1 >Surface:fillRects<a href="#Sdl-SurfaceFillRects_SurfacefillRects" class="wiki-anchor">&para;</a></h1>


	<p>Fill the surface with a color.</p>


<h2 >Method<a href="#Sdl-SurfaceFillRects_Method" class="wiki-anchor">&para;</a></h2>


<h3 >SYNOPSIS<a href="#Sdl-SurfaceFillRects_SYNOPSIS" class="wiki-anchor">&para;</a></h3>


<pre><code class="Lua syntaxhl"><span class="CodeRay">ret, err = <span class="keyword">function</span> Surface:<span class="function">fillsRects</span>(rects, color)
</span></code></pre>

<h3 >ARGUMENTS<a href="#Sdl-SurfaceFillRects_ARGUMENTS" class="wiki-anchor">&para;</a></h3>


	<ul>
	<li>rects, the sequence of rectangles to fill (see <a href="Sdl-Rects" class="wiki-page">Rects</a>)</li>
		<li>color, the color (see <a href="Sdl-ColorTable" class="wiki-page">Color (table)</a> and <a href="Sdl-ColorHex" class="wiki-page">Color (hexadecimal)</a>)</li>
	</ul>


<h3 >RETURNS<a href="#Sdl-SurfaceFillRects_RETURNS" class="wiki-anchor">&para;</a></h3>


	<ul>
	<li>ret, true on success or false</li>
		<li>err, the error message</li>
	</ul>