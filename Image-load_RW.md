
<h1 >image.load_RW</h1>


<p>Load an image a surface from a RWops.</p>


<h2 >Function</h2>


<h3 >SYNOPSIS</h3>


<pre><code class="Lua syntaxhl"><span class="CodeRay">s, err = <span class="keyword">function</span> image.<span class="function">load</span>(rwops, name)
</span></code></pre>

<h3 >ARGUMENTS</h3>


<ul>
<li>rwops, the RWops (see <a  class="wiki-page">RWops</a>)</li>
<li>name, (optional) the type of file (PNG, JPG, etc.)</li>
</ul>


<h3 >RETURNS</h3>


<ul>
<li>s, the surface or nil on failure (see <a href="Sdl-SurfaceObject" class="wiki-page">Surface</a>)</li>
<li>err, the error message</li>
</ul>