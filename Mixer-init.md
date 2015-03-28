
<h1 >mixer.init<a href="#Mixer-init_mixerinit" class="wiki-anchor">&para;</a></h1>


	<p>Initialize the module.</p>


<h2 >Function<a href="#Mixer-init_Function" class="wiki-anchor">&para;</a></h2>


<h3 >SYNOPSIS<a href="#Mixer-init_SYNOPSIS" class="wiki-anchor">&para;</a></h3>


<pre><code class="Lua syntaxhl"><span class="CodeRay">flags, ret, err = <span class="keyword">function</span> mixer.<span class="function">init</span>(flags)
</span></code></pre>

<h3 >ARGUMENTS<a href="#Mixer-init_ARGUMENTS" class="wiki-anchor">&para;</a></h3>


	<ul>
	<li>flags, the flags (see <a href="Mixer-Flags" class="wiki-page">mixer.flags</a>)</li>
	</ul>


<h3 >RETURNS<a href="#Mixer-init_RETURNS" class="wiki-anchor">&para;</a></h3>


	<ul>
	<li>flags, the same table if everything was initialized, a modified one with flags initialized (see <a href="Mixer-Flags" class="wiki-page">mixer.flags</a>)</li>
		<li>ret, true on success or nil on failure</li>
		<li>err, the error message</li>
	</ul>