
<h1 >mixer.groupAvailable<a href="#Mixer-groupAvailable_mixergroupAvailable" class="wiki-anchor">&para;</a></h1>


	<p>Get the first channel available.</p>


<h2 >Function<a href="#Mixer-groupAvailable_Function" class="wiki-anchor">&para;</a></h2>


<h3 >SYNOPSIS<a href="#Mixer-groupAvailable_SYNOPSIS" class="wiki-anchor">&para;</a></h3>


<pre><code class="Lua syntaxhl"><span class="CodeRay">channel = <span class="keyword">function</span> mixer.<span class="function">groupAvailable</span>(tag)
</span></code></pre>

<h3 >ARGUMENTS<a href="#Mixer-groupAvailable_ARGUMENTS" class="wiki-anchor">&para;</a></h3>


	<ul>
	<li>tag, (optional) the group number, default: -1</li>
	</ul>


<h3 >RETURNS<a href="#Mixer-groupAvailable_RETURNS" class="wiki-anchor">&para;</a></h3>


	<ul>
	<li>channel, the channel or -1 if not found</li>
	</ul>