
<h1 >ttf.open<a href="#Ttf-open_ttfopen" class="wiki-anchor">&para;</a></h1>


	<p>Open a font by path.</p>


<h2 >Function<a href="#Ttf-open_Function" class="wiki-anchor">&para;</a></h2>


<h3 >SYNOPSIS<a href="#Ttf-open_SYNOPSIS" class="wiki-anchor">&para;</a></h3>


<pre><code class="Lua syntaxhl"><span class="CodeRay">f, err = <span class="keyword">function</span> ttf.<span class="function">open</span>(path)
</span></code></pre>

<h3 >ARGUMENTS<a href="#Ttf-open_ARGUMENTS" class="wiki-anchor">&para;</a></h3>


	<ul>
	<li>path, the path to the font file</li>
	</ul>


<h3 >RETURNS<a href="#Ttf-open_RETURNS" class="wiki-anchor">&para;</a></h3>


	<ul>
	<li>f, the font object or nil on failure (see <a href="Ttf-FontObject" class="wiki-page">Font</a>)</li>
		<li>err, the error message</li>
	</ul>


<h1 >ttf.open<a href="#Ttf-open_ttfopen-2" class="wiki-anchor">&para;</a></h1>


	<p>Open a font by RWops.</p>


<h2 >Function<a href="#Ttf-open_Function-2" class="wiki-anchor">&para;</a></h2>


<h3 >SYNOPSIS<a href="#Ttf-open_SYNOPSIS-2" class="wiki-anchor">&para;</a></h3>


<pre><code class="Lua syntaxhl"><span class="CodeRay">f, err = <span class="keyword">function</span> ttf.<span class="function">open</span>(rwops)
</span></code></pre>

<h3 >ARGUMENTS<a href="#Ttf-open_ARGUMENTS-2" class="wiki-anchor">&para;</a></h3>


	<ul>
	<li>rwops, the RWops (see <a href="#Sdl-RWopsObject" class="wiki-page">RWops</a>)</li>
	</ul>


<h3 >RETURNS<a href="#Ttf-open_RETURNS-2" class="wiki-anchor">&para;</a></h3>


	<ul>
	<li>f, the font object or nil on failure (see <a href="Ttf-FontObject" class="wiki-page">Font</a>)</li>
		<li>err, the error message</li>
	</ul>