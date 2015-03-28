
<h1 >SDL.createRGBSurface</h1>


<p>Create a surface</p>


<h2 >Function</h2>


<h3 >SYNOPSIS</h3>


<pre><code class="Lua syntaxhl"><span class="CodeRay">surface, err = <span class="keyword">function</span> SDL.<span class="function">createRGBSurface</span>(width, height, depth, rmask, gmask, bmask, amask)
</span></code></pre>

<h3 >ARGUMENTS</h3>


<ul>
<li>width, the width</li>
<li>height, the height</li>
<li>depth, (optional) the depth</li>
<li>rmask, (optional) the red mask</li>
<li>gmask, (optional) the green mask</li>
<li>bmask, (optional) the blue mask</li>
<li>amask, (optional) the alpha mask</li>
</ul>


<h3 >RETURNS</h3>


<ul>
<li>surface, the surface or nil on failure (see <a href="Sdl-SurfaceObject" class="wiki-page">Surface</a>)</li>
<li>err, the error message</li>
</ul>


<h3 >EXAMPLE</h3>


<pre><code class="Lua syntaxhl"><span class="CodeRay"><span class="keyword">local</span> <span class="local-variable">s</span>, <span class="local-variable">err</span> = SDL.createRGBSurface(<span class="integer">100</span>, <span class="integer">100</span>, <span class="integer">32</span>)
</span></code></pre>