
<h1 >mixer.groupChannels<a href="#Mixer-groupChannels_mixergroupChannels" class="wiki-anchor">&para;</a></h1>


	<p>Group several channels.</p>


<h2 >Function<a href="#Mixer-groupChannels_Function" class="wiki-anchor">&para;</a></h2>


<h3 >SYNOPSIS<a href="#Mixer-groupChannels_SYNOPSIS" class="wiki-anchor">&para;</a></h3>


<pre><code class="Lua syntaxhl"><span class="CodeRay">n = <span class="keyword">function</span> mixer.<span class="function">groupChannels</span>(from, to, tag)
</span></code></pre>

<h3 >ARGUMENTS<a href="#Mixer-groupChannels_ARGUMENTS" class="wiki-anchor">&para;</a></h3>


	<ul>
	<li>from, the first range number</li>
		<li>to, the second range number</li>
		<li>tag, (optional) the tag number, default: -1</li>
	</ul>


<h3 >RETURNS<a href="#Mixer-groupChannels_RETURNS" class="wiki-anchor">&para;</a></h3>


	<ul>
	<li>n, the number of channels grouped</li>
	</ul>