
<h1 >SDL.getAudioDeviceName</h1>


<p>Get an audio device name.</p>


<h2 >Function</h2>


<h3 >SYNOPSIS</h3>


<pre><code class="Lua syntaxhl"><span class="CodeRay">name, err = <span class="keyword">function</span> SDL.<span class="function">getAudioDeviceName</span>(index, capture)
</span></code></pre>

<h3 >ARGUMENTS</h3>


<ul>
<li>index, the device index</li>
<li>capture, true if capture is needed</li>
</ul>


<h3 >RETURNS</h3>


<ul>
<li>name, the audio device name or nil on failure</li>
<li>err, the error message</li>
</ul>