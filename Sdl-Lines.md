
<h1 >Lines<a href="#Sdl-Lines_Lines" class="wiki-anchor">&para;</a></h1>


	<p>A sequence of line.</p>


<h2 >Table<a href="#Sdl-Lines_Table" class="wiki-anchor">&para;</a></h2>


<h3 >SYNOPSIS<a href="#Sdl-Lines_SYNOPSIS" class="wiki-anchor">&para;</a></h3>


<pre><code class="Lua syntaxhl"><span class="CodeRay"><span class="keyword">local</span> <span class="local-variable">sequence</span> = <span class="map"><span class="delimiter">{</span>
    l1, l2, ..., ln
<span class="delimiter">}</span></span>
</span></code></pre>

<h3 >FIELDS<a href="#Sdl-Lines_FIELDS" class="wiki-anchor">&para;</a></h3>


	<ul>
	<li><strong>l1</strong> to <strong>ln</strong>, a <a href="Sdl-Line" class="wiki-page">Line</a></li>
	</ul>


<h3 >EXAMPLE<a href="#Sdl-Lines_EXAMPLE" class="wiki-anchor">&para;</a></h3>


<pre><code class="Lua syntaxhl"><span class="CodeRay"><span class="keyword">local</span> <span class="local-variable">lines</span> = <span class="map"><span class="delimiter">{</span> <span class="map"><span class="inline-delimiter">{</span> <span class="key">x1</span> = <span class="integer">10</span>, <span class="key">y1</span> = <span class="integer">10</span>, <span class="key">x2</span> = <span class="integer">20</span>, <span class="key">y2</span> = <span class="integer">20</span> <span class="inline-delimiter">}</span></span>, <span class="map"><span class="inline-delimiter">{</span> <span class="key">x1</span> = <span class="integer">100</span>, <span class="key">y1</span> = <span class="integer">100</span>, <span class="key">x2</span> = <span class="integer">200</span>, <span class="key">y2</span> = <span class="integer">200</span> <span class="inline-delimiter">}</span></span> <span class="delimiter">}</span></span>
</span></code></pre>