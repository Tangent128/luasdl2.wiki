
<h1 >TcpSocket:send<a href="#Net-TcpSocketSend_TcpSocketsend" class="wiki-anchor">&para;</a></h1>


	<p>Send some data.</p>


<h2 >Method<a href="#Net-TcpSocketSend_Method" class="wiki-anchor">&para;</a></h2>


<h3 >SYNOPSIS<a href="#Net-TcpSocketSend_SYNOPSIS" class="wiki-anchor">&para;</a></h3>


<pre><code class="Lua syntaxhl"><span class="CodeRay">sent, err = <span class="keyword">function</span> TcpSocket:<span class="function">send</span>(data)
</span></code></pre>

<h3 >ARGUMENTS<a href="#Net-TcpSocketSend_ARGUMENTS" class="wiki-anchor">&para;</a></h3>


	<ul>
	<li>data, the data to send</li>
	</ul>


<h3 >RETURNS<a href="#Net-TcpSocketSend_RETURNS" class="wiki-anchor">&para;</a></h3>


	<ul>
	<li>sent, the number of bytes sent or nil on failure</li>
		<li>err, the error message</li>
	</ul>