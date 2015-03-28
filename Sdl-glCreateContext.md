
<h1 >SDL.glCreateContext<a href="#Sdl-glCreateContext_SDLglCreateContext" class="wiki-anchor">&para;</a></h1>


	<p>Create a GL context.</p>


<h2 >Function<a href="#Sdl-glCreateContext_Function" class="wiki-anchor">&para;</a></h2>


<h3 >SYNOPSIS<a href="#Sdl-glCreateContext_SYNOPSIS" class="wiki-anchor">&para;</a></h3>


<pre><code class="Lua syntaxhl"><span class="CodeRay">ctx, err = <span class="keyword">function</span> SDL.<span class="function">glCreateContext</span>(win)
</span></code></pre>

<h3 >ARGUMENTS<a href="#Sdl-glCreateContext_ARGUMENTS" class="wiki-anchor">&para;</a></h3>


	<ul>
	<li>win, the window (see <a href="Sdl-WindowObject" class="wiki-page">Window</a>)</li>
	</ul>


<h3 >RETURNS<a href="#Sdl-glCreateContext_RETURNS" class="wiki-anchor">&para;</a></h3>


	<ul>
	<li>ctx, the context object or nil on failure (see <a href="Sdl-ContextObject" class="wiki-page">Context</a>)</li>
		<li>err, the error message</li>
	</ul>