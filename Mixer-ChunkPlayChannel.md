
<h1 >Chunk:playChannel<a href="#Mixer-ChunkPlayChannel_ChunkplayChannel" class="wiki-anchor">&para;</a></h1>


	<p>Play the chunk on a channel.</p>


<h2 >Method<a href="#Mixer-ChunkPlayChannel_Method" class="wiki-anchor">&para;</a></h2>


<h3 >SYNOPSIS<a href="#Mixer-ChunkPlayChannel_SYNOPSIS" class="wiki-anchor">&para;</a></h3>


<pre><code class="Lua syntaxhl"><span class="CodeRay">ret, err = <span class="keyword">function</span> Chunk:<span class="function">playChannel</span>(channel, loops, ticks)
</span></code></pre>

<h3 >ARGUMENTS<a href="#Mixer-ChunkPlayChannel_ARGUMENTS" class="wiki-anchor">&para;</a></h3>


	<ul>
	<li>channel, the channel number</li>
		<li>loops, (optional) the number of iterations, default: -1</li>
		<li>ticks, (optional) the max number of milliseconds to play, default: -1</li>
	</ul>


<h3 >RETURNS<a href="#Mixer-ChunkPlayChannel_RETURNS" class="wiki-anchor">&para;</a></h3>


	<ul>
	<li>ret, true on success or nil on failure</li>
		<li>err, the error message</li>
	</ul>