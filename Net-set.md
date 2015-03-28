
<h1 >net.set</h1>


<p>Create a new socket set.</p>


<h2 >Function</h2>


<h3 >SYNOPSIS</h3>


<pre><code class="Lua syntaxhl"><span class="CodeRay">set, err = <span class="keyword">function</span> net.<span class="function">set</span>(max)
</span></code></pre>

<h3 >ARGUMENTS</h3>


<ul>
<li>max, the maximum number of sockets</li>
</ul>


<h3 >RETURNS</h3>


<ul>
<li>set, the socket set or nil on failure (see <a href="Net-SetObject" class="wiki-page">Set</a>)</li>
<li>err, the error message</li>
</ul>