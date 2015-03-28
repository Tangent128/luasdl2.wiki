
<h1 >mixer.loadWAV</h1>


<p>Load a wav file as a chunk.</p>


<h2 >Function</h2>


<h3 >SYNOPSIS</h3>


<pre><code class="Lua syntaxhl"><span class="CodeRay">chunk, err = <span class="keyword">function</span> mixer.<span class="function">loadWAV</span>(path)
</span></code></pre>

<h3 >ARGUMENTS</h3>


<ul>
<li>path, the path to the file</li>
</ul>


<h3 >RETURNS</h3>


<ul>
<li>chunk, the chunk or nil on failure (see <a href="Mixer-ChunkObject" class="wiki-page">Chunk</a>)</li>
<li>err, the error message</li>
</ul>