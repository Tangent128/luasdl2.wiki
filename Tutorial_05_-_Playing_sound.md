
<h1 >Tutorial 05 - Playing sound<a href="#Tutorial_05_-_Playing_sound_Tutorial-05-Playing-sound" class="wiki-anchor">&para;</a></h1>


	<ul class="toc right"><li><a href="#Tutorial_05_-_Playing_sound_Tutorial-05-Playing-sound">Tutorial 05 - Playing sound</a><ul><li><a href="#Tutorial_05_-_Playing_sound_Loading-SDL_mixer">Loading SDL_mixer</a></li><li><a href="#Tutorial_05_-_Playing_sound_Initialize-SDL_mixer">Initialize SDL_mixer</a></li><li><a href="#Tutorial_05_-_Playing_sound_Load-the-sound">Load the sound</a></li><li><a href="#Tutorial_05_-_Playing_sound_Play-the-sound">Play the sound</a></li><li><a href="#Tutorial_05_-_Playing_sound_Full-example">Full example</a></li></ul></li></ul>


	<p>Playing sound is very easy with the <a href="SDL_mixer" class="wiki-page">SDL_mixer</a> API.</p>


<h2 >Loading SDL_mixer<a href="#Tutorial_05_-_Playing_sound_Loading-SDL_mixer" class="wiki-anchor">&para;</a></h2>


	<p>Just like other additional modules, SDL_mixer must be loaded separately.</p>


<pre><code class="Lua syntaxhl"><span class="CodeRay"><span class="keyword">local</span> <span class="local-variable">mixer</span> = require <span class="string"><span class="delimiter">&quot;</span><span class="content">SDL.mixer</span><span class="delimiter">&quot;</span></span> 
</span></code></pre>

<h2 >Initialize SDL_mixer<a href="#Tutorial_05_-_Playing_sound_Initialize-SDL_mixer" class="wiki-anchor">&para;</a></h2>


	<p>Open the audio device with standard defaults.</p>


<pre><code class="Lua syntaxhl"><span class="CodeRay"><span class="keyword">local</span> <span class="local-variable">ret</span>, <span class="local-variable">err</span> = mixer.openAudio(<span class="integer">44100</span>, SDL.audioFormat.S16, <span class="integer">2</span>, <span class="integer">1024</span>)

<span class="keyword">if</span> <span class="keyword">not</span> ret <span class="keyword">then</span>
    <span class="predefined">error</span>(err)
<span class="keyword">end</span>
</span></code></pre>

<h2 >Load the sound<a href="#Tutorial_05_-_Playing_sound_Load-the-sound" class="wiki-anchor">&para;</a></h2>


	<p>Now we can load a chunk and play it to the first channel.</p>


<pre><code class="Lua syntaxhl"><span class="CodeRay"><span class="keyword">local</span> <span class="local-variable">sound</span> = mixer.loadWAV(<span class="string"><span class="delimiter">&quot;</span><span class="content">gun.wav</span><span class="delimiter">&quot;</span></span>)

<span class="keyword">if</span> <span class="keyword">not</span> sound <span class="keyword">then</span>
    <span class="predefined">error</span>(err)
<span class="keyword">end</span>
</span></code></pre>

<h2 >Play the sound<a href="#Tutorial_05_-_Playing_sound_Play-the-sound" class="wiki-anchor">&para;</a></h2>


	<p>Play the sound on the first channel.</p>


<pre><code class="Lua syntaxhl"><span class="CodeRay">sound:playChannel(<span class="integer">1</span>)

<span class="comment">-- Let the sound play</span>
SDL.delay(<span class="integer">5000</span>)
</span></code></pre>

<h2 >Full example<a href="#Tutorial_05_-_Playing_sound_Full-example" class="wiki-anchor">&para;</a></h2>


	<p>Download <a href="05-sound.tgz" class="attachment">05-sound.tgz</a></p>