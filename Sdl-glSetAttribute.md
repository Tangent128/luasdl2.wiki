
<h1 >SDL.glSetAttribute<a href="#Sdl-glSetAttribute_SDLglSetAttribute" class="wiki-anchor">&para;</a></h1>


	<p>Set a GL attribute</p>


<h2 >Function<a href="#Sdl-glSetAttribute_Function" class="wiki-anchor">&para;</a></h2>


<h3 >SYNOPSIS<a href="#Sdl-glSetAttribute_SYNOPSIS" class="wiki-anchor">&para;</a></h3>


<pre><code class="Lua syntaxhl"><span class="CodeRay">ret, err = <span class="keyword">function</span> SDL.<span class="function">glSetAttribute</span>(id, value)
</span></code></pre>

<h3 >ARGUMENTS<a href="#Sdl-glSetAttribute_ARGUMENTS" class="wiki-anchor">&para;</a></h3>


	<ul>
	<li>id, the attribute</li>
		<li>value, the value</li>
	</ul>


<h3 >RETURNS<a href="#Sdl-glSetAttribute_RETURNS" class="wiki-anchor">&para;</a></h3>


	<ul>
	<li>ret, true on success or nil on failure</li>
		<li>err, the error message</li>
	</ul>