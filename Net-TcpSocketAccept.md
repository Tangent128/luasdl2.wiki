
<h1 >TcpSocket:accept<a href="#Net-TcpSocketAccept_TcpSocketaccept" class="wiki-anchor">&para;</a></h1>


	<p>Accept a socket.</p>


<h2 >Method<a href="#Net-TcpSocketAccept_Method" class="wiki-anchor">&para;</a></h2>


<h3 >SYNOPSIS<a href="#Net-TcpSocketAccept_SYNOPSIS" class="wiki-anchor">&para;</a></h3>


<pre><code class="Lua syntaxhl"><span class="CodeRay">s, err = <span class="keyword">function</span> TcpSocket:<span class="function">accept</span>()
</span></code></pre>

<h3 >RETURNS<a href="#Net-TcpSocketAccept_RETURNS" class="wiki-anchor">&para;</a></h3>


	<ul>
	<li>s, the accept socket or nil on failure (see <a href="Net-TcpSocketObject" class="wiki-page">TcpSocket</a>)</li>
		<li>err, the error message</li>
	</ul>