
<h1 >net.resolveIp<a href="#Net-resolveIp_netresolveIp" class="wiki-anchor">&para;</a></h1>


	<p>Resolve the host address from an <a href="Net-IpAddress" class="wiki-page">IpAddress</a>.</p>


<h2 >Function<a href="#Net-resolveIp_Function" class="wiki-anchor">&para;</a></h2>


<h3 >SYNOPSIS<a href="#Net-resolveIp_SYNOPSIS" class="wiki-anchor">&para;</a></h3>


<pre><code class="Lua syntaxhl"><span class="CodeRay">host, err = <span class="keyword">function</span> net.<span class="function">resolveIp</span>(address)
</span></code></pre>

<h3 >ARGUMENTS<a href="#Net-resolveIp_ARGUMENTS" class="wiki-anchor">&para;</a></h3>


	<ul>
	<li>address, the IP address (see <a href="Net-IpAddress" class="wiki-page">IpAddress</a>)</li>
	</ul>


<h3 >RETURNS<a href="#Net-resolveIp_RETURNS" class="wiki-anchor">&para;</a></h3>


	<ul>
	<li>host, the hostname or nil on failure</li>
		<li>err, the error message</li>
	</ul>