
<h1 >SDL.wasInit<a href="#Sdl-wasInit_SDLwasInit" class="wiki-anchor">&para;</a></h1>


	<p>Check which subsystems have been initialized.</p>


<h2 >Function<a href="#Sdl-wasInit_Function" class="wiki-anchor">&para;</a></h2>


<h3 >SYNOPSIS<a href="#Sdl-wasInit_SYNOPSIS" class="wiki-anchor">&para;</a></h3>


<pre><code class="Lua syntaxhl"><span class="CodeRay">modules, err = <span class="keyword">function</span> SDL.<span class="function">wasInit</span>(flags)
</span></code></pre>

<h3 >ARGUMENTS<a href="#Sdl-wasInit_ARGUMENTS" class="wiki-anchor">&para;</a></h3>


	<ul>
	<li>flags, (optional) may be 0 to check all subsystems or <a href="Sdl-InitFlags" class="wiki-page">SDL.flags</a></li>
	</ul>


<h3 >RETURNS<a href="#Sdl-wasInit_RETURNS" class="wiki-anchor">&para;</a></h3>


	<ul>
	<li>modules, an enumeration table of all subsytems loaded (see <a href="Sdl-InitFlags" class="wiki-page">SDL.flags</a>)</li>
		<li>err, the error message</li>
	</ul>


<h3 >EXAMPLE<a href="#Sdl-wasInit_EXAMPLE" class="wiki-anchor">&para;</a></h3>


<pre><code class="Lua syntaxhl"><span class="CodeRay"><span class="keyword">local</span> <span class="local-variable">modules</span> = SDL.wasInit()

<span class="keyword">if</span> <span class="keyword">not</span> modules[SDL.flags.Audio] <span class="keyword">then</span>
    <span class="predefined">error</span>(<span class="string"><span class="delimiter">&quot;</span><span class="content">Need audio module</span><span class="delimiter">&quot;</span></span>)
<span class="keyword">end</span>
</span></code></pre>