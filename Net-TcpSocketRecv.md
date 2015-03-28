
<h1 >TcpSocket:recv</h1>


<p>Receive some data.</p>


<h2 >Method</h2>


<h3 >SYNOPSIS</h3>


<pre><code class="Lua syntaxhl"><span class="CodeRay">str, length, err = <span class="keyword">function</span> TcpSocket:<span class="function">recv</span>(count)
</span></code></pre>

<h3 >ARGUMENTS</h3>


<ul>
<li>count, how much to receive</li>
</ul>


<h3 >RETURNS</h3>


<ul>
<li>str, the data received or nil on failure</li>
<li>length, the data length or nil on failure</li>
<li>err, the error message</li>
</ul>