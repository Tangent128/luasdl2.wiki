
<h1 >UdpSocket:bind</h1>


<p>Bind the socket to an address.</p>


<h2 >Method</h2>


<h3 >SYNOPSIS</h3>


<pre><code class="Lua syntaxhl"><span class="CodeRay">channel, err = <span class="keyword">function</span> UdpSocket:<span class="function">bind</span>(channel, address)
</span></code></pre>

<h3 >ARGUMENTS</h3>


<ul>
<li>channel, the channel number</li>
<li>address, the IP address (see <a href="Net-IpAddress" class="wiki-page">IpAddress</a>)</li>
</ul>


<h3 >RETURNS</h3>


<ul>
<li>channel, the channel number bound or nil on failure</li>
<li>err, the error message</li>
</ul>