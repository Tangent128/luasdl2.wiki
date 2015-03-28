
<h1 >SDL.getAudioDeviceName<a href="#Sdl-getAudioDeviceName_SDLgetAudioDeviceName" class="wiki-anchor">&para;</a></h1>


	<p>Get an audio device name.</p>


<h2 >Function<a href="#Sdl-getAudioDeviceName_Function" class="wiki-anchor">&para;</a></h2>


<h3 >SYNOPSIS<a href="#Sdl-getAudioDeviceName_SYNOPSIS" class="wiki-anchor">&para;</a></h3>


<pre><code class="Lua syntaxhl"><span class="CodeRay">name, err = <span class="keyword">function</span> SDL.<span class="function">getAudioDeviceName</span>(index, capture)
</span></code></pre>

<h3 >ARGUMENTS<a href="#Sdl-getAudioDeviceName_ARGUMENTS" class="wiki-anchor">&para;</a></h3>


	<ul>
	<li>index, the device index</li>
		<li>capture, true if capture is needed</li>
	</ul>


<h3 >RETURNS<a href="#Sdl-getAudioDeviceName_RETURNS" class="wiki-anchor">&para;</a></h3>


	<ul>
	<li>name, the audio device name or nil on failure</li>
		<li>err, the error message</li>
	</ul>