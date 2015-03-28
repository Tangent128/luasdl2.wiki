
<h1 >TcpSocket:send</h1>


<p>Send some data.</p>


<h2 >Method</h2>


<h3 >SYNOPSIS</h3>


<pre><code class="Lua syntaxhl"><span class="CodeRay">sent, err = <span class="keyword">function</span> TcpSocket:<span class="function">send</span>(data)
</span></code></pre>

<h3 >ARGUMENTS</h3>


<ul>
<li>data, the data to send</li>
</ul>


<h3 >RETURNS</h3>


<ul>
<li>sent, the number of bytes sent or nil on failure</li>
<li>err, the error message</li>
</ul>