
<h1 >SDL.init<a href="#Sdl-init_SDLinit" class="wiki-anchor">&para;</a></h1>


	<p>Initialize SDL.</p>


<h2 >Function<a href="#Sdl-init_Function" class="wiki-anchor">&para;</a></h2>


<h3 >SYNOPSIS<a href="#Sdl-init_SYNOPSIS" class="wiki-anchor">&para;</a></h3>


<pre><code class="Lua syntaxhl"><span class="CodeRay">ret, err = <span class="keyword">function</span> SDL.<span class="function">init</span>(flags)
</span></code></pre>

<h3 >ARGUMENTS<a href="#Sdl-init_ARGUMENTS" class="wiki-anchor">&para;</a></h3>


	<ul>
	<li>flags, the flags (see <a href="Sdl-InitFlags" class="wiki-page">SDL.flags</a>)</li>
	</ul>


<h3 >RETURNS<a href="#Sdl-init_RETURNS" class="wiki-anchor">&para;</a></h3>


	<ul>
	<li>ret, true on success or nil on failure</li>
		<li>err, the error message</li>
	</ul>