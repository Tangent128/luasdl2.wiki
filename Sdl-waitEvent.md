
<h1 >SDL.waitEvent</h1>


<p>Wait for an event with an optional timeout.</p>


<h2 >Function</h2>


<h3 >SYNOPSIS</h3>


<pre><code class="Lua syntaxhl"><span class="CodeRay"><span class="keyword">function</span> SDL.<span class="function">waitEvent</span>([timeout])
</span></code></pre>

<h3 >ARGUMENTS</h3>


<ul>
<li>timeout, the maximal number of milliseconds to wait</li>
</ul>


<h3 >RETURNS</h3>


<ul>
<li>the event on success or nil (see <a href="Sdl-EventTable" class="wiki-page">Event</a>)</li>
<li>the error message</li>
</ul>


<h3 >EXAMPLES</h3>


<p><strong>Wait for an event with a timeout of 1 second.</strong></p>


<pre><code class="Lua syntaxhl"><span class="CodeRay"><span class="keyword">local</span> <span class="local-variable">e</span> = SDL.waitEvent(<span class="integer">1000</span>)
</span></code></pre>

<p><strong>Wait for an event indefinitely.</strong></p>


<pre><code class="Lua syntaxhl"><span class="CodeRay"><span class="keyword">local</span> <span class="local-variable">e</span> = SDL.waitEvent()
</span></code></pre>