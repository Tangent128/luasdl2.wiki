
<h1 >Surface:setBlendMode<a href="#Sdl-SurfaceSetBlendMode_SurfacesetBlendMode" class="wiki-anchor">&para;</a></h1>


	<p>Set the blend mode.</p>


<h2 >Method<a href="#Sdl-SurfaceSetBlendMode_Method" class="wiki-anchor">&para;</a></h2>


<h3 >SYNOPSIS<a href="#Sdl-SurfaceSetBlendMode_SYNOPSIS" class="wiki-anchor">&para;</a></h3>


<pre><code class="Lua syntaxhl"><span class="CodeRay">ret, err = <span class="keyword">function</span> Surface:<span class="function">setBlendMode</span>(mod)
</span></code></pre>

<h3 >ARGUMENTS<a href="#Sdl-SurfaceSetBlendMode_ARGUMENTS" class="wiki-anchor">&para;</a></h3>


	<ul>
	<li>mod, the mod (see <a href="Sdl-BlendMode" class="wiki-page">SDL.blendMode</a>)</li>
	</ul>


<h3 >RETURNS<a href="#Sdl-SurfaceSetBlendMode_RETURNS" class="wiki-anchor">&para;</a></h3>


	<ul>
	<li>ret, true on success or false</li>
		<li>err, the error message</li>
	</ul>