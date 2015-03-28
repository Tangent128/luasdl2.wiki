
<h1 >SDL.flags<a href="#Sdl-InitFlags_SDLflags" class="wiki-anchor">&para;</a></h1>


	<p>Enumeration table used for <a href="Sdl-init" class="wiki-page">SDL.init</a>.</p>


<h2 >Table (enumeration)<a href="#Sdl-InitFlags_Table-enumeration" class="wiki-anchor">&para;</a></h2>


<h3 >SYNOPSIS<a href="#Sdl-InitFlags_SYNOPSIS" class="wiki-anchor">&para;</a></h3>


<pre><code class="Lua syntaxhl"><span class="CodeRay">SDL.flags = <span class="map"><span class="delimiter">{</span>
    Audio,
    Events,
    Everything,
    GameController,
    Haptic,
    Joystick,
    NoParachute,
    Video
<span class="delimiter">}</span></span>
</span></code></pre>

<h3 >VALUES<a href="#Sdl-InitFlags_VALUES" class="wiki-anchor">&para;</a></h3>


	<ul>
	<li><strong>Audio</strong>, initialize the audio subsystem,</li>
		<li><strong>Events</strong>, initialize the event subsystem,</li>
		<li><strong>GameController</strong>, initialize the game controller subsystem,</li>
		<li><strong>Haptic</strong>, initialize the haptic subsystem,</li>
		<li><strong>Joystick</strong>, initialize the joystick subsystem,</li>
		<li><strong>NoParachute</strong>, do not catch fatal signals</li>
		<li><strong>Everything</strong>, initialize everything,</li>
	</ul>


<h3 >EXAMPLES<a href="#Sdl-InitFlags_EXAMPLES" class="wiki-anchor">&para;</a></h3>


<pre><code class="Lua syntaxhl"><span class="CodeRay"><span class="keyword">local</span> <span class="local-variable">ret</span>, <span class="local-variable">err</span> = SDL.init <span class="map"><span class="delimiter">{</span> SDL.init.Audio, SDL.init.Joystick <span class="delimiter">}</span></span>

<span class="keyword">if</span> <span class="keyword">not</span> ret <span class="keyword">then</span>
    <span class="predefined">error</span>(err)
<span class="keyword">end</span>
</span></code></pre>

<h3 >SEE ALSO<a href="#Sdl-InitFlags_SEE-ALSO" class="wiki-anchor">&para;</a></h3>


	<p><a href="Sdl-init" class="wiki-page">SDL.init</a></p>