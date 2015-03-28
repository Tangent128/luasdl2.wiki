
<h1 >SDL.loadWAV<a href="#Sdl-loadWAV_SDLloadWAV" class="wiki-anchor">&para;</a></h1>


	<p>Load a WAV file from a path.</p>


<h2 >Function<a href="#Sdl-loadWAV_Function" class="wiki-anchor">&para;</a></h2>


<h3 >SYNOPSIS<a href="#Sdl-loadWAV_SYNOPSIS" class="wiki-anchor">&para;</a></h3>


<pre><code class="Lua syntaxhl"><span class="CodeRay">data, err = <span class="keyword">function</span> SDL.<span class="function">loadWAV</span>(path)
</span></code></pre>

<h3 >ARGUMENTS<a href="#Sdl-loadWAV_ARGUMENTS" class="wiki-anchor">&para;</a></h3>


	<ul>
	<li>path, the path to the file</li>
	</ul>


<h3 >RETURNS<a href="#Sdl-loadWAV_RETURNS" class="wiki-anchor">&para;</a></h3>


	<ul>
	<li>data, the data description (see <a href="Sdl-WAV" class="wiki-page">WAV</a>)</li>
		<li>err, the error message</li>
	</ul>