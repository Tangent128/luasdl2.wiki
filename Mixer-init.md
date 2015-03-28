
<h1 >mixer.init</h1>


<p>Initialize the module.</p>


<h2 >Function</h2>


<h3 >SYNOPSIS</h3>


<pre><code class="Lua syntaxhl"><span class="CodeRay">flags, ret, err = <span class="keyword">function</span> mixer.<span class="function">init</span>(flags)
</span></code></pre>

<h3 >ARGUMENTS</h3>


<ul>
<li>flags, the flags (see <a href="Mixer-Flags" class="wiki-page">mixer.flags</a>)</li>
</ul>


<h3 >RETURNS</h3>


<ul>
<li>flags, the same table if everything was initialized, a modified one with flags initialized (see <a href="Mixer-Flags" class="wiki-page">mixer.flags</a>)</li>
<li>ret, true on success or nil on failure</li>
<li>err, the error message</li>
</ul>