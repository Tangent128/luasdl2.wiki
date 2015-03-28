
<h1 >SDL.addTimer</h1>


<p>Add timer which will be at a specific interval.</p>


<p>You can pass optional parameters to the thread source except userdata and functions.</p>


<h2 >Function</h2>


<h3 >SYNOPSIS</h3>


<pre><code class="Lua syntaxhl"><span class="CodeRay">timer, err = <span class="keyword">function</span> SDL.<span class="function">addTimer</span>(interval, path)
</span></code></pre>

<h3 >ARGUMENTS</h3>


<ul>
<li>interval, the timer delay in milliseconds</li>
<li>path, the path to the file (must match <a href="Sdl-TimerCallback" class="wiki-page">TimerCallback</a>)</li>
</ul>


<h3 >RETURNS</h3>


<ul>
<li>a <a href="Sdl-TimerObject" class="wiki-page">Timer</a> object or nil</li>
<li>the error message</li>
</ul>


<h3 >EXAMPLES</h3>


<pre><code class="Lua syntaxhl"><span class="CodeRay"><span class="keyword">local</span> <span class="local-variable">t</span> = SDL.addTimer(<span class="integer">1000</span>, <span class="string"><span class="delimiter">&quot;</span><span class="content">check.lua</span><span class="delimiter">&quot;</span></span>)
</span></code></pre>

<h2 >Function</h2>


<h3 >SYNOPSIS</h3>


<pre><code class="Lua syntaxhl"><span class="CodeRay"><span class="keyword">function</span> SDL.<span class="function">addTimer</span>(interval, func)
</span></code></pre>

<h3 >ARGUMENTS</h3>


<ul>
<li>interval, the timer delay in milliseconds</li>
<li>func, the function to be called (must match <a href="Sdl-TimerCallback" class="wiki-page">TimerCallback</a>)</li>
</ul>


<h3 >RETURNS</h3>


<ul>
<li>a <a href="Sdl-TimerObject" class="wiki-page">Timer</a> object or nil</li>
<li>the error message</li>
</ul>


<h3 >EXAMPLES</h3>


<pre><code class="Lua syntaxhl"><span class="CodeRay"><span class="keyword">local</span> <span class="keyword">function</span> <span class="function">job</span>(interval)
<span class="keyword">while</span> <span class="predefined-constant">true</span> <span class="keyword">do</span>
<span class="predefined">print</span>(<span class="string"><span class="delimiter">&quot;</span><span class="content">...</span><span class="delimiter">&quot;</span></span>)
<span class="keyword">end</span>

<span class="keyword">return</span> interval
<span class="keyword">end</span>

<span class="keyword">local</span> <span class="local-variable">t</span> = SDL.addTimer(<span class="integer">1000</span>, job)
</span></code></pre>