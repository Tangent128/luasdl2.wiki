
<h1 >Building from sources<a href="#Building_from_sources_Building-from-sources" class="wiki-anchor">&para;</a></h1>


	<ul class="toc right"><li><a href="#Building_from_sources_Building-from-sources">Building from sources</a><ul><li><a href="#Building_from_sources_Requirements">Requirements</a></li><li><a href="#Building_from_sources_Installation">Installation</a></li><li><a href="#Building_from_sources_Customizing-the-build">Customizing the build</a><ul><li><a href="#Building_from_sources_Disable-SDL_mixer">Disable SDL_mixer</a></li><li><a href="#Building_from_sources_Disable-SDL_ttf">Disable SDL_ttf</a></li><li><a href="#Building_from_sources_Disable-SDL_net">Disable SDL_net</a></li><li><a href="#Building_from_sources_Disable-SDL_image">Disable SDL_image</a></li><li><a href="#Building_from_sources_Disable-installation-of-examples">Disable installation of examples</a></li><li><a href="#Building_from_sources_Change-the-installation-of-libraries">Change the installation of libraries</a></li><li><a href="#Building_from_sources_Change-the-installation-directory-of-examples">Change the installation directory of examples</a></li><li><a href="#Building_from_sources_Changing-the-Lua-version">Changing the Lua version</a></li></ul></li></ul></li></ul>


	<p>Lua-SDL2 installation guide.</p>


<h2 >Requirements<a href="#Building_from_sources_Requirements" class="wiki-anchor">&para;</a></h2>


	<ul>
	<li>Lua (<a class="external" href="http://lua.org">http://lua.org</a>), mandatory (Lua 5.1, LuaJIT, Lua 5.2, or Lua 5.3)</li>
		<li>SDL 2.0.1+ (<a class="external" href="http://libsdl.org">http://libsdl.org</a>), mandatory</li>
		<li>CMake (<a class="external" href="http://cmake.org">http://cmake.org</a>), for building only</li>
	</ul>


	<p>And optional libraries for the official SDL modules:</p>


	<ul>
	<li>SDL_mixer (<a class="external" href="http://www.libsdl.org/projects/SDL_mixer">http://www.libsdl.org/projects/SDL_mixer</a>)</li>
		<li>SDL_ttf (<a class="external" href="http://www.libsdl.org/projects/SDL_ttf">http://www.libsdl.org/projects/SDL_ttf</a>)</li>
		<li>SDL_net (<a class="external" href="http://www.libsdl.org/projects/SDL_net">http://www.libsdl.org/projects/SDL_net</a>)</li>
		<li>SDL_image (<a class="external" href="http://www.libsdl.org/projects/SDL_image">http://www.libsdl.org/projects/SDL_image</a>)</li>
	</ul>


<h2 >Installation<a href="#Building_from_sources_Installation" class="wiki-anchor">&para;</a></h2>


	<p>Take care to substitute version with the current Lua-SDL2 version.</p>


<pre>
$ tar xvzf Lua-SDL2-version.tar.gz
$ cd Lua-SDL2-version
$ mkdir _build_
$ cd _build_
$ cmake ..
$ make
# make install
</pre>

<h2 >Customizing the build<a href="#Building_from_sources_Customizing-the-build" class="wiki-anchor">&para;</a></h2>


	<p>Several options are available. The following commands are expected to be ran in the <em>build</em> directory created above.</p>


<h3 >Disable SDL_mixer<a href="#Building_from_sources_Disable-SDL_mixer" class="wiki-anchor">&para;</a></h3>


<pre>
$ cmake .. -DWITH_MIXER=Off
</pre>

<h3 >Disable SDL_ttf<a href="#Building_from_sources_Disable-SDL_ttf" class="wiki-anchor">&para;</a></h3>


<pre>
$ cmake .. -DWITH_TTF=Off
</pre>

<h3 >Disable SDL_net<a href="#Building_from_sources_Disable-SDL_net" class="wiki-anchor">&para;</a></h3>


<pre>
$ cmake .. -DWITH_NET=Off
</pre>

<h3 >Disable SDL_image<a href="#Building_from_sources_Disable-SDL_image" class="wiki-anchor">&para;</a></h3>


<pre>
$ cmake .. -DWITH_IMAGE=Off
</pre>

<h3 >Disable installation of examples<a href="#Building_from_sources_Disable-installation-of-examples" class="wiki-anchor">&para;</a></h3>


<pre>
$ cmake .. -DWITH_DOCS=Off
</pre>

<h3 >Change the installation path of libraries<a href="#Building_from_sources_Change-the-installation-of-libraries" class="wiki-anchor">&para;</a></h3>


<pre>
$ cmake .. -DLUA_LIBDIR=/path/to/install/libraries
</pre>

	<p>Note that this is relative to CMAKE_INSTALL_PREFIX.</p>

<h3 >Change the installation directory of examples<a href="#Building_from_sources_Change-the-installation-directory-of-examples" class="wiki-anchor">&para;</a></h3>


<pre>
$ cmake .. -DWITH_DOCSDIR=/path/to/install/examples
</pre>

	<p>Note that this is relative to CMAKE_INSTALL_PREFIX.</p>

<h3 >Changing the Lua version<a href="#Building_from_sources_Changing-the-Lua-version" class="wiki-anchor">&para;</a></h3>


	<p>You can change the Lua version by setting the <code>WITH_LUAVER</code> CMake variable; supported values are:</p>


	<ul>
	<li><strong>53</strong>, Lua 5.3</li>
	<li><strong>52</strong>, Lua 5.2 (default)</li>
	<li><strong>51</strong>, Lua 5.1</li>
	<li><strong>JIT</strong>, LuaJIT</li>
	</ul>


<pre>
$ cmake .. -DWITH_LUAVER=JIT
</pre>

	<p>It is sometimes useful to explicitly specify the path to the selected Lua version's include and library directories. The variables to set depend on the configured version:</p>

<pre>
$ cmake .. -DWITH_LUAVER=53 -DLUA53_INCLUDE_DIR=/path/to/headers/
</pre>
<pre>
$ cmake .. -DWITH_LUAVER=52 -DLUA52_INCLUDE_DIR=/path/to/headers/
</pre>
<pre>
$ cmake .. -DWITH_LUAVER=51 -DLUA_INCLUDE_DIR=/path/to/headers/
</pre>
<pre>
$ cmake .. -DWITH_LUAVER=JIT -DLUAJIT_INCLUDE_DIR=/path/to/headers/
</pre>

	<p>Also note that the include directory should be the one directly containing the headers. We <code>#include &lt;lua.h&gt;</code>, not <code>#include &lt;lua/lua.h&gt;</code>.</p>
