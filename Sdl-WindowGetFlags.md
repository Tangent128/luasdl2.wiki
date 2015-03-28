
<h1 >Window:getFlags<a href="#Sdl-WindowGetFlags_WindowgetFlags" class="wiki-anchor">&para;</a></h1>


	<p>Use this function to get the window flags.</p>


<h2 >Method<a href="#Sdl-WindowGetFlags_Method" class="wiki-anchor">&para;</a></h2>


<h3 >SYNOPSIS<a href="#Sdl-WindowGetFlags_SYNOPSIS" class="wiki-anchor">&para;</a></h3>


<pre><code class="Lua syntaxhl"><span class="CodeRay">flags = <span class="keyword">function</span> Window:<span class="function">getFlags</span>()
</span></code></pre>

<h3 >RETURNS<a href="#Sdl-WindowGetFlags_RETURNS" class="wiki-anchor">&para;</a></h3>


	<ul>
	<li>flags, the flags as an enumeration table (see <a href="Sdl-WindowFlags" class="wiki-page">SDL.window</a>)</li>
	</ul>


<h3 >EXAMPLE<a href="#Sdl-WindowGetFlags_EXAMPLE" class="wiki-anchor">&para;</a></h3>


<pre><code class="Lua syntaxhl"><span class="CodeRay"><span class="comment">--</span>
<span class="comment">-- win is a previously created window</span>
<span class="comment">--</span>
<span class="keyword">local</span> <span class="local-variable">flags</span> = win:getFlags()

<span class="keyword">if</span> flags[SDL.window.Fullscreen] <span class="keyword">then</span>
    <span class="predefined">print</span>(<span class="string"><span class="delimiter">&quot;</span><span class="content">Running in fullscreen</span><span class="delimiter">&quot;</span></span>)
<span class="keyword">end</span>
</span></code></pre>