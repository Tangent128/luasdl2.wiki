
<h1 >UdpSocket:bind<a href="#Net-UdpSocketBind_UdpSocketbind" class="wiki-anchor">&para;</a></h1>


	<p>Bind the socket to an address.</p>


<h2 >Method<a href="#Net-UdpSocketBind_Method" class="wiki-anchor">&para;</a></h2>


<h3 >SYNOPSIS<a href="#Net-UdpSocketBind_SYNOPSIS" class="wiki-anchor">&para;</a></h3>


<pre><code class="Lua syntaxhl"><span class="CodeRay">channel, err = <span class="keyword">function</span> UdpSocket:<span class="function">bind</span>(channel, address)
</span></code></pre>

<h3 >ARGUMENTS<a href="#Net-UdpSocketBind_ARGUMENTS" class="wiki-anchor">&para;</a></h3>


	<ul>
	<li>channel, the channel number</li>
		<li>address, the IP address (see <a href="Net-IpAddress" class="wiki-page">IpAddress</a>)</li>
	</ul>


<h3 >RETURNS<a href="#Net-UdpSocketBind_RETURNS" class="wiki-anchor">&para;</a></h3>


	<ul>
	<li>channel, the channel number bound or nil on failure</li>
		<li>err, the error message</li>
	</ul>