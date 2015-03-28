
<h1 >Color (table)<a href="#Sdl-ColorTable_Color-table" class="wiki-anchor">&para;</a></h1>


	<p>Color definition as a table.</p>


<h2 >Table<a href="#Sdl-ColorTable_Table" class="wiki-anchor">&para;</a></h2>


<h3 >SYNOPSIS<a href="#Sdl-ColorTable_SYNOPSIS" class="wiki-anchor">&para;</a></h3>


<pre><code class="Lua syntaxhl"><span class="CodeRay"><span class="keyword">local</span> <span class="local-variable">c</span> = <span class="map"><span class="delimiter">{</span>
    r, g, b
<span class="delimiter">}</span></span>
</span></code></pre>

<h3 >FIELDS<a href="#Sdl-ColorTable_FIELDS" class="wiki-anchor">&para;</a></h3>


	<ul>
	<li><strong>r</strong>, (int) the red value</li>
		<li><strong>g</strong>, (int) the green value</li>
		<li><strong>b</strong>, (int) the blue value</li>
	</ul>


<h3 >EXAMPLE<a href="#Sdl-ColorTable_EXAMPLE" class="wiki-anchor">&para;</a></h3>


<pre><code class="Lua syntaxhl"><span class="CodeRay"><span class="keyword">local</span> <span class="local-variable">c</span> = <span class="map"><span class="delimiter">{</span>
    <span class="key">r</span> = <span class="integer">60</span>,
    <span class="key">g</span> = <span class="integer">40</span>,
    <span class="key">b</span> = <span class="integer">100</span>
<span class="delimiter">}</span></span>
</span></code></pre>