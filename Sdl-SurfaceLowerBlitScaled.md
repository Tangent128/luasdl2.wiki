
<h1 >Surface:lowerBlitScaled<a href="#Sdl-SurfaceLowerBlitScaled_SurfacelowerBlitScaled" class="wiki-anchor">&para;</a></h1>


	<p>Blit a surface.</p>


<h2 >Method<a href="#Sdl-SurfaceLowerBlitScaled_Method" class="wiki-anchor">&para;</a></h2>


<h3 >SYNOPSIS<a href="#Sdl-SurfaceLowerBlitScaled_SYNOPSIS" class="wiki-anchor">&para;</a></h3>


<pre><code class="Lua syntaxhl"><span class="CodeRay">ret, rect, err = <span class="keyword">function</span> Surface:<span class="function">lowerBlitScaled</span>(surface, srcrect, dstrect)
</span></code></pre>

<h3 >ARGUMENTS<a href="#Sdl-SurfaceLowerBlitScaled_ARGUMENTS" class="wiki-anchor">&para;</a></h3>


	<ul>
	<li>surface, the other surface to blit (see <a href="#Sdl-Surface" class="wiki-page new">Surface</a>)</li>
		<li>srcrect, (optional) the source rectangle (see <a href="Sdl-Rect" class="wiki-page">Rect</a>)</li>
		<li>dstrect, (optional) the destination rectangle (see <a href="Sdl-Rect" class="wiki-page">Rect</a>)</li>
	</ul>


<h3 >RETURNS<a href="#Sdl-SurfaceLowerBlitScaled_RETURNS" class="wiki-anchor">&para;</a></h3>


	<ul>
	<li>ret, true on success or nil</li>
		<li>rect, the modified dstrect if needed or nil if failed</li>
		<li>err, the error message</li>
	</ul>