
<h1 >SDL.createRenderer</h1>


<p>Create a renderer.</p>


<h2 >Function</h2>


<h3 >SYNOPSIS</h3>


<pre><code class="Lua syntaxhl"><span class="CodeRay">rdr, err = <span class="keyword">function</span> SDL.<span class="function">createRenderer</span>(win, index, flags)
</span></code></pre>

<h3 >ARGUMENTS</h3>


<ul>
<li>win, the window (see <a href="Sdl-WindowObject" class="wiki-page">Window</a>)</li>
<li>index, the index</li>
<li>flags, the flags (see <a href="Sdl-RendererFlags" class="wiki-page">SDL.rendererFlags</a>)</li>
</ul>


<h3 >RETURNS</h3>


<ul>
<li>rdr, the renderer or nil on failure (see <a href="Sdl-RendererObject" class="wiki-page">Renderer</a>)</li>
<li>err, the error message</li>
</ul>