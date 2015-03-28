
<h1 >SDL.getAudioDriver<a href="#Sdl-getAudioDriver_SDLgetAudioDriver" class="wiki-anchor">&para;</a></h1>


	<p>Get an audio driver name.</p>


<h2 >Function<a href="#Sdl-getAudioDriver_Function" class="wiki-anchor">&para;</a></h2>


<h3 >SYNOPSIS<a href="#Sdl-getAudioDriver_SYNOPSIS" class="wiki-anchor">&para;</a></h3>


<pre><code class="Lua syntaxhl"><span class="CodeRay">name, err = <span class="keyword">function</span> SDL.<span class="function">getAudioDriver</span>(index)
</span></code></pre>

<h3 >ARGUMENTS<a href="#Sdl-getAudioDriver_ARGUMENTS" class="wiki-anchor">&para;</a></h3>


	<ul>
	<li>index, the audio driver index</li>
	</ul>


<h3 >RETURNS<a href="#Sdl-getAudioDriver_RETURNS" class="wiki-anchor">&para;</a></h3>


	<ul>
	<li>name, the driver name or nil on failure</li>
		<li>err, the error message</li>
	</ul>