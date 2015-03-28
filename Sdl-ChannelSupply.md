
<h1 >Channel:supply<a href="#Sdl-ChannelSupply_Channelsupply" class="wiki-anchor">&para;</a></h1>


	<p>Works like <a href="Sdl-ChannelPush" class="wiki-page">Channel:push</a> except that waits indefinitely until a thread get the value.</p>


<h2 >Method<a href="#Sdl-ChannelSupply_Method" class="wiki-anchor">&para;</a></h2>


<h3 >SYNOPSIS<a href="#Sdl-ChannelSupply_SYNOPSIS" class="wiki-anchor">&para;</a></h3>


<pre><code class="Lua syntaxhl"><span class="CodeRay">ret, err = <span class="keyword">function</span> Channel:<span class="function">supply</span>(value)
</span></code></pre>

<h3 >ARGUMENTS<a href="#Sdl-ChannelSupply_ARGUMENTS" class="wiki-anchor">&para;</a></h3>


	<ul>
	<li>value, the value</li>
	</ul>


<h3 >RETURNS<a href="#Sdl-ChannelSupply_RETURNS" class="wiki-anchor">&para;</a></h3>


	<ul>
	<li>ret, true on success or nil on failure</li>
		<li>err, the error message</li>
	</ul>