
<h1 >SDL.initSubSystem<a href="#Sdl-initSubSystem_SDLinitSubSystem" class="wiki-anchor">&para;</a></h1>


	<p>Works like <a href="Sdl-init" class="wiki-page">SDL.init</a> but bypasses some internal checks.</p>


<h2 >Function<a href="#Sdl-initSubSystem_Function" class="wiki-anchor">&para;</a></h2>


<h3 >SYNOPSIS<a href="#Sdl-initSubSystem_SYNOPSIS" class="wiki-anchor">&para;</a></h3>


<pre><code class="Lua syntaxhl"><span class="CodeRay">ret, err = <span class="keyword">function</span> SDL.<span class="function">initSubSystem</span>(flags)
</span></code></pre>

<h3 >ARGUMENTS<a href="#Sdl-initSubSystem_ARGUMENTS" class="wiki-anchor">&para;</a></h3>


	<ul>
	<li>flags, the flags (see <a href="Sdl-InitFlags" class="wiki-page">SDL.flags</a>)</li>
	</ul>


<h3 >RETURNS<a href="#Sdl-initSubSystem_RETURNS" class="wiki-anchor">&para;</a></h3>


	<ul>
	<li>ret, true or nil on failure</li>
		<li>err, the error message</li>
	</ul>


<h3 >SEE ALSO<a href="#Sdl-initSubSystem_SEE-ALSO" class="wiki-anchor">&para;</a></h3>


	<p><a href="Sdl-init" class="wiki-page">SDL.init</a></p>