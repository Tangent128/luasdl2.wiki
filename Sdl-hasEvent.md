
<h1 >SDL.hasEvent<a href="#Sdl-hasEvent_SDLhasEvent" class="wiki-anchor">&para;</a></h1>


	<p>Use this function to check for the existence of certain event types in the event queue.</p>


<h2 >Function<a href="#Sdl-hasEvent_Function" class="wiki-anchor">&para;</a></h2>


<h3 >SYNOPSIS<a href="#Sdl-hasEvent_SYNOPSIS" class="wiki-anchor">&para;</a></h3>


<pre><code class="Lua syntaxhl"><span class="CodeRay"><span class="keyword">function</span> SDL.<span class="function">hasEvent</span>(<span class="predefined">type</span>)
</span></code></pre>

<h3 >ARGUMENTS<a href="#Sdl-hasEvent_ARGUMENTS" class="wiki-anchor">&para;</a></h3>


	<ul>
	<li>type, the type of event (see <a href="Sdl-EventType" class="wiki-page">SDL.event</a>)</li>
	</ul>


<h3 >RETURNS<a href="#Sdl-hasEvent_RETURNS" class="wiki-anchor">&para;</a></h3>


	<ul>
	<li>true if queue has matched events</li>
	</ul>