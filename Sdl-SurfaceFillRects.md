
<h1 >Surface:fillRects</h1>


<p>Fill the surface with a color.</p>


<h2 >Method</h2>


<h3 >SYNOPSIS</h3>


<pre><code class="Lua syntaxhl"><span class="CodeRay">ret, err = <span class="keyword">function</span> Surface:<span class="function">fillsRects</span>(rects, color)
</span></code></pre>

<h3 >ARGUMENTS</h3>


<ul>
<li>rects, the sequence of rectangles to fill (see <a href="Sdl-Rects" class="wiki-page">Rects</a>)</li>
<li>color, the color (see <a href="Sdl-ColorTable" class="wiki-page">Color (table)</a> and <a href="Sdl-ColorHex" class="wiki-page">Color (hexadecimal)</a>)</li>
</ul>


<h3 >RETURNS</h3>


<ul>
<li>ret, true on success or false</li>
<li>err, the error message</li>
</ul>