
<h1 >mixer.fadingChannel<a href="#Mixer-fadingChannel_mixerfadingChannel" class="wiki-anchor">&para;</a></h1>


	<p>Check the fading status.</p>


<h2 >Function<a href="#Mixer-fadingChannel_Function" class="wiki-anchor">&para;</a></h2>


<h3 >SYNOPSIS<a href="#Mixer-fadingChannel_SYNOPSIS" class="wiki-anchor">&para;</a></h3>


<pre><code class="Lua syntaxhl"><span class="CodeRay">status = <span class="keyword">function</span> mixer.<span class="function">fadingChannel</span>(channel)
</span></code></pre>

<h3 >ARGUMENTS<a href="#Mixer-fadingChannel_ARGUMENTS" class="wiki-anchor">&para;</a></h3>


	<ul>
	<li>channel, the channel, don't pass -1</li>
	</ul>


<h3 >RETURNS<a href="#Mixer-fadingChannel_RETURNS" class="wiki-anchor">&para;</a></h3>


	<ul>
	<li>status, the fading status (see <a href="Mixer-Fading" class="wiki-page">mixer.fading</a>)</li>
	</ul>