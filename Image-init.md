
<h1 >image.init</h1>


<p>Initialize SDL_image module.</p>


<h2 >Function</h2>


<h3 >SYNOPSIS</h3>


<pre><code class="Lua syntaxhl"><span class="CodeRay">flags, ret, err = <span class="keyword">function</span> image.<span class="function">init</span>(flags)
</span></code></pre>

<h3 >ARGUMENTS</h3>


<ul>
<li>flags, the flags (see <a href="Image-Flags" class="wiki-page">image.flags</a>)</li>
</ul>


<h3 >RETURNS</h3>


<ul>
<li>flags, the same table as arguments on success or a new one with the flags initialized (see <a href="Image-Flags" class="wiki-page">image.flags</a>)</li>
<li>ret, true on success or nil on failure</li>
<li>err, the error message</li>
</ul>