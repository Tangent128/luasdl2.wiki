
<h1 >SDL.rwopsType<a href="#Sdl-RWopsType_SDLrwopsType" class="wiki-anchor">&para;</a></h1>


	<p>The type of RWops.</p>


<h2 >Enum<a href="#Sdl-RWopsType_Enum" class="wiki-anchor">&para;</a></h2>


<h3 >SYNOPSIS<a href="#Sdl-RWopsType_SYNOPSIS" class="wiki-anchor">&para;</a></h3>


<pre><code class="Lua syntaxhl"><span class="CodeRay">SDL.rwopsType = <span class="map"><span class="delimiter">{</span>
    Unknown,
    WinFile,
    StdFile,
    JNIFile,
    Memory,
    MemoryRO
<span class="delimiter">}</span></span>
</span></code></pre>

<h3 >VALUES<a href="#Sdl-RWopsType_VALUES" class="wiki-anchor">&para;</a></h3>


	<ul>
	<li><strong>Unknown</strong>, custom RWops</li>
		<li><strong>WinFile</strong>, Windows file handle</li>
		<li><strong>StdFile</strong>, C FILE *</li>
		<li><strong>JNIFile</strong>, Android asset</li>
		<li><strong>Memory</strong>, memory</li>
		<li><strong>MemoryRO</strong>, memory read only</li>
	</ul>