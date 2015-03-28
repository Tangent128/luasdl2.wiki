
<h1 >SDL.audioInit<a href="#Sdl-audioInit_SDLaudioInit" class="wiki-anchor">&para;</a></h1>


	<p>Initialize the audio system.</p>


<h2 >Function<a href="#Sdl-audioInit_Function" class="wiki-anchor">&para;</a></h2>


<h3 >SYNOPSIS<a href="#Sdl-audioInit_SYNOPSIS" class="wiki-anchor">&para;</a></h3>


<pre><code class="Lua syntaxhl"><span class="CodeRay">ret, err = <span class="keyword">function</span> SDL.<span class="function">audioInit</span>(name)
</span></code></pre>

<h3 >ARGUMENTS<a href="#Sdl-audioInit_ARGUMENTS" class="wiki-anchor">&para;</a></h3>


	<ul>
	<li>name, the audio driver name</li>
	</ul>


<h3 >RETURNS<a href="#Sdl-audioInit_RETURNS" class="wiki-anchor">&para;</a></h3>


	<ul>
	<li>ret, true on success or nil on failure</li>
		<li>err, the error message</li>
	</ul>