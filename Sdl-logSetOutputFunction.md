
<h1 >SDL.logSetOutputFunction<a href="#Sdl-logSetOutputFunction_SDLlogSetOutputFunction" class="wiki-anchor">&para;</a></h1>


	<p>Use this function to replace the default log output function with one of your own.</p>


<h2 >Function<a href="#Sdl-logSetOutputFunction_Function" class="wiki-anchor">&para;</a></h2>


<h3 >SYNOPSIS<a href="#Sdl-logSetOutputFunction_SYNOPSIS" class="wiki-anchor">&para;</a></h3>


<pre><code class="Lua syntaxhl"><span class="CodeRay"><span class="keyword">function</span> SDL.<span class="function">logSetOutputFunction</span>(output)
</span></code></pre>

<h3 >ARGUMENTS<a href="#Sdl-logSetOutputFunction_ARGUMENTS" class="wiki-anchor">&para;</a></h3>


	<ul>
	<li>output, the output function see below</li>
	</ul>


<h3 >REMARKS<a href="#Sdl-logSetOutputFunction_REMARKS" class="wiki-anchor">&para;</a></h3>


	<p>The output function must have the following signature:</p>


<pre><code class="Lua syntaxhl"><span class="CodeRay"><span class="keyword">function</span> (category, priority, message)
</span></code></pre>

	<p>Where arguments are:</p>


	<ul>
	<li>category, the priority (see <a href="Sdl-LogCategory" class="wiki-page">SDL.logCategory</a>)</li>
		<li>priority, the category (see <a href="Sdl-LogPriority" class="wiki-page">SDL.logPriority</a>)</li>
		<li>message, the message</li>
	</ul>


<h3 >EXAMPLES<a href="#Sdl-logSetOutputFunction_EXAMPLES" class="wiki-anchor">&para;</a></h3>


<pre><code class="Lua syntaxhl"><span class="CodeRay">SDL.logSetOutputFunction(
    <span class="keyword">function</span> (category, priority, message)
        <span class="comment">-- Do what you want with category, priority and message</span>
    <span class="keyword">end</span>
)
</span></code></pre>