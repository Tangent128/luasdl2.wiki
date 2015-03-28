
<h1 >Surface:setClipRect<a href="#Sdl-SurfaceSetClipRect_SurfacesetClipRect" class="wiki-anchor">&para;</a></h1>


	<p>Set the clipping rectangle.</p>


<h2 >Method<a href="#Sdl-SurfaceSetClipRect_Method" class="wiki-anchor">&para;</a></h2>


<h3 >SYNOPSIS<a href="#Sdl-SurfaceSetClipRect_SYNOPSIS" class="wiki-anchor">&para;</a></h3>


<pre><code class="Lua syntaxhl"><span class="CodeRay">ret = <span class="keyword">function</span> Surface:<span class="function">setClipRect</span>(rect)
</span></code></pre>

<h3 >ARGUMENTS<a href="#Sdl-SurfaceSetClipRect_ARGUMENTS" class="wiki-anchor">&para;</a></h3>


	<ul>
	<li>rect, the rectangle (see <a href="Sdl-Rect" class="wiki-page">Rect</a>)</li>
	</ul>


<h3 >RETURNS<a href="#Sdl-SurfaceSetClipRect_RETURNS" class="wiki-anchor">&para;</a></h3>


	<ul>
	<li>ret, true if intersects</li>
	</ul>