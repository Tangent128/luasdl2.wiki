
<h1 >SDL.wasInit</h1>


<p>Check which subsystems have been initialized.</p>


<h2 >Function</h2>


<h3 >SYNOPSIS</h3>


<pre><code class="Lua syntaxhl"><span class="CodeRay">modules, err = <span class="keyword">function</span> SDL.<span class="function">wasInit</span>(flags)
</span></code></pre>

<h3 >ARGUMENTS</h3>


<ul>
<li>flags, (optional) may be 0 to check all subsystems or <a href="Sdl-InitFlags" class="wiki-page">SDL.flags</a></li>
</ul>


<h3 >RETURNS</h3>


<ul>
<li>modules, an enumeration table of all subsytems loaded (see <a href="Sdl-InitFlags" class="wiki-page">SDL.flags</a>)</li>
<li>err, the error message</li>
</ul>


<h3 >EXAMPLE</h3>


<pre><code class="Lua syntaxhl"><span class="CodeRay"><span class="keyword">local</span> <span class="local-variable">modules</span> = SDL.wasInit()

<span class="keyword">if</span> <span class="keyword">not</span> modules[SDL.flags.Audio] <span class="keyword">then</span>
<span class="predefined">error</span>(<span class="string"><span class="delimiter">&quot;</span><span class="content">Need audio module</span><span class="delimiter">&quot;</span></span>)
<span class="keyword">end</span>
</span></code></pre>