
<h1 >SDL.openAudio<a href="#Sdl-openAudio_SDLopenAudio" class="wiki-anchor">&para;</a></h1>


	<p>Open the audio. It use the same specs as <a href="Sdl-openAudioDevice" class="wiki-page">SDL.openAudioDevice</a> except that fields <strong>iscapture</strong>, <strong>device</strong> and <strong>allowchanges</strong> are not needed.</p>


<h2 >Function<a href="#Sdl-openAudio_Function" class="wiki-anchor">&para;</a></h2>


<h3 >SYNOPSIS<a href="#Sdl-openAudio_SYNOPSIS" class="wiki-anchor">&para;</a></h3>


<pre><code class="Lua syntaxhl"><span class="CodeRay">dev, err = <span class="keyword">function</span> SDL.<span class="function">openAudio</span>(spec)
</span></code></pre>

<h3 >ARGUMENTS<a href="#Sdl-openAudio_ARGUMENTS" class="wiki-anchor">&para;</a></h3>


	<ul>
	<li>spec, the specifications</li>
	</ul>


<h3 >RETURNS<a href="#Sdl-openAudio_RETURNS" class="wiki-anchor">&para;</a></h3>


	<ul>
	<li>dev, the device or nil on failure (see <a href="#Sdl-AudioDeviceObject" class="wiki-page new">AudioDevice</a>)</li>
		<li>err, the error message</li>
	</ul>


<h3 >SEE ALSO<a href="#Sdl-openAudio_SEE-ALSO" class="wiki-anchor">&para;</a></h3>


	<ul>
	<li><a href="Sdl-openAudioDevice" class="wiki-page">SDL.openAudioDevice</a></li>
	</ul>