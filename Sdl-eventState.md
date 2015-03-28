
<h1 >SDL.eventState</h1>


<p>Use this function to set the state of processing events by type.</p>


<h2 >Function</h2>


<h3 >SYNOPSIS</h3>


<pre><code class="Lua syntaxhl"><span class="CodeRay"><span class="keyword">function</span> SDL.<span class="function">eventState</span>(<span class="predefined">type</span>, state)
</span></code></pre>

<h3 >ARGUMENTS</h3>


<ul>
<li>type, the type of event (see <a href="Sdl-EventType" class="wiki-page">SDL.event</a>)</li>
<li>state, true to enable or false to disable</li>
</ul>


<h3 >RETURNS</h3>


<ul>
<li>the old state as a boolean</li>
</ul>