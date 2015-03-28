
<h1 >Points<a href="#Sdl-Points_Points" class="wiki-anchor">&para;</a></h1>


	<p>A sequence of <a href="Sdl-Point" class="wiki-page">Point</a>.</p>


<h2 >Table<a href="#Sdl-Points_Table" class="wiki-anchor">&para;</a></h2>


<h3 >SYNOPSIS<a href="#Sdl-Points_SYNOPSIS" class="wiki-anchor">&para;</a></h3>


<pre><code class="Lua syntaxhl"><span class="CodeRay"><span class="keyword">local</span> <span class="local-variable">sequence</span> = <span class="map"><span class="delimiter">{</span>
    p1, p2, ..., pn
<span class="delimiter">}</span></span>
</span></code></pre>

<h3 >FIELDS<a href="#Sdl-Points_FIELDS" class="wiki-anchor">&para;</a></h3>


	<ul>
	<li><strong>p1</strong> to <strong>pn</strong>, a <a href="Sdl-Point" class="wiki-page">Point</a></li>
	</ul>


<h3 >EXAMPLE<a href="#Sdl-Points_EXAMPLE" class="wiki-anchor">&para;</a></h3>


<pre><code class="Lua syntaxhl"><span class="CodeRay"><span class="keyword">local</span> <span class="local-variable">points</span> = <span class="map"><span class="delimiter">{</span> <span class="map"><span class="inline-delimiter">{</span> <span class="key">x</span> = <span class="integer">10</span>, <span class="key">y</span> = <span class="integer">10</span> <span class="inline-delimiter">}</span></span>, <span class="map"><span class="inline-delimiter">{</span> <span class="key">x</span> = <span class="integer">20</span>, <span class="key">y</span> = <span class="integer">40</span> <span class="inline-delimiter">}</span></span> <span class="delimiter">}</span></span>
</span></code></pre>