
<h1 >net.resolveHost</h1>


<p>Resolve an hostname.</p>


<h2 >Function</h2>


<h3 >SYNOPSIS</h3>


<pre><code class="Lua syntaxhl"><span class="CodeRay">address, err = <span class="keyword">function</span> net.<span class="function">resolveHost</span>(host, port)
</span></code></pre>

<h3 >ARGUMENTS</h3>


<ul>
<li>host, the hostname or nil for all interfaces (server use)</li>
<li>port, the port number</li>
</ul>


<h3 >RETURNS</h3>


<ul>
<li>address, the address or nil on failure (see <a href="Net-IpAddress" class="wiki-page">IpAddress</a>)</li>
<li>err, the error message</li>
</ul>