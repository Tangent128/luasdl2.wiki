
<h1 >Window:getFlags</h1>


<p>Use this function to get the window flags.</p>


<h2 >Method</h2>


<h3 >SYNOPSIS</h3>


<pre><code class="Lua syntaxhl"><span class="CodeRay">flags = <span class="keyword">function</span> Window:<span class="function">getFlags</span>()
</span></code></pre>

<h3 >RETURNS</h3>


<ul>
<li>flags, the flags as an enumeration table (see <a href="Sdl-WindowFlags" class="wiki-page">SDL.window</a>)</li>
</ul>


<h3 >EXAMPLE</h3>


<pre><code class="Lua syntaxhl"><span class="CodeRay"><span class="comment">--</span>
<span class="comment">-- win is a previously created window</span>
<span class="comment">--</span>
<span class="keyword">local</span> <span class="local-variable">flags</span> = win:getFlags()

<span class="keyword">if</span> flags[SDL.window.Fullscreen] <span class="keyword">then</span>
<span class="predefined">print</span>(<span class="string"><span class="delimiter">&quot;</span><span class="content">Running in fullscreen</span><span class="delimiter">&quot;</span></span>)
<span class="keyword">end</span>
</span></code></pre>