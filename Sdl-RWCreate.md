
<h1 >SDL.RWCreate</h1>


<ul class="toc right"><li><a >SDL.RWCreate</a><ul><li><a >Function</a><ul><li><a >SYNOPSIS</a></li><li><a >ARGUMENTS</a></li><li><a >RETURNS</a></li></ul>
</li><li><a >Table description</a><ul><li><a >Size</a><ul><li><a >Returns</a></li></ul>
</li><li><a >Seek</a><ul><li><a >Arguments</a></li><li><a >Returns</a></li></ul>
</li><li><a >Read</a><ul><li><a >Arguments</a></li><li><a >Returns</a></li></ul>
</li><li><a >Write</a><ul><li><a >Arguments</a></li><li><a >Returns</a></li></ul>
</li><li><a >Close</a></li></ul>
</li><li><a >EXAMPLE</a></li></ul></li></ul>


<p>Create a custom <a href="Sdl-RWOpsObject" class="wiki-page">RWops</a> object.</p>


<h2 >Function</h2>


<h3 >SYNOPSIS</h3>


<pre><code class="Lua syntaxhl"><span class="CodeRay">rw, err = <span class="keyword">function</span> SDL.<span class="function">RWCreate</span>(funcs)
</span></code></pre>

<h3 >ARGUMENTS</h3>


<ul>
<li>funcs, the table with the functions (see <a  class="wiki-page">Table description</a>).</li>
</ul>


<h3 >RETURNS</h3>


<ul>
<li>rw, the <a href="Sdl-RWOpsObject" class="wiki-page">RWops</a> object or nil</li>
<li>err, the error message</li>
</ul>


<h2 >Table description</h2>


<h3 >Size</h3>


<pre><code class="Lua syntaxhl"><span class="CodeRay"><span class="keyword">function</span> <span class="function">size</span>()
</span></code></pre>

<h4 >Returns</h4>


<p>The size of the stream</p>


<h3 >Seek</h3>


<pre><code class="Lua syntaxhl"><span class="CodeRay"><span class="keyword">function</span> <span class="function">seek</span>(offset, whence)
</span></code></pre>

<h4 >Arguments</h4>


<ul>
<li>offset, the offset count</li>
<li>whence, type of seek</li>
</ul>


<h4 >Returns</h4>


<p>The seek</p>


<h3 >Read</h3>


<pre><code class="Lua syntaxhl"><span class="CodeRay"><span class="keyword">function</span> <span class="function">read</span>(n, size)
</span></code></pre>

<h4 >Arguments</h4>


<ul>
<li>n, the number to read</li>
<li>size, each block to read</li>
</ul>


<h4 >Returns</h4>


<ol>
<li>The string read</li>
<li>The number of bytes read</li>
</ol>


<h3 >Write</h3>


<pre><code class="Lua syntaxhl"><span class="CodeRay"><span class="keyword">function</span> <span class="function">write</span>(data, n, size)
</span></code></pre>

<h4 >Arguments</h4>


<ul>
<li>data, the data string</li>
<li>n, the number to write</li>
<li>size, each block to write</li>
</ul>


<h4 >Returns</h4>


<ol>
<li>The number of bytes written</li>
</ol>


<h3 >Close</h3>


<pre><code class="Lua syntaxhl"><span class="CodeRay"><span class="keyword">function</span> <span class="function">close</span>()
</span></code></pre>

<h2 >EXAMPLE</h2>


<pre><code class="Lua syntaxhl"><span class="CodeRay"><span class="keyword">local</span> <span class="local-variable">SDL</span>       = require <span class="string"><span class="delimiter">&quot;</span><span class="content">SDL</span><span class="delimiter">&quot;</span></span> 

<span class="comment">-- The table for RW ops</span>
<span class="keyword">local</span> <span class="local-variable">reader</span>    = <span class="map"><span class="delimiter">{</span> <span class="delimiter">}</span></span>

<span class="keyword">function</span> reader.<span class="function">size</span>()
<span class="keyword">return</span> <span class="integer">-1</span>
<span class="keyword">end</span>

<span class="keyword">function</span> reader.<span class="function">read</span>(n, size)
<span class="keyword">local</span> <span class="local-variable">r</span> = reader.file:read(n * size)    

<span class="keyword">if</span> <span class="keyword">not</span> r <span class="keyword">then</span>
<span class="keyword">return</span> <span class="predefined-constant">nil</span>, <span class="integer">0</span>
<span class="keyword">end</span>

<span class="keyword">return</span> r, #r
<span class="keyword">end</span>

<span class="keyword">function</span> reader.<span class="function">write</span>(data, n, size)
<span class="keyword">local</span> <span class="local-variable">r</span> = reader.file:write(data)

<span class="keyword">if</span> <span class="keyword">not</span> r <span class="keyword">then</span>
<span class="keyword">return</span> <span class="integer">0</span>
<span class="keyword">end</span>

<span class="keyword">return</span> n * size
<span class="keyword">end</span>

<span class="keyword">function</span> reader.<span class="function">seek</span>(offset, whence)
<span class="keyword">local</span> <span class="local-variable">v</span> = <span class="predefined-constant">nil</span>

<span class="keyword">if</span> whence == SDL.rwopsSeek.Set <span class="keyword">then</span>
                v = <span class="string"><span class="delimiter">&quot;</span><span class="content">set</span><span class="delimiter">&quot;</span></span> 
<span class="keyword">elseif</span> whence == SDL.rwopsSeek.Current <span class="keyword">then</span>
                v = <span class="string"><span class="delimiter">&quot;</span><span class="content">cur</span><span class="delimiter">&quot;</span></span> 
<span class="keyword">elseif</span> whence == SDL.rwopsSeek.End <span class="keyword">then</span>
                v = <span class="string"><span class="delimiter">&quot;</span><span class="content">end</span><span class="delimiter">&quot;</span></span> 
<span class="keyword">end</span>

<span class="keyword">if</span> <span class="keyword">not</span> v <span class="keyword">then</span>
<span class="predefined">error</span>(<span class="string"><span class="delimiter">&quot;</span><span class="content">unknown whence</span><span class="delimiter">&quot;</span></span>)
<span class="keyword">end</span>

<span class="keyword">local</span> <span class="local-variable">r</span> = reader.file:seek(v, offset)

<span class="keyword">if</span> <span class="keyword">not</span> r <span class="keyword">then</span>
<span class="keyword">return</span> <span class="integer">0</span>
<span class="keyword">end</span>

<span class="keyword">return</span> r
<span class="keyword">end</span>

<span class="keyword">function</span> reader.<span class="function">close</span>()
        reader.file:close()
<span class="keyword">end</span>

reader.file = io.open(<span class="string"><span class="delimiter">&quot;</span><span class="content">mario.png</span><span class="delimiter">&quot;</span></span>, <span class="string"><span class="delimiter">&quot;</span><span class="content">r</span><span class="delimiter">&quot;</span></span>)
<span class="keyword">if</span> <span class="keyword">not</span> reader.file <span class="keyword">then</span>
<span class="comment">-- Handle your error here</span>
<span class="predefined">error</span>(<span class="string"><span class="delimiter">&quot;</span><span class="content">Failed to load</span><span class="delimiter">&quot;</span></span>)
<span class="keyword">end</span>

<span class="keyword">local</span> <span class="local-variable">rw</span> = SDL.RWCreate(reader)
</span></code></pre>