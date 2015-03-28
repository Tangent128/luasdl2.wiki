
<h1 >TimerCallback</h1>


<p>This callback is used by the function <a  class="wiki-page">SDL.addTimer</a>. It can be a path to a file or a function. The function takes the interval and must return the next time interval.</p>


<h2 >Function</h2>


<h3 >SYNOPSIS</h3>


<pre><code class="Lua syntaxhl"><span class="CodeRay">interval = <span class="keyword">function</span> <span class="function">callback</span>(interval)
</span></code></pre>

<h3 >ARGUMENTS</h3>


<ul>
<li>interval, the interval</li>
</ul>


<h3 >RETURNS</h3>


<ul>
<li>interval, the next interval</li>
</ul>