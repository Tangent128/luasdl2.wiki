
<h1 >SDL.getPowerInfo</h1>


<p>Get the current power state.</p>


<h2 >Function</h2>


<h3 >SYNOPSIS</h3>


<pre><code class="Lua syntaxhl"><span class="CodeRay">state, seconds, percentage = <span class="keyword">function</span> SDL.<span class="function">getPowerInfo</span>()
</span></code></pre>

<h3 >RETURNS</h3>


<ul>
<li>state, the current state (see <a href="Sdl-PowerState" class="wiki-page">SDL.powerState</a>)</li>
<li>seconds, the seconds left (if battery)</li>
<li>percentage, the percentage left (if battery)</li>
</ul>


<h3 >EXAMPLES</h3>


<pre><code class="Lua syntaxhl"><span class="CodeRay"><span class="keyword">local</span> <span class="local-variable">state</span>, <span class="local-variable">secs</span>, <span class="local-variable">pct</span> = SDL.getPowerInfo()

<span class="keyword">if</span> state == SDL.powerState.OnBattery <span class="keyword">then</span>
<span class="predefined">print</span>(<span class="string"><span class="delimiter">&quot;</span><span class="content">Running on battery</span><span class="delimiter">&quot;</span></span>)
<span class="predefined">print</span>(string.format(<span class="string"><span class="delimiter">&quot;</span><span class="content">%d seconds left</span><span class="delimiter">&quot;</span></span>, secs))
<span class="keyword">end</span>
</span></code></pre>