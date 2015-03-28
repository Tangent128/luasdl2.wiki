
<h1 >Font:renderUnicode<a href="#Ttf-FontRenderUnicode_FontrenderUnicode" class="wiki-anchor">&para;</a></h1>


	<p>Render a unicode table and create a SDL_Surface.</p>


<h2 >Method<a href="#Ttf-FontRenderUnicode_Method" class="wiki-anchor">&para;</a></h2>


<h3 >SYNOPSIS<a href="#Ttf-FontRenderUnicode_SYNOPSIS" class="wiki-anchor">&para;</a></h3>


<pre><code class="Lua syntaxhl"><span class="CodeRay">s, err = <span class="keyword">function</span> Font:<span class="function">renderUnicode</span>(seq, style, fg, bg)
</span></code></pre>

<h3 >ARGUMENTS<a href="#Ttf-FontRenderUnicode_ARGUMENTS" class="wiki-anchor">&para;</a></h3>


	<ul>
	<li>seq, a sequence table of all unicode characters</li>
		<li>style, one of: "shaded", "solid", "blended" </li>
		<li>fg, the foregroung color (see <a href="Sdl-ColorTable" class="wiki-page">Color (table)</a> or <a href="Sdl-ColorHex" class="wiki-page">Color (hexadecimal)</a>)</li>
		<li>bg, the background color, only if style is "shaded" (see <a href="Sdl-ColorTable" class="wiki-page">Color (table)</a> or <a href="Sdl-ColorHex" class="wiki-page">Color (hexadecimal)</a>)</li>
	</ul>


<h3 >RETURNS<a href="#Ttf-FontRenderUnicode_RETURNS" class="wiki-anchor">&para;</a></h3>


	<ul>
	<li>s, the surface object or nil on failure (see <a href="Sdl-SurfaceObject" class="wiki-page">Surface</a>)</li>
		<li>err, the error message</li>
	</ul>


<h3 >EXAMPLE<a href="#Ttf-FontRenderUnicode_EXAMPLE" class="wiki-anchor">&para;</a></h3>


<pre><code class="Lua syntaxhl"><span class="CodeRay"><span class="comment">-- &quot;Gérard&quot; </span>
<span class="keyword">local</span> <span class="local-variable">s</span> = <span class="map"><span class="delimiter">{</span> <span class="string"><span class="delimiter">'</span><span class="content">G</span><span class="delimiter">'</span></span>, <span class="integer">233</span>, <span class="string"><span class="delimiter">'</span><span class="content">r</span><span class="delimiter">'</span></span>, <span class="string"><span class="delimiter">'</span><span class="content">a</span><span class="delimiter">'</span></span>, <span class="string"><span class="delimiter">'</span><span class="content">r</span><span class="delimiter">'</span></span>, <span class="string"><span class="delimiter">'</span><span class="content">d</span><span class="delimiter">'</span></span> <span class="delimiter">}</span></span>

<span class="comment">-- f is a font loaded with ttf.openFont</span>
<span class="keyword">local</span> <span class="local-variable">s</span> = f:renderUnicode(s)
</span></code></pre>