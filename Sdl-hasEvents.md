
<h1 >SDL.hasEvents<a href="#Sdl-hasEvents_SDLhasEvents" class="wiki-anchor">&para;</a></h1>


	<p>Use this function to check for the existence of a range of event types in the event queue.</p>


<h2 >Function<a href="#Sdl-hasEvents_Function" class="wiki-anchor">&para;</a></h2>


<h3 >SYNOPSIS<a href="#Sdl-hasEvents_SYNOPSIS" class="wiki-anchor">&para;</a></h3>


<pre><code class="Lua syntaxhl"><span class="CodeRay"><span class="keyword">function</span> SDL.<span class="function">hasEvents</span>(min, max)
</span></code></pre>

<h3 >ARGUMENTS<a href="#Sdl-hasEvents_ARGUMENTS" class="wiki-anchor">&para;</a></h3>


	<ul>
	<li>min, the minimum event (see <a href="Sdl-EventType" class="wiki-page">SDL.event</a>)</li>
		<li>max, the minimum event (see <a href="Sdl-EventType" class="wiki-page">SDL.event</a>)</li>
	</ul>


<h3 >RETURNS<a href="#Sdl-hasEvents_RETURNS" class="wiki-anchor">&para;</a></h3>


	<ul>
	<li>true if queue has matched events</li>
	</ul>