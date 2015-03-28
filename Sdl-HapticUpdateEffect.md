
<h1 >Haptic:updateEffect<a href="#Sdl-HapticUpdateEffect_HapticupdateEffect" class="wiki-anchor">&para;</a></h1>


	<p>Update an existing effect.</p>


<h2 >Method<a href="#Sdl-HapticUpdateEffect_Method" class="wiki-anchor">&para;</a></h2>


<h3 >SYNOPSIS<a href="#Sdl-HapticUpdateEffect_SYNOPSIS" class="wiki-anchor">&para;</a></h3>


<pre><code class="Lua syntaxhl"><span class="CodeRay">ret, err = <span class="keyword">function</span> Haptic:<span class="function">updateEffect</span>(id, e)
</span></code></pre>

<h3 >ARGUMENTS<a href="#Sdl-HapticUpdateEffect_ARGUMENTS" class="wiki-anchor">&para;</a></h3>


	<ul>
	<li>id, the effect id to change</li>
		<li>e, the effect (see <a href="Sdl-HapticEffect" class="wiki-page">HapticEffect</a>)</li>
	</ul>


<h3 >RETURNS<a href="#Sdl-HapticUpdateEffect_RETURNS" class="wiki-anchor">&para;</a></h3>


	<ul>
	<li>ret, true on success or nil on failure</li>
		<li>err, the error message</li>
	</ul>