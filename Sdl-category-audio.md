
<h1 >Audio<a href="#Sdl-category-audio_Audio" class="wiki-anchor">&para;</a></h1>


	<p>The audio API is designed a bit differently than SDL's one. The audio callback runs in a separate thread which makes hard to share data between the audio callback and the host program.</p>


	<p>This API is very complex and you may prefer using <a href="SDL_mixer" class="wiki-page">SDL_mixer</a> instead.</p>


<h2 >Objects<a href="#Sdl-category-audio_Objects" class="wiki-anchor">&para;</a></h2>


	<table>
		<tr>
			<th>Object </th>
			<th>Description </th>
		</tr>
		<tr>
			<td> <a href="Sdl-AudioDevice" class="wiki-page">AudioDevice</a> </td>
			<td> The audio device </td>
		</tr>
	</table>




<h2 >Types<a href="#Sdl-category-audio_Types" class="wiki-anchor">&para;</a></h2>


	<table>
		<tr>
			<th>Type </th>
			<th>Description </th>
		</tr>
		<tr>
			<td> <a href="Sdl-AudioCallback" class="wiki-page">AudioCallback</a> </td>
			<td> The audio callback </td>
		</tr>
		<tr>
			<td> <a href="Sdl-WAV" class="wiki-page">WAV</a> </td>
			<td> A wav file description </td>
		</tr>
	</table>




<h2 >Tables<a href="#Sdl-category-audio_Tables" class="wiki-anchor">&para;</a></h2>


	<table>
		<tr>
			<th>Table </th>
			<th>Description </th>
		</tr>
		<tr>
			<td> <a href="Sdl-AudioFormat" class="wiki-page">SDL.audioFormat</a> </td>
			<td> The audio format </td>
		</tr>
		<tr>
			<td> <a href="Sdl-AudioStatus" class="wiki-page">SDL.audioStatus</a> </td>
			<td> The audio status </td>
		</tr>
	</table>




<h2 >Functions<a href="#Sdl-category-audio_Functions" class="wiki-anchor">&para;</a></h2>


	<table>
		<tr>
			<th>Function </th>
			<th>Description </th>
		</tr>
		<tr>
			<td> <a href="Sdl-audioInit" class="wiki-page">SDL.audioInit</a> </td>
			<td> Initialize the audio system </td>
		</tr>
		<tr>
			<td> <a href="Sdl-audioQuit" class="wiki-page">SDL.audioQuit</a> </td>
			<td> Close the audio system </td>
		</tr>
		<tr>
			<td> <a href="Sdl-convertAudio" class="wiki-page">SDL.convertAudio</a> </td>
			<td> Convert audio data </td>
		</tr>
		<tr>
			<td> <a href="Sdl-getAudioDeviceName" class="wiki-page">SDL.getAudioDeviceName</a> </td>
			<td> Get an audio device name </td>
		</tr>
		<tr>
			<td> <a href="Sdl-getAudioDriver" class="wiki-page">SDL.getAudioDriver</a> </td>
			<td> Get a SDL audio driver name </td>
		</tr>
		<tr>
			<td> <a href="Sdl-getAudioStatus" class="wiki-page">SDL.getAudioStatus</a> </td>
			<td> Get the audio status </td>
		</tr>
		<tr>
			<td> <a href="Sdl-getCurrentAudioDriver" class="wiki-page">SDL.getCurrentAudioDriver</a> </td>
			<td> get the current audio driver name </td>
		</tr>
		<tr>
			<td> <a href="Sdl-getNumAudioDevices" class="wiki-page">SDL.getNumAudioDevices</a> </td>
			<td> Get the number of audio devices </td>
		</tr>
		<tr>
			<td> <a href="Sdl-getNumAudioDrivers" class="wiki-page">SDL.getNumAudioDrivers</a> </td>
			<td> Get the number of audio drivers </td>
		</tr>
		<tr>
			<td> <a href="Sdl-loadWAV" class="wiki-page">SDL.loadWAV</a> </td>
			<td> Load a WAV file </td>
		</tr>
		<tr>
			<td> <a href="Sdl-loadWAV_RW" class="wiki-page">SDL.loadWAV_RW</a> </td>
			<td> Load a wav file from a RWops </td>
		</tr>
		<tr>
			<td> <a href="Sdl-mixAudio" class="wiki-page">SDL.mixAudio</a> </td>
			<td> Mix some audio </td>
		</tr>
		<tr>
			<td> <a href="Sdl-mixAudioFormat" class="wiki-page">SDL.mixAudioFormat</a> </td>
			<td> Mix some audio with a format </td>
		</tr>
		<tr>
			<td> <a href="Sdl-openAudio" class="wiki-page">SDL.openAudio</a> </td>
			<td> Open the audio </td>
		</tr>
		<tr>
			<td> <a href="Sdl-openAudioDevice" class="wiki-page">SDL.openAudioDevice</a> </td>
			<td> open an audio device </td>
		</tr>
	</table>