
<h1 >SDL.getScancodeFromKey<a href="#Sdl-getScancodeFromKey_SDLgetScancodeFromKey" class="wiki-anchor">&para;</a></h1>


	<p>Get a scancode from a key.</p>


<h2 >Function<a href="#Sdl-getScancodeFromKey_Function" class="wiki-anchor">&para;</a></h2>


<h3 >SYNOPSIS<a href="#Sdl-getScancodeFromKey_SYNOPSIS" class="wiki-anchor">&para;</a></h3>


<pre><code class="Lua syntaxhl"><span class="CodeRay">scancode = <span class="keyword">function</span> SDL.<span class="function">getScancodeFromKey</span>(key)
</span></code></pre>

<h3 >ARGUMENTS<a href="#Sdl-getScancodeFromKey_ARGUMENTS" class="wiki-anchor">&para;</a></h3>


	<ul>
	<li>key, the key (see <a href="Sdl-Key" class="wiki-page">SDL.key</a>)</li>
	</ul>


<h3 >RETURNS<a href="#Sdl-getScancodeFromKey_RETURNS" class="wiki-anchor">&para;</a></h3>


	<ul>
	<li>scancode, the scancode (see <a href="Sdl-Scancode" class="wiki-page">SDL.scancode</a>)</li>
	</ul>