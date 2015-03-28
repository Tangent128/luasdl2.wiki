
<h1 >Font:renderText<a href="#Ttf-FontRenderText_FontrenderText" class="wiki-anchor">&para;</a></h1>


	<p>Render a text and create a SDL_Surface.</p>


<h2 >Method<a href="#Ttf-FontRenderText_Method" class="wiki-anchor">&para;</a></h2>


<h3 >SYNOPSIS<a href="#Ttf-FontRenderText_SYNOPSIS" class="wiki-anchor">&para;</a></h3>


<pre><code class="Lua syntaxhl"><span class="CodeRay">s, err = <span class="keyword">function</span> Font:<span class="function">renderText</span>(text, style, fg, bg)
</span></code></pre>

<h3 >ARGUMENTS<a href="#Ttf-FontRenderText_ARGUMENTS" class="wiki-anchor">&para;</a></h3>


	<ul>
	<li>text, the ascii text</li>
		<li>style, one of: "shaded", "solid", "blended" </li>
		<li>fg, the foregroung color (see <a href="Sdl-ColorTable" class="wiki-page">Color (table)</a> or <a href="Sdl-ColorHex" class="wiki-page">Color (hexadecimal)</a>)</li>
		<li>bg, the background color, only if style is "shaded" (see <a href="Sdl-ColorTable" class="wiki-page">Color (table)</a> or <a href="Sdl-ColorHex" class="wiki-page">Color (hexadecimal)</a>)</li>
	</ul>


<h3 >RETURNS<a href="#Ttf-FontRenderText_RETURNS" class="wiki-anchor">&para;</a></h3>


	<ul>
	<li>s, the surface object or nil on failure (see <a href="Sdl-SurfaceObject" class="wiki-page">Surface</a>)</li>
		<li>err, the error message</li>
	</ul>