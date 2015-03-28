
<h1 >UdpSocket:getPeerAddress<a href="#Net-UdpSocketGetPeerAddress_UdpSocketgetPeerAddress" class="wiki-anchor">&para;</a></h1>


	<p>Get the peer address.</p>


<h2 >Method<a href="#Net-UdpSocketGetPeerAddress_Method" class="wiki-anchor">&para;</a></h2>


<h3 >SYNOPSIS<a href="#Net-UdpSocketGetPeerAddress_SYNOPSIS" class="wiki-anchor">&para;</a></h3>


<pre><code class="Lua syntaxhl"><span class="CodeRay">address, err = <span class="keyword">function</span> UdpSocket:<span class="function">getPeerAddress</span>()
</span></code></pre>

<h3 >RETURNS<a href="#Net-UdpSocketGetPeerAddress_RETURNS" class="wiki-anchor">&para;</a></h3>


	<ul>
	<li>address, the address or nil on failure</li>
		<li>err, the error message</li>
	</ul>