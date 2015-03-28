
<h1 >SDL.mixAudio<a href="#Sdl-mixAudio_SDLmixAudio" class="wiki-anchor">&para;</a></h1>


	<p>Mix some audio.</p>


<h2 >Function<a href="#Sdl-mixAudio_Function" class="wiki-anchor">&para;</a></h2>


<h3 >SYNOPSIS<a href="#Sdl-mixAudio_SYNOPSIS" class="wiki-anchor">&para;</a></h3>


<pre><code class="Lua syntaxhl"><span class="CodeRay">data, err = <span class="keyword">function</span> SDL.<span class="function">mixAudio</span>(data, volume)
</span></code></pre>

<h3 >ARGUMENTS<a href="#Sdl-mixAudio_ARGUMENTS" class="wiki-anchor">&para;</a></h3>


	<ul>
	<li>data, the audio data</li>
		<li>volume, (optional) the volume</li>
	</ul>


<h3 >RETURNS<a href="#Sdl-mixAudio_RETURNS" class="wiki-anchor">&para;</a></h3>


	<ul>
	<li>data, the mixed audio or nil on failure</li>
		<li>err, the error message</li>
	</ul>