
<h1 >mixer.loadWAV_RW<a href="#Mixer-loadWAV_RW_mixerloadWAV_RW" class="wiki-anchor">&para;</a></h1>


	<p>Load a chunk from a RWops.</p>


<h2 >Function<a href="#Mixer-loadWAV_RW_Function" class="wiki-anchor">&para;</a></h2>


<h3 >SYNOPSIS<a href="#Mixer-loadWAV_RW_SYNOPSIS" class="wiki-anchor">&para;</a></h3>


<pre><code class="Lua syntaxhl"><span class="CodeRay">chunk,err = <span class="keyword">function</span> mixer.<span class="function">loadWAV_RW</span>(rw)
</span></code></pre>

<h3 >ARGUMENTS<a href="#Mixer-loadWAV_RW_ARGUMENTS" class="wiki-anchor">&para;</a></h3>


	<ul>
	<li>rw, the RWops (see <a href="#Sdl-RWopsObject" class="wiki-page">RWops</a>)</li>
	</ul>


<h3 >RETURNS<a href="#Mixer-loadWAV_RW_RETURNS" class="wiki-anchor">&para;</a></h3>


	<ul>
	<li>chunk, the chunk object or nil on failure (see <a href="Mixer-ChunkObject" class="wiki-page">Chunk</a>)</li>
		<li>err, the error message</li>
	</ul>