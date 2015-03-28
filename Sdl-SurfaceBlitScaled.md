
<h1 >Surface:blitScaled</h1>


<p>Blit a surface.</p>


<h2 >Method</h2>


<h3 >SYNOPSIS</h3>


<pre><code class="Lua syntaxhl"><span class="CodeRay">ret, rect, err = <span class="keyword">function</span> Surface:<span class="function">blitScaled</span>(surface, srcrect, dstrect)
</span></code></pre>

<h3 >ARGUMENTS</h3>


<ul>
<li>surface, the other surface to blit (see <a href="Sdl-SurfaceObject" class="wiki-page">Surface</a>)</li>
<li>srcrect, (optional) the source rectangle (see <a href="Sdl-Rect" class="wiki-page">Rect</a>)</li>
<li>dstrect, (optional) the destination rectangle (see <a href="Sdl-Rect" class="wiki-page">Rect</a>)</li>
</ul>


<h3 >RETURNS</h3>


<ul>
<li>ret, true on success or nil</li>
<li>rect, the modified dstrect if needed or nil if failed</li>
<li>err, the error message</li>
</ul>