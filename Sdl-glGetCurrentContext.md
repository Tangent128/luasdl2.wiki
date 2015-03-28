
<h1 >SDL.glGetCurrentContext<a href="#Sdl-glGetCurrentContext_SDLglGetCurrentContext" class="wiki-anchor">&para;</a></h1>


	<p>Get the current context.</p>


<h2 >Function<a href="#Sdl-glGetCurrentContext_Function" class="wiki-anchor">&para;</a></h2>


<h3 >SYNOPSIS<a href="#Sdl-glGetCurrentContext_SYNOPSIS" class="wiki-anchor">&para;</a></h3>


<pre><code class="Lua syntaxhl"><span class="CodeRay">ctx, err = <span class="keyword">function</span> SDL.<span class="function">glGetCurrentContext</span>()
</span></code></pre>

<h3 >RETURNS<a href="#Sdl-glGetCurrentContext_RETURNS" class="wiki-anchor">&para;</a></h3>


	<ul>
	<li>ctx, the context or nil on failure (see <a href="Sdl-ContextObject" class="wiki-page">Context</a>)</li>
		<li>err, the error message</li>
	</ul>