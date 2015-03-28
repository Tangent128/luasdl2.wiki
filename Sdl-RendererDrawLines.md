
<h1 >Renderer:drawLines<a href="#Sdl-RendererDrawLines_RendererdrawLines" class="wiki-anchor">&para;</a></h1>


	<p>Draw a series of connected lines.</p>


<h2 >Method<a href="#Sdl-RendererDrawLines_Method" class="wiki-anchor">&para;</a></h2>


<h3 >SYNOPSIS<a href="#Sdl-RendererDrawLines_SYNOPSIS" class="wiki-anchor">&para;</a></h3>


<pre><code class="Lua syntaxhl"><span class="CodeRay">ret, err = <span class="keyword">function</span> Renderer:<span class="function">drawLines</span>(points)
</span></code></pre>

<h3 >ARGUMENTS<a href="#Sdl-RendererDrawLines_ARGUMENTS" class="wiki-anchor">&para;</a></h3>


	<ul>
	<li>points, the sequence of points connected by lines (see <a href="Sdl-Points" class="wiki-page">Points</a>)</li>
	</ul>


<h3 >RETURNS<a href="#Sdl-RendererDrawLines_RETURNS" class="wiki-anchor">&para;</a></h3>


	<ul>
	<li>ret, true on success or false</li>
		<li>err, the error message</li>
	</ul>