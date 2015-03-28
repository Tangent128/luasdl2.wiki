
<h1 >Lines</h1>


<p>A sequence of line.</p>


<h2 >Table</h2>


<h3 >SYNOPSIS</h3>


<pre><code class="Lua syntaxhl"><span class="CodeRay"><span class="keyword">local</span> <span class="local-variable">sequence</span> = <span class="map"><span class="delimiter">{</span>
    l1, l2, ..., ln
<span class="delimiter">}</span></span>
</span></code></pre>

<h3 >FIELDS</h3>


<ul>
<li><strong>l1</strong> to <strong>ln</strong>, a <a href="Sdl-Line" class="wiki-page">Line</a></li>
</ul>


<h3 >EXAMPLE</h3>


<pre><code class="Lua syntaxhl"><span class="CodeRay"><span class="keyword">local</span> <span class="local-variable">lines</span> = <span class="map"><span class="delimiter">{</span> <span class="map"><span class="inline-delimiter">{</span> <span class="key">x1</span> = <span class="integer">10</span>, <span class="key">y1</span> = <span class="integer">10</span>, <span class="key">x2</span> = <span class="integer">20</span>, <span class="key">y2</span> = <span class="integer">20</span> <span class="inline-delimiter">}</span></span>, <span class="map"><span class="inline-delimiter">{</span> <span class="key">x1</span> = <span class="integer">100</span>, <span class="key">y1</span> = <span class="integer">100</span>, <span class="key">x2</span> = <span class="integer">200</span>, <span class="key">y2</span> = <span class="integer">200</span> <span class="inline-delimiter">}</span></span> <span class="delimiter">}</span></span>
</span></code></pre>