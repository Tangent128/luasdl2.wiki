
<h1 >Window:setFullscreen</h1>


<p>Use this function to set a window's fullscreen state.</p>


<h2 >Method</h2>


<h3 >SYNOPSIS</h3>


<pre><code class="Lua syntaxhl"><span class="CodeRay">ret, err = <span class="keyword">function</span> Window:<span class="function">setFullscreen</span>(flags)
</span></code></pre>

<h3 >ARGUMENTS</h3>


<ul>
<li>flags, Fullscreen or Desktop (see <a href="Sdl-WindowFlags" class="wiki-page">SDL.window</a>)</li>
</ul>


<h3 >RETURNS</h3>


<ul>
<li>ret, true on success or nil</li>
<li>err, the error message</li>
</ul>


<h3 >EXAMPLES</h3>


<pre><code class="Lua syntaxhl"><span class="CodeRay"><span class="comment">--</span>
<span class="comment">-- win was previously created</span>
<span class="comment">--</span>
win:setFullscreen(SDL.window.Fullscreen)
</span></code></pre>