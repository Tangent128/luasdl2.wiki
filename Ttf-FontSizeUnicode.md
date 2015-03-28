
<h1 >Font:sizeUnicode<a href="#Ttf-FontSizeUnicode_FontsizeUnicode" class="wiki-anchor">&para;</a></h1>


	<p>Compute the text size.</p>


<h2 >Method<a href="#Ttf-FontSizeUnicode_Method" class="wiki-anchor">&para;</a></h2>


<h3 >SYNOPSIS<a href="#Ttf-FontSizeUnicode_SYNOPSIS" class="wiki-anchor">&para;</a></h3>


<pre><code class="Lua syntaxhl"><span class="CodeRay">w, h, err = <span class="keyword">function</span> Font:<span class="function">sizeText</span>(seq)
</span></code></pre>

<h3 >ARGUMENTS<a href="#Ttf-FontSizeUnicode_ARGUMENTS" class="wiki-anchor">&para;</a></h3>


	<ul>
	<li>seq, a sequence table of all unicode characters</li>
	</ul>


<h3 >RETURNS<a href="#Ttf-FontSizeUnicode_RETURNS" class="wiki-anchor">&para;</a></h3>


	<ul>
	<li>w, the width or nil on failure</li>
		<li>h, the height or nil on failure</li>
		<li>err, the error message</li>
	</ul>


<h3 >EXAMPLE<a href="#Ttf-FontSizeUnicode_EXAMPLE" class="wiki-anchor">&para;</a></h3>


<pre><code class="Lua syntaxhl"><span class="CodeRay"><span class="comment">-- &quot;Gérard&quot; </span>
<span class="keyword">local</span> <span class="local-variable">s</span> = <span class="map"><span class="delimiter">{</span> <span class="string"><span class="delimiter">'</span><span class="content">G</span><span class="delimiter">'</span></span>, <span class="integer">233</span>, <span class="string"><span class="delimiter">'</span><span class="content">r</span><span class="delimiter">'</span></span>, <span class="string"><span class="delimiter">'</span><span class="content">a</span><span class="delimiter">'</span></span>, <span class="string"><span class="delimiter">'</span><span class="content">r</span><span class="delimiter">'</span></span>, <span class="string"><span class="delimiter">'</span><span class="content">d</span><span class="delimiter">'</span></span> <span class="delimiter">}</span></span>

<span class="comment">-- f is a font loaded with ttf.openFont</span>
<span class="keyword">local</span> <span class="local-variable">w</span>, <span class="local-variable">h</span> = f:sizeUnicode(s)
</span></code></pre>