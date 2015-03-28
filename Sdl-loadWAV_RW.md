
<h1 >SDL.loadWAV_RW<a href="#Sdl-loadWAV_RW_SDLloadWAV_RW" class="wiki-anchor">&para;</a></h1>


	<p>Load a WAV file from a RWops.</p>


<h2 >Function<a href="#Sdl-loadWAV_RW_Function" class="wiki-anchor">&para;</a></h2>


<h3 >SYNOPSIS<a href="#Sdl-loadWAV_RW_SYNOPSIS" class="wiki-anchor">&para;</a></h3>


<pre><code class="Lua syntaxhl"><span class="CodeRay">data, err = <span class="keyword">function</span> SDL.<span class="function">loadWAV_RW</span>(rw)
</span></code></pre>

<h3 >ARGUMENTS<a href="#Sdl-loadWAV_RW_ARGUMENTS" class="wiki-anchor">&para;</a></h3>


	<ul>
	<li>rw, the RWops (see <a href="#Sdl-RWopsObject" class="wiki-page">RWops</a>)</li>
	</ul>


<h3 >RETURNS<a href="#Sdl-loadWAV_RW_RETURNS" class="wiki-anchor">&para;</a></h3>


	<ul>
	<li>data, the wav data or nil on failure (see <a href="Sdl-WAV" class="wiki-page">WAV</a>)</li>
		<li>err, the error message</li>
	</ul>