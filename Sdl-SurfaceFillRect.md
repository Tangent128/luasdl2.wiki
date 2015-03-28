
<h1 >Surface:fillRect<a href="#Sdl-SurfaceFillRect_SurfacefillRect" class="wiki-anchor">&para;</a></h1>


	<p>Fill the surface with a color.</p>


<h2 >Method<a href="#Sdl-SurfaceFillRect_Method" class="wiki-anchor">&para;</a></h2>


<h3 >SYNOPSIS<a href="#Sdl-SurfaceFillRect_SYNOPSIS" class="wiki-anchor">&para;</a></h3>


<pre><code class="Lua syntaxhl"><span class="CodeRay">ret, err = <span class="keyword">function</span> Surface:<span class="function">fillRect</span>(rect, color)
</span></code></pre>

<h3 >ARGUMENTS<a href="#Sdl-SurfaceFillRect_ARGUMENTS" class="wiki-anchor">&para;</a></h3>


	<ul>
	<li>rect, (optional) the rectangle to fill (see <a href="Sdl-Rect" class="wiki-page">Rect</a>)</li>
		<li>color, (optional) the color, default to black (see <a href="Sdl-ColorTable" class="wiki-page">Color (table)</a> and <a href="Sdl-ColorHex" class="wiki-page">Color (hexadecimal)</a>)</li>
	</ul>


<h3 >RETURNS<a href="#Sdl-SurfaceFillRect_RETURNS" class="wiki-anchor">&para;</a></h3>


	<ul>
	<li>ret, true on success or false</li>
		<li>err, the error message</li>
	</ul>