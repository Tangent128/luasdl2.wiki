
<h1 >Set:checkSockets<a href="#Net-SocketSetCheckSockets_SetcheckSockets" class="wiki-anchor">&para;</a></h1>


	<p>Wait for sockets to be ready.</p>


<h2 >Method<a href="#Net-SocketSetCheckSockets_Method" class="wiki-anchor">&para;</a></h2>


<h3 >SYNOPSIS<a href="#Net-SocketSetCheckSockets_SYNOPSIS" class="wiki-anchor">&para;</a></h3>


<pre><code class="Lua syntaxhl"><span class="CodeRay">n = <span class="keyword">function</span> Set:<span class="function">checkSockets</span>(timeout)
</span></code></pre>

<h3 >ARGUMENTS<a href="#Net-SocketSetCheckSockets_ARGUMENTS" class="wiki-anchor">&para;</a></h3>


	<ul>
	<li>timeout, the timeout (-1 for infinity)</li>
	</ul>


<h3 >RETURNS<a href="#Net-SocketSetCheckSockets_RETURNS" class="wiki-anchor">&para;</a></h3>


	<ul>
	<li>n, the number of sockets ready or 0 if none is available</li>
	</ul>