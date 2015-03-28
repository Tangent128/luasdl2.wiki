
<h1 >image.load<a href="#Image-load_imageload" class="wiki-anchor">&para;</a></h1>


	<p>Load an image a surface from a file.</p>


<h2 >Function<a href="#Image-load_Function" class="wiki-anchor">&para;</a></h2>


<h3 >SYNOPSIS<a href="#Image-load_SYNOPSIS" class="wiki-anchor">&para;</a></h3>


<pre><code class="Lua syntaxhl"><span class="CodeRay">s, err = <span class="keyword">function</span> image.<span class="function">load</span>(path)
</span></code></pre>

<h3 >ARGUMENTS<a href="#Image-load_ARGUMENTS" class="wiki-anchor">&para;</a></h3>


	<ul>
	<li>path, the path to the file</li>
	</ul>


<h3 >RETURNS<a href="#Image-load_RETURNS" class="wiki-anchor">&para;</a></h3>


	<ul>
	<li>s, the surface or nil on failure (see <a href="Sdl-SurfaceObject" class="wiki-page">Surface</a>)</li>
		<li>err, the error message</li>
	</ul>