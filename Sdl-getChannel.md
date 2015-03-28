
<h1 >SDL.getChannel<a href="#Sdl-getChannel_SDLgetChannel" class="wiki-anchor">&para;</a></h1>


	<p>Get a channel. Creates it if does not exist.</p>


<h2 >Function<a href="#Sdl-getChannel_Function" class="wiki-anchor">&para;</a></h2>


<h3 >SYNOPSIS<a href="#Sdl-getChannel_SYNOPSIS" class="wiki-anchor">&para;</a></h3>


<pre><code class="Lua syntaxhl"><span class="CodeRay">channel, err = <span class="keyword">function</span> SDL.<span class="function">getChannel</span>(name)
</span></code></pre>

<h3 >ARGUMENTS<a href="#Sdl-getChannel_ARGUMENTS" class="wiki-anchor">&para;</a></h3>


	<ul>
	<li>name, the channel name</li>
	</ul>


<h3 >RETURNS<a href="#Sdl-getChannel_RETURNS" class="wiki-anchor">&para;</a></h3>


	<ul>
	<li>channel, the channel object or nil on failure (see <a href="Sdl-ChannelObject" class="wiki-page">Channel</a>)</li>
		<li>err, the error message</li>
	</ul>