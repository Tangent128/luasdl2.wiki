
<h1 >Haptic:effectSupported</h1>


<p>Check if an effect is supported.</p>


<h2 >Method</h2>


<h3 >SYNOPSIS</h3>


<pre><code class="Lua syntaxhl"><span class="CodeRay">ret, err = <span class="keyword">function</span> Haptic:<span class="function">effectSupported</span>(effect)
</span></code></pre>

<h3 >ARGUMENTS</h3>


<ul>
<li>effect, the effect (see <a href="Sdl-HapticEffect" class="wiki-page">HapticEffect</a>)</li>
</ul>


<h3 >RETURNS</h3>


<ul>
<li>ret, true or false for supported status or nil on failure</li>
<li>err, the error message</li>
</ul>