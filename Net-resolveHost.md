
<h1 >net.resolveHost<a href="#Net-resolveHost_netresolveHost" class="wiki-anchor">&para;</a></h1>


	<p>Resolve an hostname.</p>


<h2 >Function<a href="#Net-resolveHost_Function" class="wiki-anchor">&para;</a></h2>


<h3 >SYNOPSIS<a href="#Net-resolveHost_SYNOPSIS" class="wiki-anchor">&para;</a></h3>


<pre><code class="Lua syntaxhl"><span class="CodeRay">address, err = <span class="keyword">function</span> net.<span class="function">resolveHost</span>(host, port)
</span></code></pre>

<h3 >ARGUMENTS<a href="#Net-resolveHost_ARGUMENTS" class="wiki-anchor">&para;</a></h3>


	<ul>
	<li>host, the hostname or nil for all interfaces (server use)</li>
		<li>port, the port number</li>
	</ul>


<h3 >RETURNS<a href="#Net-resolveHost_RETURNS" class="wiki-anchor">&para;</a></h3>


	<ul>
	<li>address, the address or nil on failure (see <a href="Net-IpAddress" class="wiki-page">IpAddress</a>)</li>
		<li>err, the error message</li>
	</ul>