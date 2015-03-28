
<h1 >SDL.glCreateContext</h1>


<p>Create a GL context.</p>


<h2 >Function</h2>


<h3 >SYNOPSIS</h3>


<pre><code class="Lua syntaxhl"><span class="CodeRay">ctx, err = <span class="keyword">function</span> SDL.<span class="function">glCreateContext</span>(win)
</span></code></pre>

<h3 >ARGUMENTS</h3>


<ul>
<li>win, the window (see <a href="Sdl-WindowObject" class="wiki-page">Window</a>)</li>
</ul>


<h3 >RETURNS</h3>


<ul>
<li>ctx, the context object or nil on failure (see <a href="Sdl-ContextObject" class="wiki-page">Context</a>)</li>
<li>err, the error message</li>
</ul>