
<h1 >SDL.getChannel</h1>


<p>Get a channel. Creates it if does not exist.</p>


<h2 >Function</h2>


<h3 >SYNOPSIS</h3>


<pre><code class="Lua syntaxhl"><span class="CodeRay">channel, err = <span class="keyword">function</span> SDL.<span class="function">getChannel</span>(name)
</span></code></pre>

<h3 >ARGUMENTS</h3>


<ul>
<li>name, the channel name</li>
</ul>


<h3 >RETURNS</h3>


<ul>
<li>channel, the channel object or nil on failure (see <a href="Sdl-ChannelObject" class="wiki-page">Channel</a>)</li>
<li>err, the error message</li>
</ul>