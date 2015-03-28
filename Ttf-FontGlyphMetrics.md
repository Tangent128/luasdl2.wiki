
<h1 >Font:glyphMetrics<a href="#Ttf-FontGlyphMetrics_FontglyphMetrics" class="wiki-anchor">&para;</a></h1>


	<p>Get the size of a unicode character. The table returned has the following fields:</p>


	<ul>
	<li><strong>minx</strong>, minimum x offset</li>
		<li><strong>maxx</strong>, maximum x offset</li>
		<li><strong>miny</strong>, minimum y offset</li>
		<li><strong>maxy</strong>, maximum y offset</li>
		<li><strong>advance</strong>, advance offset</li>
	</ul>


<h2 >Method<a href="#Ttf-FontGlyphMetrics_Method" class="wiki-anchor">&para;</a></h2>


<h3 >SYNOPSIS<a href="#Ttf-FontGlyphMetrics_SYNOPSIS" class="wiki-anchor">&para;</a></h3>


<pre><code class="Lua syntaxhl"><span class="CodeRay">size, err = <span class="keyword">function</span> Font:<span class="function">glyphMetrics</span>(ch)
</span></code></pre>

<h3 >ARGUMENTS<a href="#Ttf-FontGlyphMetrics_ARGUMENTS" class="wiki-anchor">&para;</a></h3>


	<ul>
	<li>ch, the unicode character</li>
	</ul>


<h3 >RETURNS<a href="#Ttf-FontGlyphMetrics_RETURNS" class="wiki-anchor">&para;</a></h3>


	<ul>
	<li>size, the size table or nil on failure</li>
		<li>err, the error message</li>
	</ul>