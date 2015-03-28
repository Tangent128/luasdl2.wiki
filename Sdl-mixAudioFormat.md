
<h1 >SDL.mixAudioFormat<a href="#Sdl-mixAudioFormat_SDLmixAudioFormat" class="wiki-anchor">&para;</a></h1>


	<p>Mix some audio with a format.</p>


<h2 >Function<a href="#Sdl-mixAudioFormat_Function" class="wiki-anchor">&para;</a></h2>


<h3 >SYNOPSIS<a href="#Sdl-mixAudioFormat_SYNOPSIS" class="wiki-anchor">&para;</a></h3>


<pre><code class="Lua syntaxhl"><span class="CodeRay">data, err = <span class="keyword">function</span> SDL.<span class="function">mixAudioFormat</span>(data, format, volume)
</span></code></pre>

<h3 >ARGUMENTS<a href="#Sdl-mixAudioFormat_ARGUMENTS" class="wiki-anchor">&para;</a></h3>


	<ul>
	<li>data, the audio data</li>
		<li>format, the format (see <a href="Sdl-AudioFormat" class="wiki-page">SDL.audioFormat</a>)</li>
		<li>volume, (optional) the volume</li>
	</ul>


<h3 >RETURNS<a href="#Sdl-mixAudioFormat_RETURNS" class="wiki-anchor">&para;</a></h3>


	<ul>
	<li>data, the mixed data or nil on failure</li>
		<li>err, the error message</li>
	</ul>