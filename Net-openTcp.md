
<h1 >net.openTcp<a href="#Net-openTcp_netopenTcp" class="wiki-anchor">&para;</a></h1>


	<p>Create a TCP object.</p>


<h2 >Function<a href="#Net-openTcp_Function" class="wiki-anchor">&para;</a></h2>


<h3 >SYNOPSIS<a href="#Net-openTcp_SYNOPSIS" class="wiki-anchor">&para;</a></h3>


<pre><code class="Lua syntaxhl"><span class="CodeRay">s, err = <span class="keyword">function</span> net.<span class="function">openTcp</span>(address)
</span></code></pre>

<h3 >ARGUMENTS<a href="#Net-openTcp_ARGUMENTS" class="wiki-anchor">&para;</a></h3>


	<ul>
	<li>address, the IP address (see <a href="Net-IpAddress" class="wiki-page">IpAddress</a>)</li>
	</ul>


<h3 >RETURNS<a href="#Net-openTcp_RETURNS" class="wiki-anchor">&para;</a></h3>


	<ul>
	<li>s, the socket object or nil on failure (see <a href="Net-TcpSocketObject" class="wiki-page">TcpSocket</a>)</li>
		<li>err, the error message</li>
	</ul>