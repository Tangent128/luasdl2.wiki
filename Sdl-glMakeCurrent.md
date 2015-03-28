
<h1 >SDL.glMakeCurrent</h1>


<p>Make the window and context current.</p>


<h2 >Function</h2>


<h3 >SYNOPSIS</h3>


<pre><code class="Lua syntaxhl"><span class="CodeRay">ret, err = <span class="keyword">function</span> SDL.<span class="function">glMakeCurrent</span>(win, ctx)
</span></code></pre>

<h3 >ARGUMENTS</h3>


<ul>
<li>win, the window (see <a href="Sdl-WindowObject" class="wiki-page">Window</a>)</li>
<li>ctx, the context (see <a href="Sdl-ContextObject" class="wiki-page">Context</a>)</li>
</ul>


<h3 >RETURNS</h3>


<ul>
<li>ret, true on success or nil on failure</li>
<li>err, the error message</li>
</ul>