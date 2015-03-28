
<h1 >mixer.expireChannel<a href="#Mixer-expireChannel_mixerexpireChannel" class="wiki-anchor">&para;</a></h1>


	<p>Halt a channel after a delay.</p>


<h2 >Function<a href="#Mixer-expireChannel_Function" class="wiki-anchor">&para;</a></h2>


<h3 >SYNOPSIS<a href="#Mixer-expireChannel_SYNOPSIS" class="wiki-anchor">&para;</a></h3>


<pre><code class="Lua syntaxhl"><span class="CodeRay">n = <span class="keyword">function</span> mixer.<span class="function">expireChannel</span>(channel, delay)
</span></code></pre>

<h3 >ARGUMENTS<a href="#Mixer-expireChannel_ARGUMENTS" class="wiki-anchor">&para;</a></h3>


	<ul>
	<li>channel, the channel</li>
		<li>delay, the delay in milliseconds</li>
	</ul>


<h3 >RETURNS<a href="#Mixer-expireChannel_RETURNS" class="wiki-anchor">&para;</a></h3>


	<ul>
	<li>n, the number of channels about to expire</li>
	</ul>