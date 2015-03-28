
<h1 >Window:setGammaRamp<a href="#Sdl-WindowSetGammaRamp_WindowsetGammaRamp" class="wiki-anchor">&para;</a></h1>


	<p>Use this function to set the gamma ramp for a window.</p>


<h2 >Method<a href="#Sdl-WindowSetGammaRamp_Method" class="wiki-anchor">&para;</a></h2>


<h3 >SYNOPSIS<a href="#Sdl-WindowSetGammaRamp_SYNOPSIS" class="wiki-anchor">&para;</a></h3>


<pre><code class="Lua syntaxhl"><span class="CodeRay">ret, err = <span class="keyword">function</span> Window:<span class="function">setGammaRamp</span>(gamma)
</span></code></pre>

<h3 >ARGUMENTS<a href="#Sdl-WindowSetGammaRamp_ARGUMENTS" class="wiki-anchor">&para;</a></h3>


	<ul>
	<li>gamma, a table with 3 arrays of 256 elements representing the channel in the order (red, green, blue)</li>
	</ul>


<h3 >RETURNS<a href="#Sdl-WindowSetGammaRamp_RETURNS" class="wiki-anchor">&para;</a></h3>


	<ul>
	<li>ret, true on success or nil</li>
		<li>err, the error message</li>
	</ul>


<h3 >EXAMPLES<a href="#Sdl-WindowSetGammaRamp_EXAMPLES" class="wiki-anchor">&para;</a></h3>


<pre><code class="Lua syntaxhl"><span class="CodeRay"><span class="keyword">local</span> <span class="local-variable">red</span>    = <span class="map"><span class="delimiter">{</span> <span class="delimiter">}</span></span>
<span class="keyword">local</span> <span class="local-variable">green</span>  = <span class="map"><span class="delimiter">{</span> <span class="delimiter">}</span></span>
<span class="keyword">local</span> <span class="local-variable">blue</span>   = <span class="map"><span class="delimiter">{</span> <span class="delimiter">}</span></span>

<span class="comment">--</span>
<span class="comment">-- Fill red, green and blue arrays from 1 to 256 with your values</span>
<span class="comment">--</span>

win:setGammaRamp(red, green, blue)
</span></code></pre>