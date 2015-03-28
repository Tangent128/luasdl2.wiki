
<h1 >Channel:push<a href="#Sdl-ChannelPush_Channelpush" class="wiki-anchor">&para;</a></h1>


	<p>Push a value to the queue. This function also signals the arrival of the value to waiting threads.</p>


<h2 >Method<a href="#Sdl-ChannelPush_Method" class="wiki-anchor">&para;</a></h2>


<h3 >SYNOPSIS<a href="#Sdl-ChannelPush_SYNOPSIS" class="wiki-anchor">&para;</a></h3>


<pre><code class="Lua syntaxhl"><span class="CodeRay">ret, err = <span class="keyword">function</span> Channel:<span class="function">push</span>(value)
</span></code></pre>

<h3 >ARGUMENTS<a href="#Sdl-ChannelPush_ARGUMENTS" class="wiki-anchor">&para;</a></h3>


	<ul>
	<li>value, the value</li>
	</ul>


<h3 >RETURNS<a href="#Sdl-ChannelPush_RETURNS" class="wiki-anchor">&para;</a></h3>


	<ul>
	<li>ret, true on success or nil on failure</li>
		<li>err, the error message</li>
	</ul>