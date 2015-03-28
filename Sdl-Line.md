
<h1 >Line</h1>


<p>This object is used to pack the lines in most of the rendering functions. It does not map any SDL object.</p>


<h2 >Table</h2>


<h3 >SYNOPSIS</h3>


<pre><code class="Lua syntaxhl"><span class="CodeRay"><span class="keyword">local</span> <span class="local-variable">l</span> = <span class="map"><span class="delimiter">{</span>
    x1, x2, y1, y2
<span class="delimiter">}</span></span>
</span></code></pre>

<h3 >FIELDS</h3>


<ul>
<li><strong>x1</strong>, the first x</li>
<li><strong>y1</strong>, the first y</li>
<li><strong>x2</strong>, the destination x</li>
<li><strong>y2</strong>, the destination y</li>
</ul>


<h3 >EXAMPLE</h3>


<pre><code class="Lua syntaxhl"><span class="CodeRay"><span class="keyword">local</span> <span class="local-variable">l</span> = <span class="map"><span class="delimiter">{</span>
<span class="key">x1</span> = <span class="integer">10</span>,
<span class="key">y1</span> = <span class="integer">10</span>,
<span class="key">x2</span> = <span class="integer">20</span>,
<span class="key">y2</span> = <span class="integer">20</span>
<span class="delimiter">}</span></span>
</span></code></pre>