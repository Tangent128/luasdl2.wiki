
<h1 >SDL.createWindow</h1>


<p>Use this function to create a window with the specified position, dimensions, and flags.</p>


<h2 >Function</h2>


<h3 >SYNOPSIS</h3>


<pre><code class="Lua syntaxhl"><span class="CodeRay">win, err = <span class="keyword">function</span> SDL.<span class="function">createWindow</span>(args)
</span></code></pre>

<h3 >ARGUMENTS</h3>


<ul>
<li>args, a table with arguments see below</li>
</ul>


<h3 >RETURNS</h3>


<ul>
<li>win, a <a href="Sdl-WindowObject" class="wiki-page">Window</a> object or nil</li>
<li>err, the error message</li>
</ul>


<h3 >REMARKS</h3>


<p>The table args may have the following fields:</p>


<ul>
<li>title, optional, the title as a string</li>
<li>width, optional, the width</li>
<li>height, optional, the height</li>
<li>x, optional, the x coordinate. Default: undefined</li>
<li>y, optional, the y coordinate. Default: undefined</li>
<li>flags, optional, a table as enumeration (see <a href="Sdl-WindowFlags" class="wiki-page">SDL.window</a>)</li>
</ul>


<h3 >EXAMPLES</h3>


<pre><code class="Lua syntaxhl"><span class="CodeRay"><span class="keyword">local</span> <span class="local-variable">win</span>, <span class="local-variable">err</span> = SDL.createWindow <span class="map"><span class="delimiter">{</span>
<span class="key">title</span>  = <span class="string"><span class="delimiter">&quot;</span><span class="content">My super game v0.1</span><span class="delimiter">&quot;</span></span>,
<span class="key">width</span>  = <span class="integer">600</span>,
<span class="key">height</span> = <span class="integer">320</span>,
<span class="key">flags</span>  = <span class="map"><span class="inline-delimiter">{</span> SDL.window.Fullscreen <span class="inline-delimiter">}</span></span>
<span class="delimiter">}</span></span>

<span class="keyword">if</span> <span class="keyword">not</span> win <span class="keyword">then</span>
<span class="predefined">error</span>(err)
<span class="keyword">end</span>
</span></code></pre>