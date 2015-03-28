
<h1 >Rect<a href="#Sdl-Rect_Rect" class="wiki-anchor">&para;</a></h1>


	<p>Table equivalent for SDL_Rect.</p>


<h2 >Table<a href="#Sdl-Rect_Table" class="wiki-anchor">&para;</a></h2>


<h3 >SYNOPSIS<a href="#Sdl-Rect_SYNOPSIS" class="wiki-anchor">&para;</a></h3>


<pre><code class="Lua syntaxhl"><span class="CodeRay"><span class="keyword">local</span> <span class="local-variable">r</span> = <span class="map"><span class="delimiter">{</span>
    w, h, x, y
<span class="delimiter">}</span></span>
</span></code></pre>

<h3 >FIELDS<a href="#Sdl-Rect_FIELDS" class="wiki-anchor">&para;</a></h3>


	<ul>
	<li><strong>w</strong>, (int) the width</li>
		<li><strong>h</strong>, (int) the height</li>
		<li><strong>x</strong>, (int) the x coordinate</li>
		<li><strong>y</strong>, (int) the y coordinate</li>
	</ul>


<h3 >EXAMPLE<a href="#Sdl-Rect_EXAMPLE" class="wiki-anchor">&para;</a></h3>


<pre><code class="Lua syntaxhl"><span class="CodeRay"><span class="keyword">local</span> <span class="local-variable">r</span> = <span class="map"><span class="delimiter">{</span> <span class="integer">10</span>, <span class="integer">10</span>, <span class="integer">-10</span>, <span class="integer">-5</span> <span class="delimiter">}</span></span>
</span></code></pre>