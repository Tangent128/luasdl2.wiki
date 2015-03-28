
<h1 >Supported features<a href="#Supported_features_Supported-features" class="wiki-anchor">&para;</a></h1>


	<p>Lua-SDL2 tries to be as close as possible to the C API. However, it uses object orientation whenever possible, e.g SDL_Texture, SDL_Window and such.</p>


	<p>The following list is <strong>not</strong> implemented in Lua-SDL2:</p>


	<ul>
	<li>Shared library loader, with Lua, it does not really make sense</li>
		<li>Atomic operations (see <a href="Major_differences_with_official_C_API" class="wiki-page">Major differences with official C API</a>)</li>
	</ul>


<h2 >Lua versions<a href="#Supported_features_Lua-versions" class="wiki-anchor">&para;</a></h2>


	<p>Lua-SDL2 has been tested on the following Lua versions:</p>


	<ul>
	<li>LuaJIT</li>
	<li>Lua 5.1</li>
	<li>Lua 5.2</li>
	<li>Lua 5.3</li>
	</ul>


	<p><ins>Note</ins>: Lua-SDL does not set any globals, you must use the returned value of <a href="http://www.lua.org/manual/5.2/manual.html#pdf-require" class="external">require</a>.</p>