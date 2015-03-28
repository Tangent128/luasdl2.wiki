
<h1 >SDL.getModState</h1>


<p>Get the keyboard modifiers. Returns a table with all modifiers enabled.</p>


<h2 >Function</h2>


<h3 >SYNOPSIS</h3>


<pre><code class="Lua syntaxhl"><span class="CodeRay">mod = <span class="keyword">function</span> SDL.<span class="function">getModState</span>()
</span></code></pre>

<h3 >RETURNS</h3>


<ul>
<li>mod, the modifiers (see <a href="Sdl-Keymod" class="wiki-page">SDL.keymod</a>)</li>
</ul>


<h3 >EXAMPLE</h3>


<pre><code class="Lua syntaxhl"><span class="CodeRay"><span class="keyword">local</span> <span class="local-variable">mod</span> = SDL.getModstate()

<span class="comment">-- Test for ctrl alt modifiers</span>
<span class="keyword">if</span> mod[SDL.keymod.LeftControl] <span class="keyword">and</span> mod[SDL.keymod.LeftAlt] <span class="keyword">then</span>
<span class="predefined">print</span>(<span class="string"><span class="delimiter">&quot;</span><span class="content">Almost ctrl-alt-del</span><span class="delimiter">&quot;</span></span>)
<span class="keyword">end</span>
</span></code></pre>