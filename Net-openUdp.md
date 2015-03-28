
<h1 >net.openUdp</h1>


<p>Create a UDP object.</p>


<h2 >Function</h2>


<h3 >SYNOPSIS</h3>


<pre><code class="Lua syntaxhl"><span class="CodeRay">s, err = <span class="keyword">function</span> net.<span class="function">openUdp</span>(port)
</span></code></pre>

<h3 >ARGUMENTS</h3>


<ul>
<li>port, the port number</li>
</ul>


<h3 >RETURNS</h3>


<ul>
<li>s, the socket object or nil on failure (see <a href="Net-UdpSocketObject" class="wiki-page">UdpSocket</a>)</li>
<li>err, the error message</li>
</ul>