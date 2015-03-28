
<h1 >Haptic:newEffect<a href="#Sdl-HapticNewEffect_HapticnewEffect" class="wiki-anchor">&para;</a></h1>


	<p>Add a new effect.</p>


<h2 >Method<a href="#Sdl-HapticNewEffect_Method" class="wiki-anchor">&para;</a></h2>


<h3 >SYNOPSIS<a href="#Sdl-HapticNewEffect_SYNOPSIS" class="wiki-anchor">&para;</a></h3>


<pre><code class="Lua syntaxhl"><span class="CodeRay">id, err = <span class="keyword">function</span> Haptic:<span class="function">newEffect</span>(effect)
</span></code></pre>

<h3 >ARGUMENTS<a href="#Sdl-HapticNewEffect_ARGUMENTS" class="wiki-anchor">&para;</a></h3>


	<ul>
	<li>effect, the effect definition (see <a href="Sdl-HapticEffect" class="wiki-page">HapticEffect</a>)</li>
	</ul>


<h3 >RETURNS<a href="#Sdl-HapticNewEffect_RETURNS" class="wiki-anchor">&para;</a></h3>


	<ul>
	<li>id, the effect id or nil on failure</li>
		<li>err, the error message</li>
	</ul>