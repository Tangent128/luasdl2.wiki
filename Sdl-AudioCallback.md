
<h1 >AudioCallback</h1>


<p>The audio callback is used to play sound. It is called by the SDL internal code at a specific interval. Because it runs in a different thread, it also require to be ran in a different Lua state.</p>


<p>That is, to facilitate the audio process, only a file as a callback is currently allowed. This file must <strong>return</strong> a function to be called everytime the SDL needs to play audio.</p>


<h2 >Function</h2>


<h3 >SYNOPSIS</h3>


<pre><code class="Lua syntaxhl"><span class="CodeRay">stream = <span class="keyword">function</span> <span class="function">callback</span>(length)
</span></code></pre>

<h3 >ARGUMENTS</h3>


<ul>
<li>length, the length of data to play</li>
</ul>


<h3 >RETURNS</h3>


<ul>
<li>stream, return the data to be played or nil for silence</li>
</ul>


<h3 >EXAMPLE</h3>


<ul>
<li><a href="/projects/luasdl2/repository/entry/examples/audio/audio.lua" class="source">source:examples/audio/audio.lua</a></li>
<li><a href="/projects/luasdl2/repository/entry/examples/audio/audio-processor.lua" class="source">source:examples/audio/audio-processor.lua</a></li>
</ul>