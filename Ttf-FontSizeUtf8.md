
<h1 >Font:sizeUtf8<a href="#Ttf-FontSizeUtf8_FontsizeUtf8" class="wiki-anchor">&para;</a></h1>


	<p>Compute the text size.</p>


<h2 >Method<a href="#Ttf-FontSizeUtf8_Method" class="wiki-anchor">&para;</a></h2>


<h3 >SYNOPSIS<a href="#Ttf-FontSizeUtf8_SYNOPSIS" class="wiki-anchor">&para;</a></h3>


<pre><code class="Lua syntaxhl"><span class="CodeRay">w, h, err = <span class="keyword">function</span> Font:<span class="function">sizeText</span>(text)
</span></code></pre>

<h3 >ARGUMENTS<a href="#Ttf-FontSizeUtf8_ARGUMENTS" class="wiki-anchor">&para;</a></h3>


	<ul>
	<li>text, the UTF-8 string text</li>
	</ul>


<h3 >RETURNS<a href="#Ttf-FontSizeUtf8_RETURNS" class="wiki-anchor">&para;</a></h3>


	<ul>
	<li>w, the width or nil on failure</li>
		<li>h, the height or nil on failure</li>
		<li>err, the error message</li>
	</ul>