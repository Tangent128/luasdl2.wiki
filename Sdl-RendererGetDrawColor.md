
<h1 >Renderer:getDrawColor<a href="#Sdl-RendererGetDrawColor_RenderergetDrawColor" class="wiki-anchor">&para;</a></h1>


	<p>Get the drawing color.</p>


<h2 >Method<a href="#Sdl-RendererGetDrawColor_Method" class="wiki-anchor">&para;</a></h2>


<h3 >SYNOPSIS<a href="#Sdl-RendererGetDrawColor_SYNOPSIS" class="wiki-anchor">&para;</a></h3>


<pre><code class="Lua syntaxhl"><span class="CodeRay">hex, c, err = <span class="keyword">function</span> Renderer:<span class="function">getDrawColor</span>()
</span></code></pre>

<h3 >RETURNS<a href="#Sdl-RendererGetDrawColor_RETURNS" class="wiki-anchor">&para;</a></h3>


	<ul>
	<li>hex, the hexadecimal color or nil on failure (see <a href="Sdl-ColorHex" class="wiki-page">Color (hexadecimal)</a>)</li>
		<li>c, the table color or nil on failure (see <a href="Sdl-ColorTable" class="wiki-page">Color (table)</a>)</li>
		<li>err, the error message</li>
	</ul>