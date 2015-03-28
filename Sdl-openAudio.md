
<h1 >SDL.openAudio</h1>


<p>Open the audio. It use the same specs as <a href="Sdl-openAudioDevice" class="wiki-page">SDL.openAudioDevice</a> except that fields <strong>iscapture</strong>, <strong>device</strong> and <strong>allowchanges</strong> are not needed.</p>


<h2 >Function</h2>


<h3 >SYNOPSIS</h3>


<pre><code class="Lua syntaxhl"><span class="CodeRay">dev, err = <span class="keyword">function</span> SDL.<span class="function">openAudio</span>(spec)
</span></code></pre>

<h3 >ARGUMENTS</h3>


<ul>
<li>spec, the specifications</li>
</ul>


<h3 >RETURNS</h3>


<ul>
<li>dev, the device or nil on failure (see <a  class="wiki-page new">AudioDevice</a>)</li>
<li>err, the error message</li>
</ul>


<h3 >SEE ALSO</h3>


<ul>
<li><a href="Sdl-openAudioDevice" class="wiki-page">SDL.openAudioDevice</a></li>
</ul>