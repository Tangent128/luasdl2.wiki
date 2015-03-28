
<h1 >Music:setPosition<a href="#Mixer-MusicSetPosition_MusicsetPosition" class="wiki-anchor">&para;</a></h1>


	<p>Set the music position.</p>


<h2 >Method<a href="#Mixer-MusicSetPosition_Method" class="wiki-anchor">&para;</a></h2>


<h3 >SYNOPSIS<a href="#Mixer-MusicSetPosition_SYNOPSIS" class="wiki-anchor">&para;</a></h3>


<pre><code class="Lua syntaxhl"><span class="CodeRay">ret, err = <span class="keyword">function</span> Music:<span class="function">setPosition</span>(pos)
</span></code></pre>

<h3 >ARGUMENTS<a href="#Mixer-MusicSetPosition_ARGUMENTS" class="wiki-anchor">&para;</a></h3>


	<ul>
	<li>pos, the position as a float</li>
	</ul>


<h3 >RETURNS<a href="#Mixer-MusicSetPosition_RETURNS" class="wiki-anchor">&para;</a></h3>


	<ul>
	<li>ret, true on success or nil on failure</li>
		<li>err, the error message</li>
	</ul>