
<h1 >API Reference<a href="#API_Reference_API-Reference" class="wiki-anchor">&para;</a></h1>


	<p>The following categories are the available group of SDL functions. They all belong to the SDL module.</p>


<h2 >Module<a href="#API_Reference_Module" class="wiki-anchor">&para;</a></h2>


<pre><code class="Lua syntaxhl"><span class="CodeRay"><span class="keyword">local</span> <span class="local-variable">SDL</span> = require <span class="string"><span class="delimiter">&quot;</span><span class="content">SDL</span><span class="delimiter">&quot;</span></span> 
</span></code></pre>

<h2 >Categories<a href="#API_Reference_Categories" class="wiki-anchor">&para;</a></h2>


<h3 >Basics<a href="#API_Reference_Basics" class="wiki-anchor">&para;</a></h3>


	<table>
		<tr>
			<th>Category </th>
			<th>Description </th>
		</tr>
		<tr>
			<td> <a href="Sdl-category-initialization" class="wiki-page">Initialization</a> </td>
			<td> Initialize SDL and its modules </td>
		</tr>
		<tr>
			<td> <a href="Sdl-category-error" class="wiki-page">Errors</a> </td>
			<td> Error management and reporting </td>
		</tr>
		<tr>
			<td> <a href="Sdl-category-logging" class="wiki-page">Logging</a> </td>
			<td> Logging functions </td>
		</tr>
		<tr>
			<td> <a href="Sdl-category-hints" class="wiki-page">Hints</a> </td>
			<td> Hints </td>
		</tr>
	</table>




<h3 >Video and display<a href="#API_Reference_Video-and-display" class="wiki-anchor">&para;</a></h3>


	<table>
		<tr>
			<th>Category </th>
			<th>Description </th>
		</tr>
		<tr>
			<td> <a href="Sdl-category-display" class="wiki-page">Display</a> </td>
			<td> Display management </td>
		</tr>
		<tr>
			<td> <a href="Sdl-category-window" class="wiki-page">Window</a> </td>
			<td> Window management </td>
		</tr>
		<tr>
			<td> <a href="Sdl-category-texture" class="wiki-page">Texture</a> </td>
			<td> Texture creation and manipulation </td>
		</tr>
		<tr>
			<td> <a href="Sdl-category-surface" class="wiki-page">Surface</a> </td>
			<td> Surface object </td>
		</tr>
		<tr>
			<td> <a href="Sdl-category-renderer" class="wiki-page">Renderer</a> </td>
			<td> Renderer management </td>
		</tr>
		<tr>
			<td> <a href="Sdl-category-gl" class="wiki-page">GL</a> </td>
			<td> OpenGL management </td>
		</tr>
	</table>




<h3 >System and filesystem<a href="#API_Reference_System-and-filesystem" class="wiki-anchor">&para;</a></h3>


	<table>
		<tr>
			<th>Category </th>
			<th>Description </th>
		</tr>
		<tr>
			<td> <a href="Sdl-category-platform" class="wiki-page">Platform</a> </td>
			<td> Platform inspection </td>
		</tr>
		<tr>
			<td> <a href="Sdl-category-power" class="wiki-page">Power</a> </td>
			<td> Power management </td>
		</tr>
		<tr>
			<td> <a href="Sdl-category-rwops" class="wiki-page">RWops</a> </td>
			<td> Portable file management </td>
		</tr>
		<tr>
			<td> <a href="Sdl-category-filesystem" class="wiki-page">Filesystem</a> </td>
			<td> File system </td>
		</tr>
	</table>




<h3 >Threading<a href="#API_Reference_Threading" class="wiki-anchor">&para;</a></h3>


	<table>
		<tr>
			<th>Category </th>
			<th>Description </th>
		</tr>
		<tr>
			<td> <a href="Sdl-category-thread" class="wiki-page">Threads</a> </td>
			<td> Threads </td>
		</tr>
		<tr>
			<td> <a href="Sdl-category-channels" class="wiki-page">Channels</a> </td>
			<td> Per thread messages </td>
		</tr>
		<tr>
			<td> <a href="Sdl-category-timer" class="wiki-page">Timer</a> </td>
			<td> Timers </td>
		</tr>
	</table>




<h3 >Audio<a href="#API_Reference_Audio" class="wiki-anchor">&para;</a></h3>


	<table>
		<tr>
			<th>Category </th>
			<th>Description </th>
		</tr>
		<tr>
			<td> <a href="Sdl-category-audio" class="wiki-page">Audio</a> </td>
			<td> Audio management </td>
		</tr>
	</table>




<h3 >Input and events<a href="#API_Reference_Input-and-events" class="wiki-anchor">&para;</a></h3>


	<table>
		<tr>
			<th>Category </th>
			<th>Description </th>
		</tr>
		<tr>
			<td> <a href="Sdl-category-event" class="wiki-page">Events</a> </td>
			<td> General events functions </td>
		</tr>
		<tr>
			<td> <a href="Sdl-category-mouse" class="wiki-page">Mouse</a> </td>
			<td> Mouse handling </td>
		</tr>
		<tr>
			<td> <a href="Sdl-category-keyboard" class="wiki-page">Keyboard</a> </td>
			<td> Keyboard handling and input </td>
		</tr>
		<tr>
			<td> <a href="Sdl-category-joystick" class="wiki-page">Joystick</a> </td>
			<td> Joystick input </td>
		</tr>
		<tr>
			<td> <a href="Sdl-category-haptic" class="wiki-page">Haptic</a> </td>
			<td> Force feedback support </td>
		</tr>
	</table>




<h3 >Geometry and basic types<a href="#API_Reference_Geometry-and-basic-types" class="wiki-anchor">&para;</a></h3>


	<table>
		<tr>
			<th>Category </th>
			<th>Description </th>
		</tr>
		<tr>
			<td> <a href="Sdl-category-rectangle" class="wiki-page">Rectangle</a> </td>
			<td> How to manage SDL_Rect </td>
		</tr>
		<tr>
			<td> <a href="Sdl-category-color" class="wiki-page">Color</a> </td>
			<td> How to deal with colors </td>
		</tr>
		<tr>
			<td> <a href="Sdl-category-point" class="wiki-page">Point</a></td>
			<td> How to use points </td>
		</tr>
		<tr>
			<td> <a href="Sdl-category-line" class="wiki-page">Line</a> </td>
			<td> Line management </td>
		</tr>
	</table>