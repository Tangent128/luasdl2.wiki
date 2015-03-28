
<h1 >mixer.groupNewer<a href="#Mixer-groupNewer_mixergroupNewer" class="wiki-anchor">&para;</a></h1>


	<p>Find the newest channel actively playing.</p>


<h2 >Function<a href="#Mixer-groupNewer_Function" class="wiki-anchor">&para;</a></h2>


<h3 >SYNOPSIS<a href="#Mixer-groupNewer_SYNOPSIS" class="wiki-anchor">&para;</a></h3>


<pre><code class="Lua syntaxhl"><span class="CodeRay">channel = <span class="keyword">function</span> mixer.<span class="function">groupNewer</span>(tag)
</span></code></pre>

<h3 >ARGUMENTS<a href="#Mixer-groupNewer_ARGUMENTS" class="wiki-anchor">&para;</a></h3>


	<ul>
	<li>tag, (optional) the tag number, default: -1</li>
	</ul>


<h3 >RETURNS<a href="#Mixer-groupNewer_RETURNS" class="wiki-anchor">&para;</a></h3>


	<ul>
	<li>channel, the channel or -1 if not found</li>
	</ul>