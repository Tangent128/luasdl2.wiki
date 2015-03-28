
<h1 >net.set<a href="#Net-set_netset" class="wiki-anchor">&para;</a></h1>


	<p>Create a new socket set.</p>


<h2 >Function<a href="#Net-set_Function" class="wiki-anchor">&para;</a></h2>


<h3 >SYNOPSIS<a href="#Net-set_SYNOPSIS" class="wiki-anchor">&para;</a></h3>


<pre><code class="Lua syntaxhl"><span class="CodeRay">set, err = <span class="keyword">function</span> net.<span class="function">set</span>(max)
</span></code></pre>

<h3 >ARGUMENTS<a href="#Net-set_ARGUMENTS" class="wiki-anchor">&para;</a></h3>


	<ul>
	<li>max, the maximum number of sockets</li>
	</ul>


<h3 >RETURNS<a href="#Net-set_RETURNS" class="wiki-anchor">&para;</a></h3>


	<ul>
	<li>set, the socket set or nil on failure (see <a href="Net-SetObject" class="wiki-page">Set</a>)</li>
		<li>err, the error message</li>
	</ul>