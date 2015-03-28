
<h1 >Thread<a href="#Sdl-category-thread_Thread" class="wiki-anchor">&para;</a></h1>


	<p>The threading API is very specific to Lua-SDL2. Because Lua is not really thread safe, a thread is created within a new Lua context and does not share any data nor functions from the parent process.</p>


<h2 >Objects<a href="#Sdl-category-thread_Objects" class="wiki-anchor">&para;</a></h2>


	<table>
		<tr>
			<th>Object </th>
			<th>Description </th>
		</tr>
		<tr>
			<td> <a href="Sdl-ThreadObject" class="wiki-page">Thread</a> </td>
			<td> The thread object </td>
		</tr>
	</table>




<h2 >Functions<a href="#Sdl-category-thread_Functions" class="wiki-anchor">&para;</a></h2>


	<table>
		<tr>
			<th>Function </th>
			<th>Description </th>
		</tr>
		<tr>
			<td> <a href="Sdl-createThread" class="wiki-page">SDL.createThread</a> </td>
			<td> Create a thread </td>
		</tr>
	</table>