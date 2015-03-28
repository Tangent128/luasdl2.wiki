
<h1 >Surface:convertFormat</h1>


<p>Convert this surface with a format and return the converted one. This surface stays valid after the conversion</p>


<h2 >Method</h2>


<h3 >SYNOPSIS</h3>


<pre><code class="Lua syntaxhl"><span class="CodeRay">s, err = <span class="keyword">function</span> Surface:<span class="function">convertFormat</span>(format)
</span></code></pre>

<h3 >ARGUMENTS</h3>


<ul>
<li>format, the format (see <a href="Sdl-PixelFormat" class="wiki-page">SDL.pixelFormat</a>)</li>
</ul>


<h3 >RETURNS</h3>


<ul>
<li>s, the converted surface or nil</li>
<li>err, the error message</li>
</ul>