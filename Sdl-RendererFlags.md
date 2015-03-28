
<h1 >SDL.rendererFlags<a href="#Sdl-RendererFlags_SDLrendererFlags" class="wiki-anchor">&para;</a></h1>


	<p>The renderer flags.</p>


<h2 >Enum<a href="#Sdl-RendererFlags_Enum" class="wiki-anchor">&para;</a></h2>


<h3 >SYNOPSIS<a href="#Sdl-RendererFlags_SYNOPSIS" class="wiki-anchor">&para;</a></h3>


<pre><code class="Lua syntaxhl"><span class="CodeRay">SDL.rendererFlags = <span class="map"><span class="delimiter">{</span>
    Software,
    Accelerated,
    PresentVSYNC,
    TargetTexture
<span class="delimiter">}</span></span>
</span></code></pre>

<h3 >VALUES<a href="#Sdl-RendererFlags_VALUES" class="wiki-anchor">&para;</a></h3>


	<ul>
	<li><strong>Software</strong>, running in software mode</li>
		<li><strong>Accelerated</strong>, hardware acceleration</li>
		<li><strong>PresentVSYNC</strong>, synchronized with refresh rate</li>
		<li><strong>TargetTexture</strong>, supports rendering to texture</li>
	</ul>