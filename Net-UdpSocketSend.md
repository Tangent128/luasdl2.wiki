
<h1 >UdpSocket:send<a href="#Net-UdpSocketSend_UdpSocketsend" class="wiki-anchor">&para;</a></h1>


	<p>Send some data using a channel.</p>


<h2 >Method<a href="#Net-UdpSocketSend_Method" class="wiki-anchor">&para;</a></h2>


<h3 >SYNOPSIS<a href="#Net-UdpSocketSend_SYNOPSIS" class="wiki-anchor">&para;</a></h3>


<pre><code class="Lua syntaxhl"><span class="CodeRay">n, err = <span class="keyword">function</span> UdpSocket:<span class="function">send</span>(data, channel)
</span></code></pre>

<h3 >ARGUMENTS<a href="#Net-UdpSocketSend_ARGUMENTS" class="wiki-anchor">&para;</a></h3>


	<ul>
	<li>data, the data to send</li>
		<li>channel, the channel number</li>
	</ul>


<h3 >RETURNS<a href="#Net-UdpSocketSend_RETURNS" class="wiki-anchor">&para;</a></h3>


	<ul>
	<li>n, the number of destinations sent or nil on failure</li>
		<li>err, the error message</li>
	</ul>


<h1 >UdpSocket:send<a href="#Net-UdpSocketSend_UdpSocketsend-2" class="wiki-anchor">&para;</a></h1>


	<p>Send some data using an address.</p>


<h2 >Method<a href="#Net-UdpSocketSend_Method-2" class="wiki-anchor">&para;</a></h2>


<h3 >SYNOPSIS<a href="#Net-UdpSocketSend_SYNOPSIS-2" class="wiki-anchor">&para;</a></h3>


<pre><code class="Lua syntaxhl"><span class="CodeRay">n, err = <span class="keyword">function</span> UdpSocket:<span class="function">send</span>(data, address)
</span></code></pre>

<h3 >ARGUMENTS<a href="#Net-UdpSocketSend_ARGUMENTS-2" class="wiki-anchor">&para;</a></h3>


	<ul>
	<li>data, the data to send</li>
		<li>address, the address (see <a href="Net-IpAddress" class="wiki-page">IpAddress</a>)</li>
	</ul>


<h3 >RETURNS<a href="#Net-UdpSocketSend_RETURNS-2" class="wiki-anchor">&para;</a></h3>


	<ul>
	<li>n, the number of destinations sent or nil on failure</li>
		<li>err, the error message</li>
	</ul>