
<h1 >SDL.loadBMP_RW</h1>


<p>Load a BMP file as a surface from a RWops.</p>


<h2 >Function</h2>


<h3 >SYNOPSIS</h3>


<pre><code class="Lua syntaxhl"><span class="CodeRay">surface, err = <span class="keyword">function</span> SDL.<span class="function">loadBMP_RW</span>(rw)
</span></code></pre>

<h3 >ARGUMENTS</h3>


<ul>
<li>rw, the RWops (see <a  class="wiki-page">RWops</a>)</li>
</ul>


<h3 >RETURNS</h3>


<ul>
<li>surface, the surface or nil on failure (see <a href="Sdl-SurfaceObject" class="wiki-page">Surface</a>)</li>
<li>err, the error message</li>
</ul>