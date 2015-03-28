
<h1 >Music:play<a href="#Mixer-MusicPlay_Musicplay" class="wiki-anchor">&para;</a></h1>


	<p>Play the music.</p>


<h2 >Method<a href="#Mixer-MusicPlay_Method" class="wiki-anchor">&para;</a></h2>


<h3 >SYNOPSIS<a href="#Mixer-MusicPlay_SYNOPSIS" class="wiki-anchor">&para;</a></h3>


<pre><code class="Lua syntaxhl"><span class="CodeRay">ret, err = <span class="keyword">function</span> Music:<span class="function">play</span>(loops)
</span></code></pre>

<h3 >ARGUMENTS<a href="#Mixer-MusicPlay_ARGUMENTS" class="wiki-anchor">&para;</a></h3>


	<ul>
	<li>loops, (optional) number of iterations, default: -1</li>
	</ul>


<h3 >RETURNS<a href="#Mixer-MusicPlay_RETURNS" class="wiki-anchor">&para;</a></h3>


	<ul>
	<li>ret, true on success or nil on failure</li>
		<li>err, the error message</li>
	</ul>