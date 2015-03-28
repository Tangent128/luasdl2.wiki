
<h1 >RendererInfo<a href="#Sdl-RendererInfo_RendererInfo" class="wiki-anchor">&para;</a></h1>


	<p>The renderer information.</p>


<h2 >Table<a href="#Sdl-RendererInfo_Table" class="wiki-anchor">&para;</a></h2>


<h3 >SYNOPSIS<a href="#Sdl-RendererInfo_SYNOPSIS" class="wiki-anchor">&para;</a></h3>


<pre><code class="Lua syntaxhl"><span class="CodeRay"><span class="keyword">local</span> <span class="local-variable">info</span> = <span class="map"><span class="delimiter">{</span>
    name,
    flags,
    numTextureFormats,
    maxTextureWidth,
    maxTextureHeight,
    textureFormats
<span class="delimiter">}</span></span>
</span></code></pre>

<h3 >FIELDS<a href="#Sdl-RendererInfo_FIELDS" class="wiki-anchor">&para;</a></h3>


	<ul>
	<li><strong>name</strong>, (string) the name</li>
		<li><strong>flags</strong>, (table enum) the renderer flags (see <a href="Sdl-RendererFlags" class="wiki-page">SDL.rendererFlags</a>)</li>
		<li><strong>numTextureFormats</strong>, (int) number of texture formats</li>
		<li><strong>maxTextureWidth</strong>, (int) the maximum texture width</li>
		<li><strong>maxTextureHeight</strong>, (int) the maximum height</li>
		<li><strong>textureFormats</strong>, (int [16]) a sequence table of 16 entries of pixel format (see <a href="Sdl-PixelFormat" class="wiki-page">SDL.pixelFormat</a>)</li>
	</ul>