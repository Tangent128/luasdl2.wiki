
<h1 >Haptic:stopEffect<a href="#Sdl-HapticStopEffect_HapticstopEffect" class="wiki-anchor">&para;</a></h1>


	<p>Stop an effect.</p>


<h2 >Method<a href="#Sdl-HapticStopEffect_Method" class="wiki-anchor">&para;</a></h2>


<h3 >SYNOPSIS<a href="#Sdl-HapticStopEffect_SYNOPSIS" class="wiki-anchor">&para;</a></h3>


<pre><code class="Lua syntaxhl"><span class="CodeRay">ret, err = <span class="keyword">function</span> Haptic:<span class="function">stopEffect</span>(id)
</span></code></pre>

<h3 >ARGUMENTS<a href="#Sdl-HapticStopEffect_ARGUMENTS" class="wiki-anchor">&para;</a></h3>


	<ul>
	<li>id, the effect id</li>
	</ul>


<h3 >RETURNS<a href="#Sdl-HapticStopEffect_RETURNS" class="wiki-anchor">&para;</a></h3>


	<ul>
	<li>ret, true on success or nil on failure</li>
		<li>err, the error message</li>
	</ul>