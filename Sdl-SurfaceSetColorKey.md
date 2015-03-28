
<h1 >Surface:setColorKey<a href="#Sdl-SurfaceSetColorKey_SurfacesetColorKey" class="wiki-anchor">&para;</a></h1>


	<p>Set the surface color key.</p>


<h2 >Method<a href="#Sdl-SurfaceSetColorKey_Method" class="wiki-anchor">&para;</a></h2>


<h3 >SYNOPSIS<a href="#Sdl-SurfaceSetColorKey_SYNOPSIS" class="wiki-anchor">&para;</a></h3>


<pre><code class="Lua syntaxhl"><span class="CodeRay">ret, err = <span class="keyword">function</span> Surface:<span class="function">setColorKey</span>(color)
</span></code></pre>

<h3 >ARGUMENTS<a href="#Sdl-SurfaceSetColorKey_ARGUMENTS" class="wiki-anchor">&para;</a></h3>


	<ul>
	<li>color, the color (see <a href="Sdl-ColorTable" class="wiki-page">Color (table)</a> and <a href="Sdl-ColorHex" class="wiki-page">Color (hexadecimal)</a>)</li>
	</ul>


<h3 >RETURNS<a href="#Sdl-SurfaceSetColorKey_RETURNS" class="wiki-anchor">&para;</a></h3>


	<ul>
	<li>ret, true on success or false</li>
		<li>err, the error message</li>
	</ul>