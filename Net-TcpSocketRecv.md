
<h1 >TcpSocket:recv<a href="#Net-TcpSocketRecv_TcpSocketrecv" class="wiki-anchor">&para;</a></h1>


	<p>Receive some data.</p>


<h2 >Method<a href="#Net-TcpSocketRecv_Method" class="wiki-anchor">&para;</a></h2>


<h3 >SYNOPSIS<a href="#Net-TcpSocketRecv_SYNOPSIS" class="wiki-anchor">&para;</a></h3>


<pre><code class="Lua syntaxhl"><span class="CodeRay">str, length, err = <span class="keyword">function</span> TcpSocket:<span class="function">recv</span>(count)
</span></code></pre>

<h3 >ARGUMENTS<a href="#Net-TcpSocketRecv_ARGUMENTS" class="wiki-anchor">&para;</a></h3>


	<ul>
	<li>count, how much to receive</li>
	</ul>


<h3 >RETURNS<a href="#Net-TcpSocketRecv_RETURNS" class="wiki-anchor">&para;</a></h3>


	<ul>
	<li>str, the data received or nil on failure</li>
		<li>length, the data length or nil on failure</li>
		<li>err, the error message</li>
	</ul>