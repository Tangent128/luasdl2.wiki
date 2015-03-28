
<h1 >SDL.glMakeCurrent<a href="#Sdl-glMakeCurrent_SDLglMakeCurrent" class="wiki-anchor">&para;</a></h1>


	<p>Make the window and context current.</p>


<h2 >Function<a href="#Sdl-glMakeCurrent_Function" class="wiki-anchor">&para;</a></h2>


<h3 >SYNOPSIS<a href="#Sdl-glMakeCurrent_SYNOPSIS" class="wiki-anchor">&para;</a></h3>


<pre><code class="Lua syntaxhl"><span class="CodeRay">ret, err = <span class="keyword">function</span> SDL.<span class="function">glMakeCurrent</span>(win, ctx)
</span></code></pre>

<h3 >ARGUMENTS<a href="#Sdl-glMakeCurrent_ARGUMENTS" class="wiki-anchor">&para;</a></h3>


	<ul>
	<li>win, the window (see <a href="Sdl-WindowObject" class="wiki-page">Window</a>)</li>
		<li>ctx, the context (see <a href="Sdl-ContextObject" class="wiki-page">Context</a>)</li>
	</ul>


<h3 >RETURNS<a href="#Sdl-glMakeCurrent_RETURNS" class="wiki-anchor">&para;</a></h3>


	<ul>
	<li>ret, true on success or nil on failure</li>
		<li>err, the error message</li>
	</ul>