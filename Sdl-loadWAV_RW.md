
<h1 >SDL.loadWAV_RW</h1>


<p>Load a WAV file from a RWops.</p>


<h2 >Function</h2>


<h3 >SYNOPSIS</h3>


<pre><code class="Lua syntaxhl"><span class="CodeRay">data, err = <span class="keyword">function</span> SDL.<span class="function">loadWAV_RW</span>(rw)
</span></code></pre>

<h3 >ARGUMENTS</h3>


<ul>
<li>rw, the RWops (see <a  class="wiki-page">RWops</a>)</li>
</ul>


<h3 >RETURNS</h3>


<ul>
<li>data, the wav data or nil on failure (see <a href="Sdl-WAV" class="wiki-page">WAV</a>)</li>
<li>err, the error message</li>
</ul>