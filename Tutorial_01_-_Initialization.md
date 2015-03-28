
<h1 >Tutorial 01 - Initialization<a href="#Tutorial_01_-_Initialization_Tutorial-01-Initialization" class="wiki-anchor">&para;</a></h1>


	<ul class="toc right"><li><a href="#Tutorial_01_-_Initialization_Tutorial-01-Initialization">Tutorial 01 - Initialization</a><ul><li><a href="#Tutorial_01_-_Initialization_Loading-the-module">Loading the module</a></li><li><a href="#Tutorial_01_-_Initialization_Initialize-the-library">Initialize the library</a></li><li><a href="#Tutorial_01_-_Initialization_Showing-the-version">Showing the version</a></li><li><a href="#Tutorial_01_-_Initialization_Quit">Quit</a></li><li><a href="#Tutorial_01_-_Initialization_Full-example">Full example</a></li></ul></li></ul>


	<p>In this tutorial, we will simply loads the SDL module and initialize the library.</p>


<h2 >Loading the module<a href="#Tutorial_01_-_Initialization_Loading-the-module" class="wiki-anchor">&para;</a></h2>


	<p>To load the module, you just need to call the <a href="http://www.lua.org/manual/5.2/manual.html#pdf-require" class="external">require</a> function. This only loads the module, it does not initialize the library. However, if some internal code fails, this raises a Lua error.</p>


<pre><code class="Lua syntaxhl"><span class="CodeRay"><span class="keyword">local</span> <span class="local-variable">SDL</span> = require <span class="string"><span class="delimiter">&quot;</span><span class="content">SDL</span><span class="delimiter">&quot;</span></span> 
</span></code></pre>

	<p>Obviously, you can use a different table name.</p>


	<p><ins>Note</ins>: Lua-SDL2 does not set any globals.</p>


<h2 >Initialize the library<a href="#Tutorial_01_-_Initialization_Initialize-the-library" class="wiki-anchor">&para;</a></h2>


	<p>The library must be now initialized with <a href="Sdl-init" class="wiki-page">SDL.init</a> and passing one or more <a href="Sdl-InitFlags" class="wiki-page">SDL.flags</a>. In our example, we want to load the video and audio subsystem.</p>


<pre><code class="Lua syntaxhl"><span class="CodeRay"><span class="keyword">local</span> <span class="local-variable">ret</span>, <span class="local-variable">err</span> = SDL.init <span class="map"><span class="delimiter">{</span>
    SDL.flags.Video,
    SDL.flags.Audio
<span class="delimiter">}</span></span>

<span class="keyword">if</span> <span class="keyword">not</span> ret <span class="keyword">then</span>
    <span class="predefined">error</span>(err)
<span class="keyword">end</span>
</span></code></pre>

	<p>If the load fail, <code>ret</code> will be set to false and <code>err</code> will contain the error message.</p>


<h2 >Showing the version<a href="#Tutorial_01_-_Initialization_Showing-the-version" class="wiki-anchor">&para;</a></h2>


	<p>Now that we have loaded the library, show the version implemented. This is the SDL version, not Lua-SDL version.</p>


<pre><code class="Lua syntaxhl"><span class="CodeRay"><span class="comment">-- Show the version</span>
<span class="predefined">print</span>(string.format(<span class="string"><span class="delimiter">&quot;</span><span class="content">SDL %d.%d.%d</span><span class="delimiter">&quot;</span></span>,
    SDL.VERSION_MAJOR,
    SDL.VERSION_MINOR,
    SDL.VERSION_PATCH
))
</span></code></pre>

<h2 >Quit<a href="#Tutorial_01_-_Initialization_Quit" class="wiki-anchor">&para;</a></h2>


	<p>When you're done, calls <a href="Sdl-quit" class="wiki-page">SDL.quit</a></p>


<pre><code class="Lua syntaxhl"><span class="CodeRay">SDL.quit()
</span></code></pre>

<h2 >Full example<a href="#Tutorial_01_-_Initialization_Full-example" class="wiki-anchor">&para;</a></h2>


	<p>Download <a href="01-initialization.tgz" class="attachment">01-initialization.tgz</a></p>