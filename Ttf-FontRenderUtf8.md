
<h1 >Font:renderUtf8<a href="#Ttf-FontRenderUtf8_FontrenderUtf8" class="wiki-anchor">&para;</a></h1>


	<p>Render a text and create a SDL_Surface.</p>


<h2 >Method<a href="#Ttf-FontRenderUtf8_Method" class="wiki-anchor">&para;</a></h2>


<h3 >SYNOPSIS<a href="#Ttf-FontRenderUtf8_SYNOPSIS" class="wiki-anchor">&para;</a></h3>


<pre><code class="Lua syntaxhl"><span class="CodeRay">s, err = <span class="keyword">function</span> Font:<span class="function">renderUtf8</span>(text, style, fg, bg)
</span></code></pre>

<h3 >ARGUMENTS<a href="#Ttf-FontRenderUtf8_ARGUMENTS" class="wiki-anchor">&para;</a></h3>


	<ul>
	<li>text, the UTF-8 string</li>
		<li>style, one of: "shaded", "solid", "blended" </li>
		<li>fg, the foregroung color (see <a href="Sdl-ColorTable" class="wiki-page">Color (table)</a> or <a href="Sdl-ColorHex" class="wiki-page">Color (hexadecimal)</a>)</li>
		<li>bg, the background color, only if style is "shaded" (see <a href="Sdl-ColorTable" class="wiki-page">Color (table)</a> or <a href="Sdl-ColorHex" class="wiki-page">Color (hexadecimal)</a>)</li>
	</ul>


<h3 >RETURNS<a href="#Ttf-FontRenderUtf8_RETURNS" class="wiki-anchor">&para;</a></h3>


	<ul>
	<li>s, the surface object or nil on failure (see <a href="Sdl-SurfaceObject" class="wiki-page">Surface</a>)</li>
		<li>err, the error message</li>
	</ul>