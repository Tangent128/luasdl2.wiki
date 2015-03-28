
<h1 >net.resolveIp</h1>


<p>Resolve the host address from an <a href="Net-IpAddress" class="wiki-page">IpAddress</a>.</p>


<h2 >Function</h2>


<h3 >SYNOPSIS</h3>


<pre><code class="Lua syntaxhl"><span class="CodeRay">host, err = <span class="keyword">function</span> net.<span class="function">resolveIp</span>(address)
</span></code></pre>

<h3 >ARGUMENTS</h3>


<ul>
<li>address, the IP address (see <a href="Net-IpAddress" class="wiki-page">IpAddress</a>)</li>
</ul>


<h3 >RETURNS</h3>


<ul>
<li>host, the hostname or nil on failure</li>
<li>err, the error message</li>
</ul>