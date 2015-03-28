
<h1 >SDL.initSubSystem</h1>


<p>Works like <a href="Sdl-init" class="wiki-page">SDL.init</a> but bypasses some internal checks.</p>


<h2 >Function</h2>


<h3 >SYNOPSIS</h3>


<pre><code class="Lua syntaxhl"><span class="CodeRay">ret, err = <span class="keyword">function</span> SDL.<span class="function">initSubSystem</span>(flags)
</span></code></pre>

<h3 >ARGUMENTS</h3>


<ul>
<li>flags, the flags (see <a href="Sdl-InitFlags" class="wiki-page">SDL.flags</a>)</li>
</ul>


<h3 >RETURNS</h3>


<ul>
<li>ret, true or nil on failure</li>
<li>err, the error message</li>
</ul>


<h3 >SEE ALSO</h3>


<p><a href="Sdl-init" class="wiki-page">SDL.init</a></p>