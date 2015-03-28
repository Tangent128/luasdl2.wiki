
<h1 >Window:getGammaRamp<a href="#Sdl-WindowGetGammaRamp_WindowgetGammaRamp" class="wiki-anchor">&para;</a></h1>


	<p>Use this function to get the gamma ramp for a window.</p>


<h2 >Method<a href="#Sdl-WindowGetGammaRamp_Method" class="wiki-anchor">&para;</a></h2>


<h3 >SYNOPSIS<a href="#Sdl-WindowGetGammaRamp_SYNOPSIS" class="wiki-anchor">&para;</a></h3>


<pre><code class="Lua syntaxhl"><span class="CodeRay">gamma = <span class="keyword">function</span> Window:<span class="function">getGammaRamp</span>()
</span></code></pre>

<h3 >RETURNS<a href="#Sdl-WindowGetGammaRamp_RETURNS" class="wiki-anchor">&para;</a></h3>


	<ul>
	<li>gamma, a sequence table with 3 tables of 256 integers in the following order: red, green blue</li>
	</ul>


<h3 >EXAMPLES<a href="#Sdl-WindowGetGammaRamp_EXAMPLES" class="wiki-anchor">&para;</a></h3>


<pre><code class="Lua syntaxhl"><span class="CodeRay"><span class="keyword">local</span> <span class="local-variable">gamma</span> = win:getGammaRamp()

<span class="predefined">print</span>(<span class="string"><span class="delimiter">&quot;</span><span class="content">Red</span><span class="delimiter">&quot;</span></span>)
<span class="keyword">for</span> i = <span class="integer">1</span>, <span class="integer">256</span> <span class="keyword">do</span>
    <span class="predefined">print</span>(string.format(<span class="string"><span class="delimiter">&quot;</span><span class="content">%d</span><span class="delimiter">&quot;</span></span>, gamma[<span class="integer">1</span>][i]))
<span class="keyword">end</span>

<span class="predefined">print</span>(<span class="string"><span class="delimiter">&quot;</span><span class="content">Green</span><span class="delimiter">&quot;</span></span>)
<span class="keyword">for</span> i = <span class="integer">1</span>, <span class="integer">256</span> <span class="keyword">do</span>
    <span class="predefined">print</span>(string.format(<span class="string"><span class="delimiter">&quot;</span><span class="content">%d</span><span class="delimiter">&quot;</span></span>, gamma[<span class="integer">2</span>][i]))
<span class="keyword">end</span>

<span class="predefined">print</span>(<span class="string"><span class="delimiter">&quot;</span><span class="content">Blue</span><span class="delimiter">&quot;</span></span>)
<span class="keyword">for</span> i = <span class="integer">1</span>, <span class="integer">256</span> <span class="keyword">do</span>
    <span class="predefined">print</span>(string.format(<span class="string"><span class="delimiter">&quot;</span><span class="content">%d</span><span class="delimiter">&quot;</span></span>, gamma[<span class="integer">3</span>][i]))
<span class="keyword">end</span>
</span></code></pre>