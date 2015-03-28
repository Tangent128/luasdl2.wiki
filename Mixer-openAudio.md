
<h1 >mixer.openAudio</h1>


<p>Open the audio system.</p>


<h2 >Function</h2>


<h3 >SYNOPSIS</h3>


<pre><code class="Lua syntaxhl"><span class="CodeRay">ret, err = <span class="keyword">function</span> mixer.<span class="function">openAudio</span>(frequency, format, channels, chunksize)
</span></code></pre>

<h3 >ARGUMENTS</h3>


<ul>
<li>frequency, the frequency</li>
<li>format, the format (see <a href="Sdl-AudioFormat" class="wiki-page">SDL.audioFormat</a>)</li>
<li>channels, the number of channels</li>
<li>chunksize, the chunksize</li>
</ul>


<h3 >RETURNS</h3>


<ul>
<li>ret, true on success or nil on failure</li>
<li>err, the error message</li>
</ul>