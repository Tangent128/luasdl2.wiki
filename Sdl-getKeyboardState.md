
<h1 >SDL.getKeyboardState</h1>


<p>Get the keyboard state. This function returns a userdata with a specific __index metamethod which each time it is indexed with a valid <a href="Sdl-Key" class="wiki-page">SDL.key</a> it returns true if the key is currently pressed.</p>


<h2 >Function</h2>


<h3 >SYNOPSIS</h3>


<pre><code class="Lua syntaxhl"><span class="CodeRay">state = <span class="keyword">function</span> SDL.<span class="function">getKeyboardState</span>()
</span></code></pre>

<h3 >RETURNS</h3>


<ul>
<li>state, the special userdata</li>
</ul>


<h3 >EXAMPLES</h3>


<pre><code class="Lua syntaxhl"><span class="CodeRay"><span class="keyword">local</span> <span class="local-variable">state</span> = SDL.getKeyboardState()

<span class="keyword">while</span> <span class="predefined-constant">true</span> <span class="keyword">do</span>
    SDL.pumpEvents()
<span class="keyword">if</span> state[SDL.key.Return] <span class="keyword">then</span>
<span class="predefined">print</span>(<span class="string"><span class="delimiter">&quot;</span><span class="content">Return is pressed</span><span class="delimiter">&quot;</span></span>)
<span class="keyword">end</span>
<span class="keyword">end</span>
</span></code></pre>