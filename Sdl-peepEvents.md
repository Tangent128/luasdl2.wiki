
<h1 >SDL.peepEvents<a href="#Sdl-peepEvents_SDLpeepEvents" class="wiki-anchor">&para;</a></h1>


	<p>Use this function to check the event queue for messages and optionally return them.</p>


<h2 >Function<a href="#Sdl-peepEvents_Function" class="wiki-anchor">&para;</a></h2>


<h3 >SYNOPSIS<a href="#Sdl-peepEvents_SYNOPSIS" class="wiki-anchor">&para;</a></h3>


<pre><code class="Lua syntaxhl"><span class="CodeRay"><span class="keyword">function</span> SDL.<span class="function">peepEvents</span>(count, action [, min [, max]])
</span></code></pre>

<h3 >ARGUMENTS<a href="#Sdl-peepEvents_ARGUMENTS" class="wiki-anchor">&para;</a></h3>


	<ul>
	<li>count, how many events to check</li>
		<li>action, the action to execute (see <a href="Sdl-EventAction" class="wiki-page">SDL.eventAction</a>)</li>
		<li>min, optional, the minimum event (see <a href="Sdl-EventType" class="wiki-page">SDL.event</a>)</li>
		<li>max, optional, the minimum event (see <a href="Sdl-EventType" class="wiki-page">SDL.event</a>)</li>
	</ul>


<h3 >RETURNS<a href="#Sdl-peepEvents_RETURNS" class="wiki-anchor">&para;</a></h3>


	<ul>
	<li>a sequence table with all matched events</li>
	</ul>


<h3 >EXAMPLES<a href="#Sdl-peepEvents_EXAMPLES" class="wiki-anchor">&para;</a></h3>


<pre><code class="Lua syntaxhl"><span class="CodeRay"><span class="comment">--</span>
<span class="comment">-- This will get all events without removing it from the queue only if they</span>
<span class="comment">-- match the mouse events.</span>
<span class="comment">--</span>

<span class="keyword">local</span> <span class="local-variable">events</span> = SDL.peepEvents(<span class="integer">16</span>, SDL.eventAction.Peek, SDL.event.MouseMotion, SDL.event.MouseWheel)

<span class="keyword">for</span> _, e <span class="keyword">in</span> <span class="predefined">ipairs</span>(events) <span class="keyword">do</span>
    <span class="predefined">print</span>(<span class="predefined">tostring</span>(e.<span class="predefined">type</span>))
<span class="keyword">end</span>
</span></code></pre>