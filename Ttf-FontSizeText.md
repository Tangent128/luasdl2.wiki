
<h1 >Font:sizeText<a href="#Ttf-FontSizeText_FontsizeText" class="wiki-anchor">&para;</a></h1>


	<p>Compute the text size.</p>


<h2 >Method<a href="#Ttf-FontSizeText_Method" class="wiki-anchor">&para;</a></h2>


<h3 >SYNOPSIS<a href="#Ttf-FontSizeText_SYNOPSIS" class="wiki-anchor">&para;</a></h3>


<pre><code class="Lua syntaxhl"><span class="CodeRay">w, h, err = <span class="keyword">function</span> Font:<span class="function">sizeText</span>(text)
</span></code></pre>

<h3 >ARGUMENTS<a href="#Ttf-FontSizeText_ARGUMENTS" class="wiki-anchor">&para;</a></h3>


	<ul>
	<li>text, the ascii text</li>
	</ul>


<h3 >RETURNS<a href="#Ttf-FontSizeText_RETURNS" class="wiki-anchor">&para;</a></h3>


	<ul>
	<li>w, the width or nil on failure</li>
		<li>h, the height or nil on failure</li>
		<li>err, the error message</li>
	</ul>