
<h1 >ttf.open</h1>


<p>Open a font by path.</p>


<h2 >Function</h2>


<h3 >SYNOPSIS</h3>


<pre><code class="Lua syntaxhl"><span class="CodeRay">f, err = <span class="keyword">function</span> ttf.<span class="function">open</span>(path)
</span></code></pre>

<h3 >ARGUMENTS</h3>


<ul>
<li>path, the path to the font file</li>
</ul>


<h3 >RETURNS</h3>


<ul>
<li>f, the font object or nil on failure (see <a href="Ttf-FontObject" class="wiki-page">Font</a>)</li>
<li>err, the error message</li>
</ul>


<h1 >ttf.open</h1>


<p>Open a font by RWops.</p>


<h2 >Function</h2>


<h3 >SYNOPSIS</h3>


<pre><code class="Lua syntaxhl"><span class="CodeRay">f, err = <span class="keyword">function</span> ttf.<span class="function">open</span>(rwops)
</span></code></pre>

<h3 >ARGUMENTS</h3>


<ul>
<li>rwops, the RWops (see <a  class="wiki-page">RWops</a>)</li>
</ul>


<h3 >RETURNS</h3>


<ul>
<li>f, the font object or nil on failure (see <a href="Ttf-FontObject" class="wiki-page">Font</a>)</li>
<li>err, the error message</li>
</ul>