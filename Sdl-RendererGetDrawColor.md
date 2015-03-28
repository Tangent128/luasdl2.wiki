
<h1 >Renderer:getDrawColor</h1>


<p>Get the drawing color.</p>


<h2 >Method</h2>


<h3 >SYNOPSIS</h3>


<pre><code class="Lua syntaxhl"><span class="CodeRay">hex, c, err = <span class="keyword">function</span> Renderer:<span class="function">getDrawColor</span>()
</span></code></pre>

<h3 >RETURNS</h3>


<ul>
<li>hex, the hexadecimal color or nil on failure (see <a href="Sdl-ColorHex" class="wiki-page">Color (hexadecimal)</a>)</li>
<li>c, the table color or nil on failure (see <a href="Sdl-ColorTable" class="wiki-page">Color (table)</a>)</li>
<li>err, the error message</li>
</ul>