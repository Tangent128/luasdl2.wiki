
<h1 >mixer.groupOldest<a href="#Mixer-groupOldest_mixergroupOldest" class="wiki-anchor">&para;</a></h1>


	<p>Find the oldest channel actively playing.</p>


<h2 >Function<a href="#Mixer-groupOldest_Function" class="wiki-anchor">&para;</a></h2>


<h3 >SYNOPSIS<a href="#Mixer-groupOldest_SYNOPSIS" class="wiki-anchor">&para;</a></h3>


<pre><code class="Lua syntaxhl"><span class="CodeRay">channel = <span class="keyword">function</span> mixer.<span class="function">groupOldest</span>(tag)
</span></code></pre>

<h3 >ARGUMENTS<a href="#Mixer-groupOldest_ARGUMENTS" class="wiki-anchor">&para;</a></h3>


	<ul>
	<li>tag, (optional) the tag number, default: -1</li>
	</ul>


<h3 >RETURNS<a href="#Mixer-groupOldest_RETURNS" class="wiki-anchor">&para;</a></h3>


	<ul>
	<li>channel, the channel or -1 if not found</li>
	</ul>