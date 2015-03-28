
<h1 >Set:checkSockets</h1>


<p>Wait for sockets to be ready.</p>


<h2 >Method</h2>


<h3 >SYNOPSIS</h3>


<pre><code class="Lua syntaxhl"><span class="CodeRay">n = <span class="keyword">function</span> Set:<span class="function">checkSockets</span>(timeout)
</span></code></pre>

<h3 >ARGUMENTS</h3>


<ul>
<li>timeout, the timeout (-1 for infinity)</li>
</ul>


<h3 >RETURNS</h3>


<ul>
<li>n, the number of sockets ready or 0 if none is available</li>
</ul>