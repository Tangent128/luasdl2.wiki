
<h1 >SDL.RWFromFile<a href="#Sdl-RWFromFile_SDLRWFromFile" class="wiki-anchor">&para;</a></h1>


	<p>Create a <a href="Sdl-RWOpsObject" class="wiki-page">RWops</a> object from a file.</p>


<h2 >Function<a href="#Sdl-RWFromFile_Function" class="wiki-anchor">&para;</a></h2>


<h3 >SYNOPSIS<a href="#Sdl-RWFromFile_SYNOPSIS" class="wiki-anchor">&para;</a></h3>


<pre><code class="Lua syntaxhl"><span class="CodeRay"><span class="keyword">function</span> SDL.<span class="function">RWFromFile</span>(path, mode)
</span></code></pre>

<h3 >ARGUMENTS<a href="#Sdl-RWFromFile_ARGUMENTS" class="wiki-anchor">&para;</a></h3>


	<ul>
	<li>path, the path to the file</li>
		<li>mode, the mode</li>
	</ul>


<h3 >RETURNS<a href="#Sdl-RWFromFile_RETURNS" class="wiki-anchor">&para;</a></h3>


	<ol>
	<li>the <a href="Sdl-RWOpsObject" class="wiki-page">RWops</a> object or nil</li>
		<li>the error message</li>
	</ol>