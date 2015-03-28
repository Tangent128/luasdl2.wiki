
<h1 >SDL mixer<a href="#SDL_mixer_SDL-mixer" class="wiki-anchor">&para;</a></h1>


	<p>Additional module for <a href="https://www.libsdl.org/projects/SDL_mixer/" class="external">SDL_mixer</a>.</p>


<h2 >Module<a href="#SDL_mixer_Module" class="wiki-anchor">&para;</a></h2>


<pre><code class="Lua syntaxhl"><span class="CodeRay"><span class="keyword">local</span> <span class="local-variable">mixer</span> = require <span class="string"><span class="delimiter">&quot;</span><span class="content">SDL.mixer</span><span class="delimiter">&quot;</span></span> 
</span></code></pre>

<h2 >Objects<a href="#SDL_mixer_Objects" class="wiki-anchor">&para;</a></h2>


	<table>
		<tr>
			<th>Object </th>
			<th>Description </th>
		</tr>
		<tr>
			<td> <a href="Mixer-MusicObject" class="wiki-page">Music</a> </td>
			<td> A music object </td>
		</tr>
		<tr>
			<td> <a href="Mixer-ChunkObject" class="wiki-page">Chunk</a> </td>
			<td> A chunk object </td>
		</tr>
	</table>




<h2 >Tables<a href="#SDL_mixer_Tables" class="wiki-anchor">&para;</a></h2>


	<table>
		<tr>
			<th>Table </th>
			<th>Description </th>
		</tr>
		<tr>
			<td> <a href="Mixer-Flags" class="wiki-page">mixer.flags</a> </td>
			<td> Flags for mixer </td>
		</tr>
		<tr>
			<td> <a href="Mixer-Fading" class="wiki-page">mixer.fading</a> </td>
			<td> Fading status </td>
		</tr>
		<tr>
			<td> <a href="Mixer-Type" class="wiki-page">mixer.type</a> </td>
			<td> Type of music </td>
		</tr>
	</table>




<h2 >Functions<a href="#SDL_mixer_Functions" class="wiki-anchor">&para;</a></h2>


	<table>
		<tr>
			<th>Function </th>
			<th>Description </th>
		</tr>
		<tr>
			<td> <a href="Mixer-init" class="wiki-page">mixer.init</a> </td>
			<td> Initialize the SDL_mixer module </td>
		</tr>
		<tr>
			<td> <a href="Mixer-openAudio" class="wiki-page">mixer.openAudio</a> </td>
			<td> Open an audio device </td>
		</tr>
		<tr>
			<td> <a href="Mixer-getNumChunkDecoders" class="wiki-page">mixer.getNumChunkDecoders</a> </td>
			<td> Get the number of decoders </td>
		</tr>
		<tr>
			<td> <a href="Mixer-getChunkDecoder" class="wiki-page">mixer.getChunkDecoder</a> </td>
			<td> Get a chunk decoder name </td>
		</tr>
		<tr>
			<td> <a href="Mixer-loadWAV" class="wiki-page">mixer.loadWAV</a> </td>
			<td> Load a chunk by path </td>
		</tr>
		<tr>
			<td> <a href="Mixer-loadWAV_RW" class="wiki-page">mixer.loadWAV_RW</a> </td>
			<td> Load a chunk with RWops </td>
		</tr>
		<tr>
			<td> <a href="Mixer-allocateChannels" class="wiki-page">mixer.allocateChannels</a> </td>
			<td> Prepare channels </td>
		</tr>
		<tr>
			<td> <a href="Mixer-volume" class="wiki-page">mixer.volume</a> </td>
			<td> Set or get the volume </td>
		</tr>
		<tr>
			<td> <a href="Mixer-pause" class="wiki-page">mixer.pause</a> </td>
			<td> Pause the sound system </td>
		</tr>
		<tr>
			<td> <a href="Mixer-resume" class="wiki-page">mixer.resume</a> </td>
			<td> Resume the sound </td>
		</tr>
		<tr>
			<td> <a href="Mixer-haltChannel" class="wiki-page">mixer.haltChannel</a> </td>
			<td> Halt a channel </td>
		</tr>
		<tr>
			<td> <a href="Mixer-expireChannel" class="wiki-page">mixer.expireChannel</a> </td>
			<td> Expire a channel </td>
		</tr>
		<tr>
			<td> <a href="Mixer-fadeOutChannel" class="wiki-page">mixer.fadeOutChannel</a> </td>
			<td> Fade out effect </td>
		</tr>
		<tr>
			<td> <a href="Mixer-playing" class="wiki-page">mixer.playing</a> </td>
			<td> Check if playing </td>
		</tr>
		<tr>
			<td> <a href="Mixer-paused" class="wiki-page">mixer.paused</a> </td>
			<td> Check if paused </td>
		</tr>
		<tr>
			<td> <a href="Mixer-fadingChannel" class="wiki-page">mixer.fadingChannel</a> </td>
			<td> Get the fading status </td>
		</tr>
		<tr>
			<td> <a href="Mixer-reserveChannels" class="wiki-page">mixer.reserveChannels</a> </td>
			<td> Reserve channels </td>
		</tr>
		<tr>
			<td> <a href="Mixer-groupChannel" class="wiki-page">mixer.groupChannel</a> </td>
			<td> Group channel </td>
		</tr>
		<tr>
			<td> <a href="Mixer-groupChannels" class="wiki-page">mixer.groupChannels</a> </td>
			<td> Group channels </td>
		</tr>
		<tr>
			<td> <a href="Mixer-groupCount" class="wiki-page">mixer.groupCount</a> </td>
			<td> Get the number of channels in a group </td>
		</tr>
		<tr>
			<td> <a href="Mixer-groupAvailable" class="wiki-page">mixer.groupAvailable</a> </td>
			<td> Find a channel in a group </td>
		</tr>
		<tr>
			<td> <a href="Mixer-groupOldest" class="wiki-page">mixer.groupOldest</a> </td>
			<td> Get the oldest channel </td>
		</tr>
		<tr>
			<td> <a href="Mixer-groupNewer" class="wiki-page">mixer.groupNewer</a> </td>
			<td> Get the newest channel </td>
		</tr>
		<tr>
			<td> <a href="Mixer-fadeOutGroup" class="wiki-page">mixer.fadeOutGroup</a> </td>
			<td> Fade out a group </td>
		</tr>
		<tr>
			<td> <a href="Mixer-haltGroup" class="wiki-page">mixer.haltGroup</a> </td>
			<td> Halt a group </td>
		</tr>
		<tr>
			<td> <a href="Mixer-getNumMusicDecoders" class="wiki-page">mixer.getNumMusicDecoders</a> </td>
			<td> Get the number of music decoders </td>
		</tr>
		<tr>
			<td> <a href="Mixer-getMusicDecoder" class="wiki-page">mixer.getMusicDecoder</a> </td>
			<td> Get a music decoder name </td>
		</tr>
		<tr>
			<td> <a href="Mixer-loadMUS" class="wiki-page">mixer.loadMUS</a> </td>
			<td> Load a music </td>
		</tr>
		<tr>
			<td> <a href="Mixer-closeAudio" class="wiki-page">mixer.closeAudio</a> </td>
			<td> Close the audio </td>
		</tr>
		<tr>
			<td> <a href="Mixer-quit" class="wiki-page">mixer.quit</a> </td>
			<td> Close the SDL_mixer module </td>
		</tr>
	</table>