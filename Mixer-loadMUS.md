
<h1 >mixer.loadMUS<a href="#Mixer-loadMUS_mixerloadMUS" class="wiki-anchor">&para;</a></h1>


	<p>Load a music by path.</p>


<h2 >Function<a href="#Mixer-loadMUS_Function" class="wiki-anchor">&para;</a></h2>


<h3 >SYNOPSIS<a href="#Mixer-loadMUS_SYNOPSIS" class="wiki-anchor">&para;</a></h3>


<pre><code class="Lua syntaxhl"><span class="CodeRay">music, err = <span class="keyword">function</span> mixer.<span class="function">loadMUS</span>(path)
</span></code></pre>

<h3 >ARGUMENTS<a href="#Mixer-loadMUS_ARGUMENTS" class="wiki-anchor">&para;</a></h3>


	<ul>
	<li>path, the path to the file</li>
	</ul>


<h3 >RETURNS<a href="#Mixer-loadMUS_RETURNS" class="wiki-anchor">&para;</a></h3>


	<ul>
	<li>music, the music object or nil on failure (see <a href="Mixer-MusicObject" class="wiki-page">Music</a>)</li>
		<li>err, the error message</li>
	</ul>