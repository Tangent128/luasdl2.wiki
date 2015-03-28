
<h1 >SDL.logGetOutputFunction<a href="#Sdl-logGetOutputFunction_SDLlogGetOutputFunction" class="wiki-anchor">&para;</a></h1>


	<p>Get the current Lua output function used for any logging.</p>


<h2 >Function<a href="#Sdl-logGetOutputFunction_Function" class="wiki-anchor">&para;</a></h2>


<h3 >SYNOPSIS<a href="#Sdl-logGetOutputFunction_SYNOPSIS" class="wiki-anchor">&para;</a></h3>


<pre><code class="Lua syntaxhl"><span class="CodeRay">f = <span class="keyword">function</span> SDL.<span class="function">logGetOutputFunction</span>()
</span></code></pre>

<h3 >RETURNS<a href="#Sdl-logGetOutputFunction_RETURNS" class="wiki-anchor">&para;</a></h3>


	<ul>
	<li>f, the Lua function or nil if no one is specified (default)</li>
	</ul>