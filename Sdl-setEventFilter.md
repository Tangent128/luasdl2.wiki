
<h1 >SDL.setEventFilter</h1>


<p>Add an event filter, it is called before an event is added to the queue.</p>


<h2 >Function</h2>


<h3 >SYNOPSIS</h3>


<pre><code class="Lua syntaxhl"><span class="CodeRay">filter = <span class="keyword">function</span> SDL.<span class="function">setEventFilter</span>(fn)
</span></code></pre>

<h3 >ARGUMENTS</h3>


<ul>
<li>fn, the filter function</li>
</ul>


<h3 >RETURNS</h3>


<ul>
<li>filter, the filter object (see <a href="Sdl-FilterObject" class="wiki-page">Filter</a>)</li>
</ul>


<h3 >REMARKS</h3>


<p>The function must have the following signature:</p>


<pre><code class="Lua syntaxhl"><span class="CodeRay">status = <span class="keyword">function</span> (event)
</span></code></pre>

<p>Where arguments are:</p>


<ul>
<li>event, the event (see <a href="Sdl-EventTable" class="wiki-page">Event</a>)</li>
</ul>


<p>And return values are:</p>


<ul>
<li>status, true to add in the queue</li>
</ul>