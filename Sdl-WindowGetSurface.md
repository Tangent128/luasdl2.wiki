
<h1 >Window:getSurface<a href="#Sdl-WindowGetSurface_WindowgetSurface" class="wiki-anchor">&para;</a></h1>


	<p>Get the window surface. The surface will not be garbage collected.</p>


<h2 >Method<a href="#Sdl-WindowGetSurface_Method" class="wiki-anchor">&para;</a></h2>


<h3 >SYNOPSIS<a href="#Sdl-WindowGetSurface_SYNOPSIS" class="wiki-anchor">&para;</a></h3>


<pre><code class="Lua syntaxhl"><span class="CodeRay">surface, err = <span class="keyword">function</span> Window:<span class="function">getSurface</span>()
</span></code></pre>

<h3 >RETURNS<a href="#Sdl-WindowGetSurface_RETURNS" class="wiki-anchor">&para;</a></h3>


	<ul>
	<li>surface, the surface or nil (see <a href="Sdl-SurfaceObject" class="wiki-page">Surface</a>)</li>
		<li>err, the error message</li>
	</ul>