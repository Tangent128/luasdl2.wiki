
<h1 >Channels<a href="#Sdl-category-channels_Channels" class="wiki-anchor">&para;</a></h1>


	<p>The channel API is a Lua-SDL2 specific API, it does not exist in SDL. It has been designed to allow user to pass data between threads.</p>


	<p>The following types may be passed from channels functions:</p>


	<ul>
	<li>boolean,</li>
		<li>string,</li>
		<li>number,</li>
		<li>tables (nested tables allowed)</li>
	</ul>


<h2 >Objects<a href="#Sdl-category-channels_Objects" class="wiki-anchor">&para;</a></h2>


	<table>
		<tr>
			<th>Object </th>
			<th>Description </th>
		</tr>
		<tr>
			<td> <a href="Sdl-ChannelObject" class="wiki-page">Channel</a> </td>
			<td> The channel object </td>
		</tr>
	</table>




<h2 >Functions<a href="#Sdl-category-channels_Functions" class="wiki-anchor">&para;</a></h2>


	<table>
		<tr>
			<th>Function </th>
			<th>Description </th>
		</tr>
		<tr>
			<td> <a href="Sdl-getChannel" class="wiki-page">SDL.getChannel</a> </td>
			<td> Get or create a channel object </td>
		</tr>
	</table>