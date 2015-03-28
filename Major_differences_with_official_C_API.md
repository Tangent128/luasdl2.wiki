
<h1 >Major differences with official C API<a href="#Major_differences_with_official_C_API_Major-differences-with-official-C-API" class="wiki-anchor">&para;</a></h1>


	<p>Lua-SDL2 has some differences with the official SDL-2.0 C API.</p>


	<p>First, it uses object orientation for many structures. But some limitations of Lua also needs to implement the binding differently.</p>


	<ul>
	<li>All functions start with a lower case, as it is the most common convention in Lua (e.g SDL.createWindow)</li>
		<li>The threads are implemented in separate Lua state (requires <a href="Sdl-category-channels" class="wiki-page">Channels</a> to share data)</li>
		<li>Some functions may have the same signature and different arguments (to mimick overload)</li>
	</ul>