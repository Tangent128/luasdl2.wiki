
<h1 >Renderer:setDrawColor<a href="#Sdl-RendererSetDrawColor_RenderersetDrawColor" class="wiki-anchor">&para;</a></h1>


	<p>Set the drawing color.</p>


<h2 >Method<a href="#Sdl-RendererSetDrawColor_Method" class="wiki-anchor">&para;</a></h2>


<h3 >SYNOPSIS<a href="#Sdl-RendererSetDrawColor_SYNOPSIS" class="wiki-anchor">&para;</a></h3>


<pre><code class="Lua syntaxhl"><span class="CodeRay">ret, err = <span class="keyword">function</span> Renderer:<span class="function">setDrawColor</span>(c)
</span></code></pre>

<h3 >ARGUMENTS<a href="#Sdl-RendererSetDrawColor_ARGUMENTS" class="wiki-anchor">&para;</a></h3>


	<ul>
	<li>c, the color (see <a href="Sdl-ColorTable" class="wiki-page">Color (table)</a> and <a href="Sdl-ColorHex" class="wiki-page">Color (hexadecimal)</a>)</li>
	</ul>


<h3 >RETURNS<a href="#Sdl-RendererSetDrawColor_RETURNS" class="wiki-anchor">&para;</a></h3>


	<ul>
	<li>ret, true on success or false</li>
		<li>err, the error message</li>
	</ul>