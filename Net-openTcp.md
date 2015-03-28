
<h1 >net.openTcp</h1>


<p>Create a TCP object.</p>


<h2 >Function</h2>


<h3 >SYNOPSIS</h3>


<pre><code class="Lua syntaxhl"><span class="CodeRay">s, err = <span class="keyword">function</span> net.<span class="function">openTcp</span>(address)
</span></code></pre>

<h3 >ARGUMENTS</h3>


<ul>
<li>address, the IP address (see <a href="Net-IpAddress" class="wiki-page">IpAddress</a>)</li>
</ul>


<h3 >RETURNS</h3>


<ul>
<li>s, the socket object or nil on failure (see <a href="Net-TcpSocketObject" class="wiki-page">TcpSocket</a>)</li>
<li>err, the error message</li>
</ul>