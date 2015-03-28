
<h1 >mixer.loadWAV_RW</h1>


<p>Load a chunk from a RWops.</p>


<h2 >Function</h2>


<h3 >SYNOPSIS</h3>


<pre><code class="Lua syntaxhl"><span class="CodeRay">chunk,err = <span class="keyword">function</span> mixer.<span class="function">loadWAV_RW</span>(rw)
</span></code></pre>

<h3 >ARGUMENTS</h3>


<ul>
<li>rw, the RWops (see <a  class="wiki-page">RWops</a>)</li>
</ul>


<h3 >RETURNS</h3>


<ul>
<li>chunk, the chunk object or nil on failure (see <a href="Mixer-ChunkObject" class="wiki-page">Chunk</a>)</li>
<li>err, the error message</li>
</ul>