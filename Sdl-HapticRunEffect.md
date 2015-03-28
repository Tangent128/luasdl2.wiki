
<h1 >Haptic:runEffect<a href="#Sdl-HapticRunEffect_HapticrunEffect" class="wiki-anchor">&para;</a></h1>


	<p>Run an effect.</p>


<h2 >Method<a href="#Sdl-HapticRunEffect_Method" class="wiki-anchor">&para;</a></h2>


<h3 >SYNOPSIS<a href="#Sdl-HapticRunEffect_SYNOPSIS" class="wiki-anchor">&para;</a></h3>


<pre><code class="Lua syntaxhl"><span class="CodeRay">ret, err = <span class="keyword">function</span> Haptic:<span class="function">runEffect</span>(id, iterations)
</span></code></pre>

<h3 >ARGUMENTS<a href="#Sdl-HapticRunEffect_ARGUMENTS" class="wiki-anchor">&para;</a></h3>


	<ul>
	<li>id, the effect id</li>
		<li>iterations, number of iterations</li>
	</ul>


<h3 >RETURNS<a href="#Sdl-HapticRunEffect_RETURNS" class="wiki-anchor">&para;</a></h3>


	<ul>
	<li>ret, true on success or nil on failure</li>
		<li>err, the error message</li>
	</ul>