
<h1 >mixer.openAudio<a href="#Mixer-openAudio_mixeropenAudio" class="wiki-anchor">&para;</a></h1>


	<p>Open the audio system.</p>


<h2 >Function<a href="#Mixer-openAudio_Function" class="wiki-anchor">&para;</a></h2>


<h3 >SYNOPSIS<a href="#Mixer-openAudio_SYNOPSIS" class="wiki-anchor">&para;</a></h3>


<pre><code class="Lua syntaxhl"><span class="CodeRay">ret, err = <span class="keyword">function</span> mixer.<span class="function">openAudio</span>(frequency, format, channels, chunksize)
</span></code></pre>

<h3 >ARGUMENTS<a href="#Mixer-openAudio_ARGUMENTS" class="wiki-anchor">&para;</a></h3>


	<ul>
	<li>frequency, the frequency</li>
		<li>format, the format (see <a href="Sdl-AudioFormat" class="wiki-page">SDL.audioFormat</a>)</li>
		<li>channels, the number of channels</li>
		<li>chunksize, the chunksize</li>
	</ul>


<h3 >RETURNS<a href="#Mixer-openAudio_RETURNS" class="wiki-anchor">&para;</a></h3>


	<ul>
	<li>ret, true on success or nil on failure</li>
		<li>err, the error message</li>
	</ul>