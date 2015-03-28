
<h1 >SDL.hapticOpen<a href="#Sdl-hapticOpen_SDLhapticOpen" class="wiki-anchor">&para;</a></h1>


	<p>Open a haptic device.</p>


<h2 >Function<a href="#Sdl-hapticOpen_Function" class="wiki-anchor">&para;</a></h2>


<h3 >SYNOPSIS<a href="#Sdl-hapticOpen_SYNOPSIS" class="wiki-anchor">&para;</a></h3>


<pre><code class="Lua syntaxhl"><span class="CodeRay">ht, err = <span class="keyword">function</span> SDL.<span class="function">hapticOpen</span>(index)
</span></code></pre>

<h3 >ARGUMENTS<a href="#Sdl-hapticOpen_ARGUMENTS" class="wiki-anchor">&para;</a></h3>


	<ul>
	<li>index, the index</li>
	</ul>


<h3 >RETURNS<a href="#Sdl-hapticOpen_RETURNS" class="wiki-anchor">&para;</a></h3>


	<ul>
	<li>ht, the haptic object (see <a href="Sdl-HapticObject" class="wiki-page">Haptic</a>)</li>
		<li>err, the error message</li>
	</ul>