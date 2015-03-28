
<h1 >SDL.getRenderDriverInfo<a href="#Sdl-getRenderDriverInfo_SDLgetRenderDriverInfo" class="wiki-anchor">&para;</a></h1>


	<p>Get the rendering driver info.</p>


<h2 >Function<a href="#Sdl-getRenderDriverInfo_Function" class="wiki-anchor">&para;</a></h2>


<h3 >SYNOPSIS<a href="#Sdl-getRenderDriverInfo_SYNOPSIS" class="wiki-anchor">&para;</a></h3>


<pre><code class="Lua syntaxhl"><span class="CodeRay">info, err = <span class="keyword">function</span> SDL.<span class="function">getRenderDriverInfo</span>(index)
</span></code></pre>

<h3 >ARGUMENTS<a href="#Sdl-getRenderDriverInfo_ARGUMENTS" class="wiki-anchor">&para;</a></h3>


	<ul>
	<li>index, the index</li>
	</ul>


<h3 >RETURNS<a href="#Sdl-getRenderDriverInfo_RETURNS" class="wiki-anchor">&para;</a></h3>


	<ul>
	<li>info, the information or nil on failure (see <a href="Sdl-RendererInfo" class="wiki-page">RendererInfo</a>)</li>
		<li>err, the error message</li>
	</ul>