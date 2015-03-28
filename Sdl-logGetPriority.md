
<h1 >SDL.logGetPriority<a href="#Sdl-logGetPriority_SDLlogGetPriority" class="wiki-anchor">&para;</a></h1>


	<p>Use this function to get the priority of a particular log category.</p>


<h2 >Function<a href="#Sdl-logGetPriority_Function" class="wiki-anchor">&para;</a></h2>


<h3 >SYNOPSIS<a href="#Sdl-logGetPriority_SYNOPSIS" class="wiki-anchor">&para;</a></h3>


<pre><code class="Lua syntaxhl"><span class="CodeRay">priority = <span class="keyword">function</span> SDL.<span class="function">logGetPriority</span>(category)
</span></code></pre>

<h3 >ARGUMENTS<a href="#Sdl-logGetPriority_ARGUMENTS" class="wiki-anchor">&para;</a></h3>


	<ul>
	<li>category, the category (see <a href="Sdl-LogCategory" class="wiki-page">SDL.logCategory</a>)</li>
	</ul>


<h3 >RETURNS<a href="#Sdl-logGetPriority_RETURNS" class="wiki-anchor">&para;</a></h3>


	<ul>
	<li>priority, the priority (see <a href="Sdl-LogPriority" class="wiki-page">SDL.logPriority</a>)</li>
	</ul>