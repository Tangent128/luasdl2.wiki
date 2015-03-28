
<h1 >SDL.createCursor</h1>


<p>Create a cursor.</p>


<h2 >Function</h2>


<h3 >SYNOPSIS</h3>


<pre><code class="Lua syntaxhl"><span class="CodeRay">cursor, err = <span class="keyword">function</span> SDL.<span class="function">createCursor</span>(data, mask, w, h, x, y)
</span></code></pre>

<h3 >ARGUMENTS</h3>


<ul>
<li>data, the data</li>
<li>mask, the mask</li>
<li>w, the cursor width</li>
<li>h, the cursor height</li>
<li>hotx, the x position of the cursor hot spot</li>
<li>hoty, the y position of the cursor hot spot</li>
</ul>


<h3 >RETURNS</h3>


<ul>
<li>cursor, the cursor object or nil on failure</li>
<li>err, the error message</li>
</ul>