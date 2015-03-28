
<h1 >SDL.getBasePath<a href="#Sdl-getBasePath_SDLgetBasePath" class="wiki-anchor">&para;</a></h1>


	<p><strong>Available since <a href="Version-2-0-3-2" class="wiki-page">2.0.3-2</a></strong></p>


	<p>Use this function to get the directory where the application was run from. This is where the application data directory is.</p>


<h2 >Function<a href="#Sdl-getBasePath_Function" class="wiki-anchor">&para;</a></h2>


<h3 >SYNOPSIS<a href="#Sdl-getBasePath_SYNOPSIS" class="wiki-anchor">&para;</a></h3>


<pre><code class="lua syntaxhl"><span class="CodeRay">path, err = <span class="keyword">function</span> SDL.<span class="function">getBasePath</span>()
</span></code></pre>

<h3 >RETURNS<a href="#Sdl-getBasePath_RETURNS" class="wiki-anchor">&para;</a></h3>


	<ul>
	<li>path, the directory or nil on failure</li>
		<li>err, the error message</li>
	</ul>