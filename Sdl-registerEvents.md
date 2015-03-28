
<h1 >SDL.registerEvents<a href="#Sdl-registerEvents_SDLregisterEvents" class="wiki-anchor">&para;</a></h1>


	<p>Use this function to allocate a set of user-defined events, and return the beginning event number for that set of events.</p>


<h2 >Function<a href="#Sdl-registerEvents_Function" class="wiki-anchor">&para;</a></h2>


<h3 >SYNOPSIS<a href="#Sdl-registerEvents_SYNOPSIS" class="wiki-anchor">&para;</a></h3>


<pre><code class="Lua syntaxhl"><span class="CodeRay"><span class="keyword">function</span> SDL.<span class="function">registerEvents</span>(num)
</span></code></pre>

<h3 >ARGUMENTS<a href="#Sdl-registerEvents_ARGUMENTS" class="wiki-anchor">&para;</a></h3>


	<ul>
	<li>num, the number of events to allocate</li>
	</ul>


<h3 >RETURNS<a href="#Sdl-registerEvents_RETURNS" class="wiki-anchor">&para;</a></h3>


	<ul>
	<li>the beginning event number on success or nil</li>
		<li>the error message</li>
	</ul>