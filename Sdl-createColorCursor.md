
<h1 >SDL.createColorCursor</h1>


<p>Create a cursor.</p>


<h2 >Function</h2>


<h3 >SYNOPSIS</h3>


<pre><code class="Lua syntaxhl"><span class="CodeRay">cursor, err = <span class="keyword">function</span> SDL.<span class="function">createColorCursor</span>(s, hotx, hoty)
</span></code></pre>

<h3 >ARGUMENTS</h3>


<ul>
<li>s, the surface (see <a href="Sdl-SurfaceObject" class="wiki-page">Surface</a>)</li>
<li>hotx, the x position of the cursor hot spot</li>
<li>hoty, the y position of the cursor hot spot</li>
</ul>


<h3 >RETURNS</h3>


<ul>
<li>cursor, the cursor object or nil on failure</li>
<li>err, the error message</li>
</ul>