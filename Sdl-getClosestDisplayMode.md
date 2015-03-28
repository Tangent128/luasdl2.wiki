
<h1 >SDL.getClosestDisplayMode</h1>


<p>Get the closest display mode.</p>


<h2 >Function</h2>


<h3 >SYNOPSIS</h3>


<pre><code class="Lua syntaxhl"><span class="CodeRay">mode, err = <span class="keyword">function</span> SDL.<span class="function">getClosestDisplayMode</span>(index, mode)
</span></code></pre>

<h3 >ARGUMENTS</h3>


<ul>
<li>index, the display index</li>
<li>mode, the requested mode (see <a href="Sdl-DisplayMode" class="wiki-page">DisplayMode</a>)</li>
</ul>


<h3 >RETURNS</h3>


<ul>
<li>mode, the closest mode or nil (see <a href="Sdl-DisplayMode" class="wiki-page">DisplayMode</a>)</li>
<li>err, the error message</li>
</ul>