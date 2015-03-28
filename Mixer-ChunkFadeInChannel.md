
<h1 >Chunk:fadeInChannel<a href="#Mixer-ChunkFadeInChannel_ChunkfadeInChannel" class="wiki-anchor">&para;</a></h1>


	<p>Gradually fade in the chunk.</p>


<h2 >Method<a href="#Mixer-ChunkFadeInChannel_Method" class="wiki-anchor">&para;</a></h2>


<h3 >SYNOPSIS<a href="#Mixer-ChunkFadeInChannel_SYNOPSIS" class="wiki-anchor">&para;</a></h3>


<pre><code class="Lua syntaxhl"><span class="CodeRay">ret, err = <span class="keyword">function</span> Chunk:<span class="function">fadeInChannel</span>(channel, loops, delay, ticks)
</span></code></pre>

<h3 >ARGUMENTS<a href="#Mixer-ChunkFadeInChannel_ARGUMENTS" class="wiki-anchor">&para;</a></h3>


	<ul>
	<li>channel, the channel</li>
		<li>loops, the number of iterations</li>
		<li>delay, the delay to reach full volume</li>
		<li>ticks, (optional) max time to play in milliseconds, default: -1</li>
	</ul>


<h3 >RETURNS<a href="#Mixer-ChunkFadeInChannel_RETURNS" class="wiki-anchor">&para;</a></h3>


	<ul>
	<li>ret, true on success or nil on failure</li>
		<li>err, the error message</li>
	</ul>