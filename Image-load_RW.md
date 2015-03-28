
<h1 >image.load_RW<a href="#Image-load_RW_imageload_RW" class="wiki-anchor">&para;</a></h1>


	<p>Load an image a surface from a RWops.</p>


<h2 >Function<a href="#Image-load_RW_Function" class="wiki-anchor">&para;</a></h2>


<h3 >SYNOPSIS<a href="#Image-load_RW_SYNOPSIS" class="wiki-anchor">&para;</a></h3>


<pre><code class="Lua syntaxhl"><span class="CodeRay">s, err = <span class="keyword">function</span> image.<span class="function">load</span>(rwops, name)
</span></code></pre>

<h3 >ARGUMENTS<a href="#Image-load_RW_ARGUMENTS" class="wiki-anchor">&para;</a></h3>


	<ul>
	<li>rwops, the RWops (see <a href="#Sdl-RWopsObject" class="wiki-page">RWops</a>)</li>
		<li>name, (optional) the type of file (PNG, JPG, etc.)</li>
	</ul>


<h3 >RETURNS<a href="#Image-load_RW_RETURNS" class="wiki-anchor">&para;</a></h3>


	<ul>
	<li>s, the surface or nil on failure (see <a href="Sdl-SurfaceObject" class="wiki-page">Surface</a>)</li>
		<li>err, the error message</li>
	</ul>