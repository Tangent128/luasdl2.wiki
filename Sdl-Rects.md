
<h1 >Rects<a href="#Sdl-Rects_Rects" class="wiki-anchor">&para;</a></h1>


	<p>A sequence of <a href="Sdl-Rect" class="wiki-page">Rect</a>.</p>


<h2 >Table<a href="#Sdl-Rects_Table" class="wiki-anchor">&para;</a></h2>


<h3 >SYNOPSIS<a href="#Sdl-Rects_SYNOPSIS" class="wiki-anchor">&para;</a></h3>


<pre><code class="Lua syntaxhl"><span class="CodeRay"><span class="keyword">local</span> <span class="local-variable">sequence</span> = <span class="map"><span class="delimiter">{</span>
    r1, r2, ..., rn
<span class="delimiter">}</span></span>
</span></code></pre>

<h3 >FIELDS<a href="#Sdl-Rects_FIELDS" class="wiki-anchor">&para;</a></h3>


	<ul>
	<li><strong>r1</strong> to <strong>rn</strong>, a <a href="Sdl-Rect" class="wiki-page">Rect</a></li>
	</ul>


<h3 >EXAMPLE<a href="#Sdl-Rects_EXAMPLE" class="wiki-anchor">&para;</a></h3>


<pre><code class="Lua syntaxhl"><span class="CodeRay"><span class="keyword">local</span> <span class="local-variable">s</span> = <span class="map"><span class="delimiter">{</span> <span class="map"><span class="inline-delimiter">{</span> <span class="integer">5</span>, <span class="integer">5</span>, <span class="integer">10</span>, <span class="integer">10</span> <span class="inline-delimiter">}</span></span>, <span class="map"><span class="inline-delimiter">{</span> <span class="integer">10</span>, <span class="integer">10</span>, <span class="integer">20</span>, <span class="integer">20</span> <span class="inline-delimiter">}</span></span> <span class="delimiter">}</span></span>
</span></code></pre>