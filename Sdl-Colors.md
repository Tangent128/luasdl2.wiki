
<h1 >Colors<a href="#Sdl-Colors_Colors" class="wiki-anchor">&para;</a></h1>


	<p>A sequence of color. The sequence can safely mix tables and hexadecimal values.</p>


<h2 >Table<a href="#Sdl-Colors_Table" class="wiki-anchor">&para;</a></h2>


<h3 >SYNOPSIS<a href="#Sdl-Colors_SYNOPSIS" class="wiki-anchor">&para;</a></h3>


<pre><code class="Lua syntaxhl"><span class="CodeRay"><span class="keyword">local</span> <span class="local-variable">sequence</span> = <span class="map"><span class="delimiter">{</span>
    c1, c2, ..., cn
<span class="delimiter">}</span></span>
</span></code></pre>

<h3 >FIELDS<a href="#Sdl-Colors_FIELDS" class="wiki-anchor">&para;</a></h3>


	<ul>
	<li><strong>c1</strong> to <strong>cn</strong>, a <a href="Sdl-ColorTable" class="wiki-page">Color (table)</a> or <a href="Sdl-ColorHex" class="wiki-page">Color (hexadecimal)</a></li>
	</ul>


<h3 >EXAMPLE<a href="#Sdl-Colors_EXAMPLE" class="wiki-anchor">&para;</a></h3>


<pre><code class="Lua syntaxhl"><span class="CodeRay"><span class="keyword">local</span> <span class="local-variable">colors</span> = <span class="map"><span class="delimiter">{</span> <span class="map"><span class="inline-delimiter">{</span> <span class="key">r</span> = <span class="integer">10</span>, <span class="key">g</span> = <span class="integer">10</span>, <span class="key">b</span> = <span class="integer">60</span> <span class="inline-delimiter">}</span></span>, <span class="integer">0xffbbcc</span> <span class="delimiter">}</span></span>
</span></code></pre>