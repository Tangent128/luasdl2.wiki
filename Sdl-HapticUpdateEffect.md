
<h1 >Haptic:updateEffect</h1>


<p>Update an existing effect.</p>


<h2 >Method</h2>


<h3 >SYNOPSIS</h3>


<pre><code class="Lua syntaxhl"><span class="CodeRay">ret, err = <span class="keyword">function</span> Haptic:<span class="function">updateEffect</span>(id, e)
</span></code></pre>

<h3 >ARGUMENTS</h3>


<ul>
<li>id, the effect id to change</li>
<li>e, the effect (see <a href="Sdl-HapticEffect" class="wiki-page">HapticEffect</a>)</li>
</ul>


<h3 >RETURNS</h3>


<ul>
<li>ret, true on success or nil on failure</li>
<li>err, the error message</li>
</ul>