
<h1 >Renderer:createTexture</h1>


<p>Create a texture.</p>


<h2 >Method</h2>


<h3 >SYNOPSIS</h3>


<pre><code class="Lua syntaxhl"><span class="CodeRay">tex, err = <span class="keyword">function</span> Renderer:<span class="function">createTexture</span>(format, access, width, height)
</span></code></pre>

<h3 >ARGUMENTS</h3>


<ul>
<li>format, the pixel format (see <a href="Sdl-PixelFormat" class="wiki-page">SDL.pixelFormat</a>)</li>
<li>access, the texture access (see <a href="Sdl-TextureAccess" class="wiki-page">SDL.textureAccess</a>)</li>
<li>width, the width</li>
<li>height, the height</li>
</ul>


<h3 >RETURNS</h3>


<ul>
<li>tex, the texture or nil on failure (see <a href="Sdl-TextureObject" class="wiki-page">Texture</a>)</li>
<li>err, the error message</li>
</ul>