
<h1 >UdpSocket:recv<a href="#Net-UdpSocketRecv_UdpSocketrecv" class="wiki-anchor">&para;</a></h1>


	<p>Receive some data.</p>


<h2 >Method<a href="#Net-UdpSocketRecv_Method" class="wiki-anchor">&para;</a></h2>


<h3 >SYNOPSIS<a href="#Net-UdpSocketRecv_SYNOPSIS" class="wiki-anchor">&para;</a></h3>


<pre><code class="Lua syntaxhl"><span class="CodeRay">str, length, err = <span class="keyword">function</span> UdpSocket:<span class="function">recv</span>()
</span></code></pre>

<h3 >RETURNS<a href="#Net-UdpSocketRecv_RETURNS" class="wiki-anchor">&para;</a></h3>


	<ul>
	<li>str, the data or nil on failure</li>
		<li>length, the data length or nil on failure</li>
		<li>err, the error message</li>
	</ul>