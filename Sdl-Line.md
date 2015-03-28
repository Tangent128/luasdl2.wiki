
<h1 >Line<a href="#Sdl-Line_Line" class="wiki-anchor">&para;</a></h1>


	<p>This object is used to pack the lines in most of the rendering functions. It does not map any SDL object.</p>


<h2 >Table<a href="#Sdl-Line_Table" class="wiki-anchor">&para;</a></h2>


<h3 >SYNOPSIS<a href="#Sdl-Line_SYNOPSIS" class="wiki-anchor">&para;</a></h3>


<pre><code class="Lua syntaxhl"><span class="CodeRay"><span class="keyword">local</span> <span class="local-variable">l</span> = <span class="map"><span class="delimiter">{</span>
    x1, x2, y1, y2
<span class="delimiter">}</span></span>
</span></code></pre>

<h3 >FIELDS<a href="#Sdl-Line_FIELDS" class="wiki-anchor">&para;</a></h3>


	<ul>
	<li><strong>x1</strong>, the first x</li>
		<li><strong>y1</strong>, the first y</li>
		<li><strong>x2</strong>, the destination x</li>
		<li><strong>y2</strong>, the destination y</li>
	</ul>


<h3 >EXAMPLE<a href="#Sdl-Line_EXAMPLE" class="wiki-anchor">&para;</a></h3>


<pre><code class="Lua syntaxhl"><span class="CodeRay"><span class="keyword">local</span> <span class="local-variable">l</span> = <span class="map"><span class="delimiter">{</span>
    <span class="key">x1</span> = <span class="integer">10</span>,
    <span class="key">y1</span> = <span class="integer">10</span>,
    <span class="key">x2</span> = <span class="integer">20</span>,
    <span class="key">y2</span> = <span class="integer">20</span>
<span class="delimiter">}</span></span>
</span></code></pre>