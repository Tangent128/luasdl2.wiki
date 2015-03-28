
<h1 >Tutorial 07 - Bouncing logo<a href="#Tutorial_07_-_Bouncing_logo_Tutorial-07-Bouncing-logo" class="wiki-anchor">&para;</a></h1>


	<ul class="toc right"><li><a href="#Tutorial_07_-_Bouncing_logo_Tutorial-07-Bouncing-logo">Tutorial 07 - Bouncing logo</a><ul><li><a href="#Tutorial_07_-_Bouncing_logo_Preparing-variables">Preparing variables</a></li><li><a href="#Tutorial_07_-_Bouncing_logo_Getting-the-logo-size">Getting the logo size</a></li><li><a href="#Tutorial_07_-_Bouncing_logo_Main-loop">Main loop</a></li><li><a href="#Tutorial_07_-_Bouncing_logo_Expected-output">Expected output</a></li><li><a href="#Tutorial_07_-_Bouncing_logo_Full-example">Full example</a></li></ul></li></ul>


	<p>The final tutorial expects you to have ran the previous tutorials. In this example, we will just bounce the Lua-SDL2 logo to the window borders.</p>


<h2 >Preparing variables<a href="#Tutorial_07_-_Bouncing_logo_Preparing-variables" class="wiki-anchor">&para;</a></h2>


<pre><code class="Lua syntaxhl"><span class="CodeRay"><span class="keyword">local</span> <span class="local-variable">running</span>   = <span class="predefined-constant">true</span>
<span class="keyword">local</span> <span class="local-variable">graphics</span>  = <span class="map"><span class="delimiter">{</span> <span class="delimiter">}</span></span>
<span class="keyword">local</span> <span class="local-variable">pos</span>       = <span class="map"><span class="delimiter">{</span> <span class="delimiter">}</span></span>
<span class="keyword">local</span> <span class="local-variable">dir</span>       = <span class="map"><span class="delimiter">{</span> <span class="integer">1</span>, <span class="integer">1</span> <span class="delimiter">}</span></span>
<span class="keyword">local</span> <span class="local-variable">width</span>     = <span class="integer">640</span>
<span class="keyword">local</span> <span class="local-variable">height</span>    = <span class="integer">480</span>
</span></code></pre>

	<ul>
	<li>The width, height will be the window size and used to compute the borders boundary,</li>
		<li>The pos table will be used to determine the Lua-SDL2 logo position,</li>
		<li>The dir table is the increase position factor</li>
	</ul>


<h2 >Getting the logo size<a href="#Tutorial_07_-_Bouncing_logo_Getting-the-logo-size" class="wiki-anchor">&para;</a></h2>


	<p>Now we need to query the logo size to determine the initial position</p>


<pre><code class="Lua syntaxhl"><span class="CodeRay"><span class="keyword">local</span> <span class="local-variable">img</span>, <span class="local-variable">ret</span> = image.<span class="predefined">load</span>(<span class="string"><span class="delimiter">&quot;</span><span class="content">Lua-SDL2.png</span><span class="delimiter">&quot;</span></span>)
<span class="keyword">if</span> <span class="keyword">not</span> img <span class="keyword">then</span>
    <span class="predefined">error</span>(err)
<span class="keyword">end</span>

<span class="keyword">local</span> <span class="local-variable">logo</span>, <span class="local-variable">err</span> = rdr:createTextureFromSurface(img)
<span class="keyword">if</span> <span class="keyword">not</span> logo <span class="keyword">then</span>
    <span class="predefined">error</span>(err)
<span class="keyword">end</span>

<span class="comment">-- Store in global graphics</span>
graphics.win    = win
graphics.rdr    = rdr
graphics.logo   = logo

<span class="comment">-- Get the size of the logo</span>
<span class="keyword">local</span> <span class="local-variable">f</span>, <span class="local-variable">a</span>, <span class="local-variable">w</span>, <span class="local-variable">h</span> = logo:query()

pos.x = width / <span class="integer">2</span> - w / <span class="integer">2</span>
pos.y = height / <span class="integer">2</span> - h / <span class="integer">2</span>
pos.w = <span class="integer">256</span>
pos.h = <span class="integer">256</span>

</span></code></pre>

<h2 >Main loop<a href="#Tutorial_07_-_Bouncing_logo_Main-loop" class="wiki-anchor">&para;</a></h2>


	<p>In the main loop, we just increase the position and test if it goes to a border boundary, in that case we toggle the direction factor.</p>


<pre><code class="Lua syntaxhl"><span class="CodeRay"><span class="keyword">while</span> running <span class="keyword">do</span>
        <span class="keyword">for</span> e <span class="keyword">in</span> SDL.pollEvent() <span class="keyword">do</span>
                <span class="keyword">if</span> e.<span class="predefined">type</span> == SDL.event.Quit <span class="keyword">then</span>
                        running = <span class="predefined-constant">false</span>
                <span class="keyword">end</span>
        <span class="keyword">end</span>

        graphics.rdr:clear()
        graphics.rdr:copy(graphics.logo, <span class="predefined-constant">nil</span>, pos)
        graphics.rdr:present()

        pos.x = pos.x + dir[<span class="integer">1</span>]
        pos.y = pos.y + dir[<span class="integer">2</span>]

        <span class="keyword">if</span> dir[<span class="integer">1</span>] &gt; <span class="integer">0</span> <span class="keyword">and</span> pos.x &gt; width - <span class="integer">256</span> <span class="keyword">then</span>
                dir[<span class="integer">1</span>] = <span class="integer">-1</span>
        <span class="keyword">elseif</span> dir[<span class="integer">1</span>] &lt; <span class="integer">0</span> <span class="keyword">and</span> pos.x &lt;= <span class="integer">0</span> <span class="keyword">then</span>
                dir[<span class="integer">1</span>] = <span class="integer">1</span>
        <span class="keyword">end</span>

        <span class="keyword">if</span> dir[<span class="integer">2</span>] &gt; <span class="integer">0</span> <span class="keyword">and</span> pos.y &gt; height - <span class="integer">256</span> <span class="keyword">then</span>
                dir[<span class="integer">2</span>] = <span class="integer">-1</span>
        <span class="keyword">elseif</span> dir[<span class="integer">2</span>] &lt; <span class="integer">0</span> <span class="keyword">and</span> pos.y &lt;= <span class="integer">0</span> <span class="keyword">then</span>
                dir[<span class="integer">2</span>] = <span class="integer">1</span>
        <span class="keyword">end</span>

        SDL.delay(<span class="integer">20</span>)
<span class="keyword">end</span>
</span></code></pre>

<h2 >Expected output<a href="#Tutorial_07_-_Bouncing_logo_Expected-output" class="wiki-anchor">&para;</a></h2>


	<p><img src="screenshot-07.png" alt="" /></p>


<h2 >Full example<a href="#Tutorial_07_-_Bouncing_logo_Full-example" class="wiki-anchor">&para;</a></h2>


	<p>Download <a href="07-bouncing.tgz" class="attachment">07-bouncing.tgz</a></p>