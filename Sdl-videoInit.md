
<h1 >SDL.videoInit<a href="#Sdl-videoInit_SDLvideoInit" class="wiki-anchor">&para;</a></h1>


	<p>Initialize the video system.</p>


<h2 >Function<a href="#Sdl-videoInit_Function" class="wiki-anchor">&para;</a></h2>


<h3 >SYNOPSIS<a href="#Sdl-videoInit_SYNOPSIS" class="wiki-anchor">&para;</a></h3>


<pre><code class="Lua syntaxhl"><span class="CodeRay">ret, err = <span class="keyword">function</span> SDL.<span class="function">videoInit</span>(name)
</span></code></pre>

<h3 >ARGUMENTS<a href="#Sdl-videoInit_ARGUMENTS" class="wiki-anchor">&para;</a></h3>


	<ul>
	<li>name, (optional) the driver name</li>
	</ul>


<h3 >RETURNS<a href="#Sdl-videoInit_RETURNS" class="wiki-anchor">&para;</a></h3>


	<ul>
	<li>ret, true on success or nil on failure</li>
		<li>err, the error message</li>
	</ul>