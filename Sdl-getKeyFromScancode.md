
<h1 >SDL.getKeyFromScancode<a href="#Sdl-getKeyFromScancode_SDLgetKeyFromScancode" class="wiki-anchor">&para;</a></h1>


	<p>Get a key from a scancode.</p>


<h2 >Function<a href="#Sdl-getKeyFromScancode_Function" class="wiki-anchor">&para;</a></h2>


<h3 >SYNOPSIS<a href="#Sdl-getKeyFromScancode_SYNOPSIS" class="wiki-anchor">&para;</a></h3>


<pre><code class="Lua syntaxhl"><span class="CodeRay">key = <span class="keyword">function</span> SDL.<span class="function">getKeyFromScancode</span>(scancode)
</span></code></pre>

<h3 >ARGUMENTS<a href="#Sdl-getKeyFromScancode_ARGUMENTS" class="wiki-anchor">&para;</a></h3>


	<ul>
	<li>scancode, the scancode (see <a href="Sdl-Scancode" class="wiki-page">SDL.scancode</a>)</li>
	</ul>


<h3 >RETURNS<a href="#Sdl-getKeyFromScancode_RETURNS" class="wiki-anchor">&para;</a></h3>


	<ul>
	<li>key, the key (see <a href="Sdl-Key" class="wiki-page">SDL.key</a>)</li>
	</ul>