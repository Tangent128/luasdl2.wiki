
<h1 >Font:renderUtf8</h1>


<p>Render a text and create a SDL_Surface.</p>


<h2 >Method</h2>


<h3 >SYNOPSIS</h3>


<pre><code class="Lua syntaxhl"><span class="CodeRay">s, err = <span class="keyword">function</span> Font:<span class="function">renderUtf8</span>(text, style, fg, bg)
</span></code></pre>

<h3 >ARGUMENTS</h3>


<ul>
<li>text, the UTF-8 string</li>
<li>style, one of: "shaded", "solid", "blended" </li>
<li>fg, the foregroung color (see <a href="Sdl-ColorTable" class="wiki-page">Color (table)</a> or <a href="Sdl-ColorHex" class="wiki-page">Color (hexadecimal)</a>)</li>
<li>bg, the background color, only if style is "shaded" (see <a href="Sdl-ColorTable" class="wiki-page">Color (table)</a> or <a href="Sdl-ColorHex" class="wiki-page">Color (hexadecimal)</a>)</li>
</ul>


<h3 >RETURNS</h3>


<ul>
<li>s, the surface object or nil on failure (see <a href="Sdl-SurfaceObject" class="wiki-page">Surface</a>)</li>
<li>err, the error message</li>
</ul>