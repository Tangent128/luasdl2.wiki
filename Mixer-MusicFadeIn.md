
<h1 >Music:fadeIn<a href="#Mixer-MusicFadeIn_MusicfadeIn" class="wiki-anchor">&para;</a></h1>


	<p>Fade in gradually.</p>


<h2 >Method<a href="#Mixer-MusicFadeIn_Method" class="wiki-anchor">&para;</a></h2>


<h3 >SYNOPSIS<a href="#Mixer-MusicFadeIn_SYNOPSIS" class="wiki-anchor">&para;</a></h3>


<pre><code class="Lua syntaxhl"><span class="CodeRay">ret, err = <span class="keyword">function</span> Music:<span class="function">fadeIn</span>(loops, delay, position)
</span></code></pre>

<h3 >ARGUMENTS<a href="#Mixer-MusicFadeIn_ARGUMENTS" class="wiki-anchor">&para;</a></h3>


	<ul>
	<li>loops, number of iterations</li>
		<li>delay, the delay to reach the full volume</li>
		<li>position, (optional) if set use Mix_FadeInMusicPos</li>
	</ul>


<h3 >RETURNS<a href="#Mixer-MusicFadeIn_RETURNS" class="wiki-anchor">&para;</a></h3>


	<ul>
	<li>ret, true on success or nil on failure</li>
		<li>err, the error message</li>
	</ul>