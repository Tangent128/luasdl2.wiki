
<h1 >mixer.paused<a href="#Mixer-paused_mixerpaused" class="wiki-anchor">&para;</a></h1>


	<p>Check how many channels are paused.</p>


<h2 >Function<a href="#Mixer-paused_Function" class="wiki-anchor">&para;</a></h2>


<h3 >SYNOPSIS<a href="#Mixer-paused_SYNOPSIS" class="wiki-anchor">&para;</a></h3>


<pre><code class="Lua syntaxhl"><span class="CodeRay">ret = <span class="keyword">function</span> mixer.<span class="function">paused</span>(channel)
</span></code></pre>

<h3 >ARGUMENTS<a href="#Mixer-paused_ARGUMENTS" class="wiki-anchor">&para;</a></h3>


	<ul>
	<li>channel, (optional) the channel, default: -1</li>
	</ul>


<h3 >RETURNS<a href="#Mixer-paused_RETURNS" class="wiki-anchor">&para;</a></h3>


	<ul>
	<li>ret, the status, -1, 0 or 1</li>
	</ul>