
<h1 >Set:del<a href="#Net-SocketSetDel_Setdel" class="wiki-anchor">&para;</a></h1>


	<p>Remove a socket from the set. The set will not own the socket anymore.</p>


<h2 >Method<a href="#Net-SocketSetDel_Method" class="wiki-anchor">&para;</a></h2>


<h3 >SYNOPSIS<a href="#Net-SocketSetDel_SYNOPSIS" class="wiki-anchor">&para;</a></h3>


<pre><code class="Lua syntaxhl"><span class="CodeRay">length, err = <span class="keyword">function</span> Set:<span class="function">del</span>(s)
</span></code></pre>

<h3 >ARGUMENTS<a href="#Net-SocketSetDel_ARGUMENTS" class="wiki-anchor">&para;</a></h3>


	<ul>
	<li>s, the socket to add (see <a href="Net-UdpSocketObject" class="wiki-page">UdpSocket</a> or <a href="Net-TcpSocketObject" class="wiki-page">TcpSocket</a>)</li>
	</ul>


<h3 >RETURNS<a href="#Net-SocketSetDel_RETURNS" class="wiki-anchor">&para;</a></h3>


	<ul>
	<li>length, the length of the socket set or nil on failure</li>
		<li>err, the error message</li>
	</ul>