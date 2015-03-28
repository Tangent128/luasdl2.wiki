
<h1 >mixer.loadWAV<a href="#Mixer-loadWAV_mixerloadWAV" class="wiki-anchor">&para;</a></h1>


	<p>Load a wav file as a chunk.</p>


<h2 >Function<a href="#Mixer-loadWAV_Function" class="wiki-anchor">&para;</a></h2>


<h3 >SYNOPSIS<a href="#Mixer-loadWAV_SYNOPSIS" class="wiki-anchor">&para;</a></h3>


<pre><code class="Lua syntaxhl"><span class="CodeRay">chunk, err = <span class="keyword">function</span> mixer.<span class="function">loadWAV</span>(path)
</span></code></pre>

<h3 >ARGUMENTS<a href="#Mixer-loadWAV_ARGUMENTS" class="wiki-anchor">&para;</a></h3>


	<ul>
	<li>path, the path to the file</li>
	</ul>


<h3 >RETURNS<a href="#Mixer-loadWAV_RETURNS" class="wiki-anchor">&para;</a></h3>


	<ul>
	<li>chunk, the chunk or nil on failure (see <a href="Mixer-ChunkObject" class="wiki-page">Chunk</a>)</li>
		<li>err, the error message</li>
	</ul>