
<h1 >Channel:supply</h1>


<p>Works like <a href="Sdl-ChannelPush" class="wiki-page">Channel:push</a> except that waits indefinitely until a thread get the value.</p>


<h2 >Method</h2>


<h3 >SYNOPSIS</h3>


<pre><code class="Lua syntaxhl"><span class="CodeRay">ret, err = <span class="keyword">function</span> Channel:<span class="function">supply</span>(value)
</span></code></pre>

<h3 >ARGUMENTS</h3>


<ul>
<li>value, the value</li>
</ul>


<h3 >RETURNS</h3>


<ul>
<li>ret, true on success or nil on failure</li>
<li>err, the error message</li>
</ul>