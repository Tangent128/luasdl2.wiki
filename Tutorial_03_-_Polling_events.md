
<h1 >Tutorial 03 - Polling events<a href="#Tutorial_03_-_Polling_events_Tutorial-03-Polling-events" class="wiki-anchor">&para;</a></h1>


	<p>There are many ways to poll input events. You can use blocking functions like <a href="Sdl-waitEvent" class="wiki-page">SDL.waitEvent</a> or non blocking functions like <a href="Sdl-pollEvent" class="wiki-page">SDL.pollEvent</a>. The first one will blocks indefinitely until an event comes while the second iterate over all ready events.</p>


	<p>Except if you really need synchronous scenarios, one should use <a href="Sdl-pollEvent" class="wiki-page">SDL.pollEvent</a>.</p>


<h2 >Reading events<a href="#Tutorial_03_-_Polling_events_Reading-events" class="wiki-anchor">&para;</a></h2>


	<p>To read events, just calls <a href="Sdl-pollEvent" class="wiki-page">SDL.pollEvent</a> in a for loop. It returns a table with the information about the event. See <a href="Sdl-EventTable" class="wiki-page">Event</a> for more information about the events.</p>


<pre><code class="Lua syntaxhl"><span class="CodeRay"><span class="keyword">while</span> running <span class="keyword">do</span>
        <span class="comment">--</span>
        <span class="comment">-- Iterate over all events, this function does not block.</span>
        <span class="comment">--</span>
        <span class="keyword">for</span> e <span class="keyword">in</span> SDL.pollEvent() <span class="keyword">do</span>
                <span class="keyword">if</span> e.<span class="predefined">type</span> == SDL.event.Quit <span class="keyword">then</span>
                        running = <span class="predefined-constant">false</span>
                <span class="keyword">elseif</span> e.<span class="predefined">type</span> == SDL.event.KeyDown <span class="keyword">then</span>
                        <span class="predefined">print</span>(string.format(<span class="string"><span class="delimiter">&quot;</span><span class="content">key down: %d -&gt; %s</span><span class="delimiter">&quot;</span></span>, e.keysym.sym, SDL.getKeyName(e.keysym.sym)))
                <span class="keyword">elseif</span> e.<span class="predefined">type</span> == SDL.event.MouseWheel <span class="keyword">then</span>
                        <span class="predefined">print</span>(string.format(<span class="string"><span class="delimiter">&quot;</span><span class="content">mouse wheel: %d, x=%d, y=%d</span><span class="delimiter">&quot;</span></span>, e.which, e.x, e.y))
                <span class="keyword">elseif</span> e.<span class="predefined">type</span> == SDL.event.MouseButtonDown <span class="keyword">then</span>
                        <span class="predefined">print</span>(string.format(<span class="string"><span class="delimiter">&quot;</span><span class="content">mouse button down: %d, x=%d, y=%d</span><span class="delimiter">&quot;</span></span>, e.button, e.x, e.y))
                <span class="keyword">elseif</span> e.<span class="predefined">type</span> == SDL.event.MouseMotion <span class="keyword">then</span>
                        <span class="predefined">print</span>(string.format(<span class="string"><span class="delimiter">&quot;</span><span class="content">mouse motion: x=%d, y=%d</span><span class="delimiter">&quot;</span></span>, e.x, e.y))
                <span class="keyword">end</span>
        <span class="keyword">end</span>
<span class="keyword">end</span>
</span></code></pre>

	<p>In that example, we check the type of event and then we used the fields available for the more common events.</p>


<h2 >Full example<a href="#Tutorial_03_-_Polling_events_Full-example" class="wiki-anchor">&para;</a></h2>


	<p>Download <a href="03-events.tgz" class="attachment">03-events.tgz</a></p>