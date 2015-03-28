
<h1 >Set:add<a href="#Net-SocketSetAdd_Setadd" class="wiki-anchor">&para;</a></h1>


	<p>Add a socket to the set.</p>


	<p><ins>Note</ins>: This function will reference the socket in the registry and will not be garbage collected if the owner of the socket delete it. The reference will be removed when the set is destroyed or when the user remove the reference using <a href="Net-SocketSetDel" class="wiki-page">Set:del</a>.</p>


<h2 >Method<a href="#Net-SocketSetAdd_Method" class="wiki-anchor">&para;</a></h2>


<h3 >SYNOPSIS<a href="#Net-SocketSetAdd_SYNOPSIS" class="wiki-anchor">&para;</a></h3>


<pre><code class="Lua syntaxhl"><span class="CodeRay">length, err = <span class="keyword">function</span> Set:<span class="function">add</span>(s)
</span></code></pre>

<h3 >ARGUMENTS<a href="#Net-SocketSetAdd_ARGUMENTS" class="wiki-anchor">&para;</a></h3>


	<ul>
	<li>s, the socket to add (see <a href="Net-UdpSocketObject" class="wiki-page">UdpSocket</a> or <a href="Net-TcpSocketObject" class="wiki-page">TcpSocket</a>)</li>
	</ul>


<h3 >RETURNS<a href="#Net-SocketSetAdd_RETURNS" class="wiki-anchor">&para;</a></h3>


	<ul>
	<li>length, the number of sockets in the set</li>
		<li>err, the error message</li>
	</ul>