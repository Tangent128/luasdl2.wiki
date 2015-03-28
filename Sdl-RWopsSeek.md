
<h1 >SDL.rwopsSeek<a href="#Sdl-RWopsSeek_SDLrwopsSeek" class="wiki-anchor">&para;</a></h1>


	<p>Whence for RWops.</p>


<h2 >Enum<a href="#Sdl-RWopsSeek_Enum" class="wiki-anchor">&para;</a></h2>


<h3 >SYNOPSIS<a href="#Sdl-RWopsSeek_SYNOPSIS" class="wiki-anchor">&para;</a></h3>


<pre><code class="Lua syntaxhl"><span class="CodeRay">SDL.rwopsSeek = <span class="map"><span class="delimiter">{</span>
    Set,
    Current,
    End
<span class="delimiter">}</span></span>
</span></code></pre>

<h3 >VALUES<a href="#Sdl-RWopsSeek_VALUES" class="wiki-anchor">&para;</a></h3>


	<ul>
	<li><strong>Set</strong>, seek from beginning</li>
		<li><strong>Current</strong>, seek from current position</li>
		<li><strong>End</strong>, seek relative to the end</li>
	</ul>