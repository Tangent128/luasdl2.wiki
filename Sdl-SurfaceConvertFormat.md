
<h1 >Surface:convertFormat<a href="#Sdl-SurfaceConvertFormat_SurfaceconvertFormat" class="wiki-anchor">&para;</a></h1>


	<p>Convert this surface with a format and return the converted one. This surface stays valid after the conversion</p>


<h2 >Method<a href="#Sdl-SurfaceConvertFormat_Method" class="wiki-anchor">&para;</a></h2>


<h3 >SYNOPSIS<a href="#Sdl-SurfaceConvertFormat_SYNOPSIS" class="wiki-anchor">&para;</a></h3>


<pre><code class="Lua syntaxhl"><span class="CodeRay">s, err = <span class="keyword">function</span> Surface:<span class="function">convertFormat</span>(format)
</span></code></pre>

<h3 >ARGUMENTS<a href="#Sdl-SurfaceConvertFormat_ARGUMENTS" class="wiki-anchor">&para;</a></h3>


	<ul>
	<li>format, the format (see <a href="Sdl-PixelFormat" class="wiki-page">SDL.pixelFormat</a>)</li>
	</ul>


<h3 >RETURNS<a href="#Sdl-SurfaceConvertFormat_RETURNS" class="wiki-anchor">&para;</a></h3>


	<ul>
	<li>s, the converted surface or nil</li>
		<li>err, the error message</li>
	</ul>