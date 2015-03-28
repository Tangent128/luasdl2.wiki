
<h1 >SDL.filterEvents<a href="#Sdl-filterEvents_SDLfilterEvents" class="wiki-anchor">&para;</a></h1>


	<p>Filter all events in the queue.</p>


<h2 >Function<a href="#Sdl-filterEvents_Function" class="wiki-anchor">&para;</a></h2>


<h3 >SYNOPSIS<a href="#Sdl-filterEvents_SYNOPSIS" class="wiki-anchor">&para;</a></h3>


<pre><code class="Lua syntaxhl"><span class="CodeRay"><span class="keyword">function</span> SDL.<span class="function">filterEvents</span>(fn)
</span></code></pre>

<h3 >ARGUMENTS<a href="#Sdl-filterEvents_ARGUMENTS" class="wiki-anchor">&para;</a></h3>


	<ul>
	<li>fn, the filter function</li>
	</ul>


<h3 >REMARKS<a href="#Sdl-filterEvents_REMARKS" class="wiki-anchor">&para;</a></h3>


	<p>The function must have the following signature:</p>


<pre><code class="Lua syntaxhl"><span class="CodeRay">keep = <span class="keyword">function</span> (event)
</span></code></pre>

	<p>Where arguments are:</p>


	<ul>
	<li>event, the event (see <a href="Sdl-EventTable" class="wiki-page">Event</a>)</li>
	</ul>


	<p>And return values are:</p>


	<ul>
	<li>keep, true to keep in the queue</li>
	</ul>