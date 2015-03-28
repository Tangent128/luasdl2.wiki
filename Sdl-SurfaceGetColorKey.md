
<h1 >Surface:getColorKey<a href="#Sdl-SurfaceGetColorKey_SurfacegetColorKey" class="wiki-anchor">&para;</a></h1>


	<p>Get the surface color key.</p>


<h2 >Method<a href="#Sdl-SurfaceGetColorKey_Method" class="wiki-anchor">&para;</a></h2>


<h3 >SYNOPSIS<a href="#Sdl-SurfaceGetColorKey_SYNOPSIS" class="wiki-anchor">&para;</a></h3>


<pre><code class="Lua syntaxhl"><span class="CodeRay">hex, c, err = <span class="keyword">function</span> Surface:<span class="function">getColorKey</span>()
</span></code></pre>

<h3 >RETURNS<a href="#Sdl-SurfaceGetColorKey_RETURNS" class="wiki-anchor">&para;</a></h3>


	<ul>
	<li>hex, the hexadecimal number (see <a href="Sdl-ColorHex" class="wiki-page">Color (hexadecimal</a>)</li>
		<li>c, the table color (see <a href="Sdl-ColorTable" class="wiki-page">Color (table)</a>)</li>
		<li>err, the error message</li>
	</ul>