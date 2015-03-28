
<h1 >SDL.mixAudio</h1>


<p>Mix some audio.</p>


<h2 >Function</h2>


<h3 >SYNOPSIS</h3>


<pre><code class="Lua syntaxhl"><span class="CodeRay">data, err = <span class="keyword">function</span> SDL.<span class="function">mixAudio</span>(data, volume)
</span></code></pre>

<h3 >ARGUMENTS</h3>


<ul>
<li>data, the audio data</li>
<li>volume, (optional) the volume</li>
</ul>


<h3 >RETURNS</h3>


<ul>
<li>data, the mixed audio or nil on failure</li>
<li>err, the error message</li>
</ul>