
<h1 >SDL.createThread<a href="#Sdl-createThread_SDLcreateThread" class="wiki-anchor">&para;</a></h1>


	<p>Create a separate thread of execution. It is highly recommended to not discard the value of the function and to wait the thread before exiting.</p>


	<p>You can pass optional parameters to the thread source except userdata and functions.</p>


<h2 >Function<a href="#Sdl-createThread_Function" class="wiki-anchor">&para;</a></h2>


<h3 >SYNOPSIS<a href="#Sdl-createThread_SYNOPSIS" class="wiki-anchor">&para;</a></h3>


<pre><code class="Lua syntaxhl"><span class="CodeRay"><span class="keyword">function</span> SDL.<span class="function">createThread</span>(name, path, ...)
</span></code></pre>

<h3 >ARGUMENTS<a href="#Sdl-createThread_ARGUMENTS" class="wiki-anchor">&para;</a></h3>


	<ul>
	<li>name, the thread name as a string</li>
		<li>path, the path to the file</li>
		<li>..., the optional arguments passed to the file</li>
	</ul>


<h3 >RETURNS<a href="#Sdl-createThread_RETURNS" class="wiki-anchor">&para;</a></h3>


	<ul>
	<li>a <a href="Sdl-ThreadObject" class="wiki-page">Thread</a> object or nil</li>
		<li>the error message</li>
	</ul>


<h3 >EXAMPLES<a href="#Sdl-createThread_EXAMPLES" class="wiki-anchor">&para;</a></h3>


<pre><code class="Lua syntaxhl"><span class="CodeRay"><span class="keyword">local</span> <span class="local-variable">t</span> = SDL.createThread(<span class="string"><span class="delimiter">&quot;</span><span class="content">name</span><span class="delimiter">&quot;</span></span>, <span class="string"><span class="delimiter">&quot;</span><span class="content">drawing.lua</span><span class="delimiter">&quot;</span></span>)
</span></code></pre>

<h2 >Function<a href="#Sdl-createThread_Function-2" class="wiki-anchor">&para;</a></h2>


<h3 >SYNOPSIS<a href="#Sdl-createThread_SYNOPSIS-2" class="wiki-anchor">&para;</a></h3>


<pre><code class="Lua syntaxhl"><span class="CodeRay"><span class="keyword">function</span> SDL.<span class="function">createThread</span>(name, func, ...)
</span></code></pre>

<h3 >ARGUMENTS<a href="#Sdl-createThread_ARGUMENTS-2" class="wiki-anchor">&para;</a></h3>


	<ul>
	<li>name, the thread name as a string</li>
		<li>func, the function to be called</li>
		<li>..., the optional arguments passed to the file</li>
	</ul>


<h3 >RETURNS<a href="#Sdl-createThread_RETURNS-2" class="wiki-anchor">&para;</a></h3>


	<ul>
	<li>a <a href="Sdl-ThreadObject" class="wiki-page">Thread</a> object or nil</li>
		<li>the error message</li>
	</ul>


<h3 >EXAMPLES<a href="#Sdl-createThread_EXAMPLES-2" class="wiki-anchor">&para;</a></h3>


<pre><code class="Lua syntaxhl"><span class="CodeRay"><span class="keyword">local</span> <span class="keyword">function</span> <span class="function">job</span>()
    <span class="keyword">while</span> <span class="predefined-constant">true</span> <span class="keyword">do</span>
        <span class="predefined">print</span>(<span class="string"><span class="delimiter">&quot;</span><span class="content">...</span><span class="delimiter">&quot;</span></span>)
    <span class="keyword">end</span>
<span class="keyword">end</span>

<span class="keyword">local</span> <span class="local-variable">t</span> = SDL.createThread(<span class="string"><span class="delimiter">&quot;</span><span class="content">name</span><span class="delimiter">&quot;</span></span>, job)
</span></code></pre>