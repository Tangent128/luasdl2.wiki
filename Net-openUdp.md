
<h1 >net.openUdp<a href="#Net-openUdp_netopenUdp" class="wiki-anchor">&para;</a></h1>


	<p>Create a UDP object.</p>


<h2 >Function<a href="#Net-openUdp_Function" class="wiki-anchor">&para;</a></h2>


<h3 >SYNOPSIS<a href="#Net-openUdp_SYNOPSIS" class="wiki-anchor">&para;</a></h3>


<pre><code class="Lua syntaxhl"><span class="CodeRay">s, err = <span class="keyword">function</span> net.<span class="function">openUdp</span>(port)
</span></code></pre>

<h3 >ARGUMENTS<a href="#Net-openUdp_ARGUMENTS" class="wiki-anchor">&para;</a></h3>


	<ul>
	<li>port, the port number</li>
	</ul>


<h3 >RETURNS<a href="#Net-openUdp_RETURNS" class="wiki-anchor">&para;</a></h3>


	<ul>
	<li>s, the socket object or nil on failure (see <a href="Net-UdpSocketObject" class="wiki-page">UdpSocket</a>)</li>
		<li>err, the error message</li>
	</ul>