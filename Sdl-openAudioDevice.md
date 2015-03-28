
<h1 >SDL.openAudioDevice<a href="#Sdl-openAudioDevice_SDLopenAudioDevice" class="wiki-anchor">&para;</a></h1>


	<p>Open an audio device.</p>


	<p>The spec table may or must have the following fields:</p>


	<ul>
	<li><strong>callback</strong>, a path to a .lua file which returns the callback function (see <a href="Sdl-AudioCallback" class="wiki-page">AudioCallback</a>)</li>
		<li><strong>iscapture</strong>, set to true if capture is required</li>
		<li><strong>allowchanges</strong>, (optional) allow modifications of the specifications</li>
		<li><strong>device</strong>, (optional) the device name</li>
		<li><strong>frequency</strong>, (optional) the frequency</li>
		<li><strong>format</strong>, (optional) the format (see <a href="Sdl-AudioFormat" class="wiki-page">SDL.audioFormat</a>)</li>
		<li><strong>channels</strong>, (optional) number of channels</li>
		<li><strong>samples</strong>, (optional) number of samples</li>
	</ul>


<h2 >Function<a href="#Sdl-openAudioDevice_Function" class="wiki-anchor">&para;</a></h2>


<h3 >SYNOPSIS<a href="#Sdl-openAudioDevice_SYNOPSIS" class="wiki-anchor">&para;</a></h3>


<pre><code class="Lua syntaxhl"><span class="CodeRay">dev, err = <span class="keyword">function</span> SDL.<span class="function">openAudioDevice</span>(spec)
</span></code></pre>

<h3 >ARGUMENTS<a href="#Sdl-openAudioDevice_ARGUMENTS" class="wiki-anchor">&para;</a></h3>


	<ul>
	<li>spec, the specifications</li>
	</ul>


<h3 >RETURNS<a href="#Sdl-openAudioDevice_RETURNS" class="wiki-anchor">&para;</a></h3>


	<ul>
	<li>dev, the device or nil on failure (see <a href="#Sdl-AudioDeviceObject" class="wiki-page new">AudioDevice</a>)</li>
		<li>err, the error message</li>
	</ul>