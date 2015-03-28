
<h1 >Tutorial 04 - Drawing an image<a href="#Tutorial_04_-_Drawing_an_image_Tutorial-04-Drawing-an-image" class="wiki-anchor">&para;</a></h1>


	<ul class="toc right"><li><a href="#Tutorial_04_-_Drawing_an_image_Tutorial-04-Drawing-an-image">Tutorial 04 - Drawing an image</a><ul><li><a href="#Tutorial_04_-_Drawing_an_image_Loading-SDL_image">Loading SDL_image</a></li><li><a href="#Tutorial_04_-_Drawing_an_image_Initializing-SDL_image">Initializing SDL_image</a></li><li><a href="#Tutorial_04_-_Drawing_an_image_Load-the-image">Load the image</a></li><li><a href="#Tutorial_04_-_Drawing_an_image_Create-a-renderer">Create a renderer</a></li><li><a href="#Tutorial_04_-_Drawing_an_image_Convert-to-texture">Convert to texture</a></li><li><a href="#Tutorial_04_-_Drawing_an_image_Draw-to-renderer">Draw to renderer</a></li><li><a href="#Tutorial_04_-_Drawing_an_image_Expected-output">Expected output</a></li><li><a href="#Tutorial_04_-_Drawing_an_image_Full-example">Full example</a></li></ul></li></ul>


	<p>Drawing an image is best done by using the <a href="https://www.libsdl.org/projects/SDL_image/" class="external">SDL_image</a> module. It can loads several famous formats.</p>


<h2 >Loading SDL_image<a href="#Tutorial_04_-_Drawing_an_image_Loading-SDL_image" class="wiki-anchor">&para;</a></h2>


	<p>To load SDL_image, please be sure that you compiled SDL_image with Lua-SDL2. They are built as separate libraries and needs to be loaded by hand with <a href="http://www.lua.org/manual/5.2/manual.html#pdf-require" class="external">require</a></p>


<pre><code class="Lua syntaxhl"><span class="CodeRay"><span class="keyword">local</span> <span class="local-variable">image</span> = require <span class="string"><span class="delimiter">&quot;</span><span class="content">SDL.image</span><span class="delimiter">&quot;</span></span> 
</span></code></pre>

<h2 >Initializing SDL_image<a href="#Tutorial_04_-_Drawing_an_image_Initializing-SDL_image" class="wiki-anchor">&para;</a></h2>


	<p>To initialize SDL_image, calls <a href="Image-init" class="wiki-page">image.init</a> and pass one or more <a href="#Image-flags" class="wiki-page">image.flags</a> for the desired formats. The functions returns a table with loaded formats and an optional error message.</p>


<pre><code class="Lua syntaxhl"><span class="CodeRay"><span class="keyword">local</span> <span class="local-variable">formats</span>, <span class="local-variable">ret</span>, <span class="local-variable">err</span> = image.init <span class="map"><span class="delimiter">{</span> image.flags.PNG <span class="delimiter">}</span></span>

<span class="keyword">if</span> <span class="keyword">not</span> formats[image.flags.PNG] <span class="keyword">then</span>
    <span class="predefined">error</span>(err)
<span class="keyword">end</span>
</span></code></pre>

<h2 >Load the image<a href="#Tutorial_04_-_Drawing_an_image_Load-the-image" class="wiki-anchor">&para;</a></h2>


	<p>To load an image, you can use <a href="Image-load" class="wiki-page">image.load</a> and specify the image by path. This functions returns a <a href="Sdl-SurfaceObject" class="wiki-page">Surface</a>.</p>


<pre><code class="Lua syntaxhl"><span class="CodeRay"><span class="keyword">local</span> <span class="local-variable">img</span>, <span class="local-variable">ret</span> = image.<span class="predefined">load</span>(<span class="string"><span class="delimiter">&quot;</span><span class="content">Lua-SDL2.png</span><span class="delimiter">&quot;</span></span>)
<span class="keyword">if</span> <span class="keyword">not</span> img <span class="keyword">then</span>
    <span class="predefined">error</span>(err)
<span class="keyword">end</span>
</span></code></pre>

<h2 >Create a renderer<a href="#Tutorial_04_-_Drawing_an_image_Create-a-renderer" class="wiki-anchor">&para;</a></h2>


	<p>To create a 2D accelerated context, one should create a <a href="Sdl-RendererObject" class="wiki-page">Renderer</a>.</p>


<pre><code class="Lua syntaxhl"><span class="CodeRay"><span class="keyword">local</span> <span class="local-variable">rdr</span>, <span class="local-variable">err</span> = SDL.createRenderer(win, <span class="integer">0</span>, <span class="integer">0</span>)
<span class="keyword">if</span> <span class="keyword">not</span> rdr <span class="keyword">then</span>
    <span class="predefined">error</span>(err)
<span class="keyword">end</span>
</span></code></pre>

<h2 >Convert to texture<a href="#Tutorial_04_-_Drawing_an_image_Convert-to-texture" class="wiki-anchor">&para;</a></h2>


	<p>Before rendering, you need to convert the surface to a <a href="Sdl-TextureObject" class="wiki-page">Texture</a></p>


<pre><code class="Lua syntaxhl"><span class="CodeRay">img = rdr:createTextureFromSurface(img)
</span></code></pre>

<h2 >Draw to renderer<a href="#Tutorial_04_-_Drawing_an_image_Draw-to-renderer" class="wiki-anchor">&para;</a></h2>


	<p>Now that you converted the surface to a texture you can copy it.</p>


<pre><code class="Lua syntaxhl"><span class="CodeRay"><span class="keyword">for</span> i = <span class="integer">1</span>, <span class="integer">50</span> <span class="keyword">do</span>
    rdr:setDrawColor(<span class="integer">0xFFFFFF</span>)
    rdr:clear()
    rdr:copy(img)
    rdr:present()

    SDL.delay(<span class="integer">100</span>)
<span class="keyword">end</span>
</span></code></pre>

<h2 >Expected output<a href="#Tutorial_04_-_Drawing_an_image_Expected-output" class="wiki-anchor">&para;</a></h2>


	<p><img src="screenshot-04.png" alt="" /></p>


<h2 >Full example<a href="#Tutorial_04_-_Drawing_an_image_Full-example" class="wiki-anchor">&para;</a></h2>


	<p>Download <a href="04-drawing.tgz" class="attachment">04-drawing.tgz</a></p>