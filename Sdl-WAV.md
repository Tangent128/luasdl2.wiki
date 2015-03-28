
<h1 >WAV</h1>


<p>This object is a WAV file description usually loaded from <a href="Sdl-loadWAV" class="wiki-page">SDL.loadWAV</a>.</p>


<h2 >Table</h2>


<h3 >SYNOPSIS</h3>


<pre><code class="Lua syntaxhl"><span class="CodeRay"><span class="keyword">local</span> <span class="local-variable">w</span> = <span class="map"><span class="delimiter">{</span>
    data,
    length,
    format,
    frequency,
    channels,
    samples
<span class="delimiter">}</span></span>
</span></code></pre>

<h3 >FIELDS</h3>


<ul>
<li><strong>data</strong>, (string) the data</li>
<li><strong>length</strong>, (int) the data length</li>
<li><strong>format</strong>, (int) the format (see <a  class="wiki-page">SDL.audioFormat</a>)</li>
<li><strong>frequency</strong>, (int) the frequency</li>
<li><strong>channels</strong>, (int) the number of channels</li>
<li><strong>samples</strong>, (int) the number of samples</li>
</ul>