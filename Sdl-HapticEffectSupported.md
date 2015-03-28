
<h1 >Haptic:effectSupported<a href="#Sdl-HapticEffectSupported_HapticeffectSupported" class="wiki-anchor">&para;</a></h1>


	<p>Check if an effect is supported.</p>


<h2 >Method<a href="#Sdl-HapticEffectSupported_Method" class="wiki-anchor">&para;</a></h2>


<h3 >SYNOPSIS<a href="#Sdl-HapticEffectSupported_SYNOPSIS" class="wiki-anchor">&para;</a></h3>


<pre><code class="Lua syntaxhl"><span class="CodeRay">ret, err = <span class="keyword">function</span> Haptic:<span class="function">effectSupported</span>(effect)
</span></code></pre>

<h3 >ARGUMENTS<a href="#Sdl-HapticEffectSupported_ARGUMENTS" class="wiki-anchor">&para;</a></h3>


	<ul>
	<li>effect, the effect (see <a href="Sdl-HapticEffect" class="wiki-page">HapticEffect</a>)</li>
	</ul>


<h3 >RETURNS<a href="#Sdl-HapticEffectSupported_RETURNS" class="wiki-anchor">&para;</a></h3>


	<ul>
	<li>ret, true or false for supported status or nil on failure</li>
		<li>err, the error message</li>
	</ul>