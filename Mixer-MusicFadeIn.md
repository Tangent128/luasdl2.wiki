
<h1 >Music:fadeIn</h1>


<p>Fade in gradually.</p>


<h2 >Method</h2>


<h3 >SYNOPSIS</h3>


<pre><code class="Lua syntaxhl"><span class="CodeRay">ret, err = <span class="keyword">function</span> Music:<span class="function">fadeIn</span>(loops, delay, position)
</span></code></pre>

<h3 >ARGUMENTS</h3>


<ul>
<li>loops, number of iterations</li>
<li>delay, the delay to reach the full volume</li>
<li>position, (optional) if set use Mix_FadeInMusicPos</li>
</ul>


<h3 >RETURNS</h3>


<ul>
<li>ret, true on success or nil on failure</li>
<li>err, the error message</li>
</ul>