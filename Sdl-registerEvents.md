
<h1 >SDL.registerEvents</h1>


<p>Use this function to allocate a set of user-defined events, and return the beginning event number for that set of events.</p>


<h2 >Function</h2>


<h3 >SYNOPSIS</h3>


<pre><code class="Lua syntaxhl"><span class="CodeRay"><span class="keyword">function</span> SDL.<span class="function">registerEvents</span>(num)
</span></code></pre>

<h3 >ARGUMENTS</h3>


<ul>
<li>num, the number of events to allocate</li>
</ul>


<h3 >RETURNS</h3>


<ul>
<li>the beginning event number on success or nil</li>
<li>the error message</li>
</ul>