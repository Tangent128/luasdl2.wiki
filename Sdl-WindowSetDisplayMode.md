
<h1 >Window:setDisplayMode<a href="#Sdl-WindowSetDisplayMode_WindowsetDisplayMode" class="wiki-anchor">&para;</a></h1>


	<p>Use this function to set the display mode to use when a window is visible at fullscreen.</p>


<h2 >Method<a href="#Sdl-WindowSetDisplayMode_Method" class="wiki-anchor">&para;</a></h2>


<h3 >SYNOPSIS<a href="#Sdl-WindowSetDisplayMode_SYNOPSIS" class="wiki-anchor">&para;</a></h3>


<pre><code class="Lua syntaxhl"><span class="CodeRay">ret, err = <span class="keyword">function</span> Window:<span class="function">setDisplayMode</span>(mode)
</span></code></pre>

<h3 >ARGUMENTS<a href="#Sdl-WindowSetDisplayMode_ARGUMENTS" class="wiki-anchor">&para;</a></h3>


	<ul>
	<li>mode, the display mode (see <a href="Sdl-DisplayMode" class="wiki-page">DisplayMode</a>)</li>
	</ul>


<h3 >RETURNS<a href="#Sdl-WindowSetDisplayMode_RETURNS" class="wiki-anchor">&para;</a></h3>


	<ul>
	<li>ret, true on success or nil</li>
		<li>err, the error message</li>
	</ul>