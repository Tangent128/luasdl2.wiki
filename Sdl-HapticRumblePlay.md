
<h1 >Haptic:rumblePlay<a href="#Sdl-HapticRumblePlay_HapticrumblePlay" class="wiki-anchor">&para;</a></h1>


	<p>Play the rumble.</p>


<h2 >Method<a href="#Sdl-HapticRumblePlay_Method" class="wiki-anchor">&para;</a></h2>


<h3 >SYNOPSIS<a href="#Sdl-HapticRumblePlay_SYNOPSIS" class="wiki-anchor">&para;</a></h3>


<pre><code class="Lua syntaxhl"><span class="CodeRay">ret, err = <span class="keyword">function</span> Haptic:<span class="function">rumblePlay</span>(strength, length)
</span></code></pre>

<h3 >ARGUMENTS<a href="#Sdl-HapticRumblePlay_ARGUMENTS" class="wiki-anchor">&para;</a></h3>


	<ul>
	<li>strength, the strength</li>
		<li>length, the length</li>
	</ul>


<h3 >RETURNS<a href="#Sdl-HapticRumblePlay_RETURNS" class="wiki-anchor">&para;</a></h3>


	<ul>
	<li>ret, true on success or nil on failure</li>
		<li>err, the error message</li>
	</ul>