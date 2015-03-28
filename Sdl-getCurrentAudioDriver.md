
<h1 >SDL.getCurrentAudioDriver<a href="#Sdl-getCurrentAudioDriver_SDLgetCurrentAudioDriver" class="wiki-anchor">&para;</a></h1>


	<p>Get the current audio driver name.</p>


<h2 >Function<a href="#Sdl-getCurrentAudioDriver_Function" class="wiki-anchor">&para;</a></h2>


<h3 >SYNOPSIS<a href="#Sdl-getCurrentAudioDriver_SYNOPSIS" class="wiki-anchor">&para;</a></h3>


<pre><code class="Lua syntaxhl"><span class="CodeRay">name, err = <span class="keyword">function</span> SDL.<span class="function">getCurrentAudioDriver</span>()
</span></code></pre>

<h3 >RETURNS<a href="#Sdl-getCurrentAudioDriver_RETURNS" class="wiki-anchor">&para;</a></h3>


	<ul>
	<li>name, the audio driver name or nil on failure</li>
		<li>err, the error message</li>
	</ul>