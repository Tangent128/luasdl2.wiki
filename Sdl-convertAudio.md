
<h1 >SDL.convertAudio<a href="#Sdl-convertAudio_SDLconvertAudio" class="wiki-anchor">&para;</a></h1>


	<p>Convert some audio data.</p>


	<p>The input table may or must have the following fields:</p>


	<ul>
	<li><strong>sourceFormat</strong>, the source format (see <a href="Sdl-AudioFormat" class="wiki-page">SDL.audioFormat</a>)</li>
		<li><strong>sourceChannels</strong>, the number of channels in source</li>
		<li><strong>sourceRate</strong>, the source frequency</li>
		<li><strong>destFormat</strong>, the destination format (see <a href="Sdl-AudioFormat" class="wiki-page">SDL.audioFormat</a>)</li>
		<li><strong>destChannels</strong>, the number of channels in destination</li>
		<li><strong>destRate</strong>, the frequency for destination</li>
		<li><strong>data</strong>, the string data</li>
	</ul>


	<p>The output table may or will have the following fields:</p>


	<ul>
	<li><strong>needed</strong>, set to true</li>
		<li><strong>sourceFormat</strong>, the source format (see <a href="Sdl-AudioFormat" class="wiki-page">SDL.audioFormat</a>)</li>
		<li><strong>destFormat</strong>, the destination format (see <a href="Sdl-AudioFormat" class="wiki-page">SDL.audioFormat</a>)</li>
		<li><strong>rateIncrement</strong>, the frequency infrement</li>
		<li><strong>lengthBuffer</strong>, the original length</li>
		<li><strong>lengthConverted</strong>, the converted length</li>
		<li><strong>lengthMult</strong>, the len_mult field</li>
		<li><strong>lengthRatio</strong>, the len_ratio field</li>
		<li><strong>data</strong>, the audio data</li>
	</ul>


<h2 >Function<a href="#Sdl-convertAudio_Function" class="wiki-anchor">&para;</a></h2>


<h3 >SYNOPSIS<a href="#Sdl-convertAudio_SYNOPSIS" class="wiki-anchor">&para;</a></h3>


<pre><code class="Lua syntaxhl"><span class="CodeRay">output, err = <span class="keyword">function</span> SDL.<span class="function">convertAudio</span>(input)
</span></code></pre>

<h3 >ARGUMENTS<a href="#Sdl-convertAudio_ARGUMENTS" class="wiki-anchor">&para;</a></h3>


	<ul>
	<li>input, the input data</li>
	</ul>


<h3 >RETURNS<a href="#Sdl-convertAudio_RETURNS" class="wiki-anchor">&para;</a></h3>


	<ul>
	<li>output, the output converted</li>
		<li>err, the error message</li>
	</ul>