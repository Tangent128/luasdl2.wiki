
<h1 >SDL.pollEvent</h1>


<p>Use this function to poll for currently pending events. This function is implemented as an iterator.</p>


<h2 >Function</h2>


<h3 >SYNOPSIS</h3>


<pre><code class="Lua syntaxhl"><span class="CodeRay"><span class="keyword">function</span> SDL.<span class="function">pollEvent</span>()
</span></code></pre>

<h3 >RETURNS</h3>


<ul>
<li>an iterator of event (see <a href="Sdl-EventTable" class="wiki-page">Event</a>)</li>
</ul>


<h3 >EXAMPLES</h3>


<pre><code class="Lua syntaxhl"><span class="CodeRay"><span class="comment">--</span>
<span class="comment">-- This is the recommended way of handling events</span>
<span class="comment">--</span>
<span class="keyword">local</span> <span class="local-variable">running</span> = <span class="predefined-constant">true</span>
<span class="keyword">while</span> running <span class="keyword">do</span>
<span class="keyword">for</span> e <span class="keyword">in</span> SDL.pollEvent() <span class="keyword">do</span>
<span class="keyword">if</span> e.<span class="predefined">type</span> == SDL.event.Quit <span class="keyword">then</span>
            running = <span class="predefined-constant">false</span>
<span class="keyword">end</span>
<span class="keyword">end</span>
<span class="keyword">end</span>
</span></code></pre>

<h3 >SEE ALSO</h3>


<p><a href="Sdl-waitEvent" class="wiki-page">SDL.waitEvent</a></p>