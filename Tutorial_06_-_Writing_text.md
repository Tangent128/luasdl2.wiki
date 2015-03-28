
<h1 >Tutorial 06 - Writing text</h1>


<ul class="toc right"><li><a >Tutorial 06 - Writing text</a><ul><li><a >Load the SDL_ttf library</a></li><li><a >Initialize the library</a></li><li><a >Load a font</a></li><li><a >Render the text</a></li><li><a >Convert and draw</a></li><li><a >Expected output</a></li><li><a >Full example</a></li></ul></li></ul>


<p>Writing text to the screen is easy with <a href="SDL_ttf" class="wiki-page">SDL_ttf</a>. Please see <a href="Tutorial_04_-_Drawing_an_image" class="wiki-page">Tutorial 04 - Drawing an image</a> to initialize the window and renderer.</p>


<h2 >Load the SDL_ttf library</h2>


<p>As always, load the library separately.</p>


<pre><code class="Lua syntaxhl"><span class="CodeRay"><span class="keyword">local</span> <span class="local-variable">ttf</span> = require <span class="string"><span class="delimiter">&quot;</span><span class="content">SDL.ttf</span><span class="delimiter">&quot;</span></span> 
</span></code></pre>

<h2 >Initialize the library</h2>


<p>We may now want to load the library.</p>


<pre><code class="Lua syntaxhl"><span class="CodeRay"><span class="keyword">local</span> <span class="local-variable">ret</span>, <span class="local-variable">err</span> = ttf.init()

<span class="keyword">if</span> <span class="keyword">not</span> ret <span class="keyword">then</span>
<span class="predefined">error</span>(err)
<span class="keyword">end</span>
</span></code></pre>

<h2 >Load a font</h2>


<p>Now that we loaded the SDL_ttf library, we must open a font before writing text. You need to specify the path to the .ttf file.</p>


<pre><code class="Lua syntaxhl"><span class="CodeRay"><span class="keyword">local</span> <span class="local-variable">font</span>, <span class="local-variable">err</span> = ttf.openFont(<span class="string"><span class="delimiter">&quot;</span><span class="content">DejaVuSans.ttf</span><span class="delimiter">&quot;</span></span>, <span class="integer">10</span>)

<span class="keyword">if</span> <span class="keyword">not</span> font <span class="keyword">then</span>
<span class="predefined">error</span>(err)
<span class="keyword">end</span>
</span></code></pre>

<h2 >Render the text</h2>


<p>The function <a href="Ttf-FontRenderUtf8" class="wiki-page">Font:renderUtf8</a> and friends creates surfaces which must be converted later.</p>


<pre><code class="Lua syntaxhl"><span class="CodeRay"><span class="keyword">local</span> <span class="local-variable">s</span>, <span class="local-variable">err</span> = font:renderUtf8(<span class="string"><span class="delimiter">&quot;</span><span class="content">Lua-SDL2</span><span class="delimiter">&quot;</span></span>, <span class="string"><span class="delimiter">&quot;</span><span class="content">solid</span><span class="delimiter">&quot;</span></span>, <span class="integer">0xFFFFFF</span>)

<span class="keyword">if</span> <span class="keyword">not</span> s <span class="keyword">then</span>
<span class="predefined">error</span>(err)
<span class="keyword">end</span>
</span></code></pre>

<h2 >Convert and draw</h2>


<p>Convert the surface to texture.</p>


<pre><code class="Lua syntaxhl"><span class="CodeRay"><span class="keyword">local</span> <span class="local-variable">text</span> = rdr:createTextureFromSurface(s)

<span class="keyword">while</span> <span class="predefined-constant">true</span> <span class="keyword">do</span>
    rdr:clear()
    rdr:copy(text)
    rdr:present()
<span class="keyword">end</span>
</span></code></pre>

<h2 >Expected output</h2>


<p><img src="screenshot-06.png" alt="" /></p>


<h2 >Full example</h2>


<p>Download <a href="06-text.tgz" class="attachment">06-text.tgz</a></p>