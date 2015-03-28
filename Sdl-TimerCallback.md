
<h1 >TimerCallback<a href="#Sdl-TimerCallback_TimerCallback" class="wiki-anchor">&para;</a></h1>


	<p>This callback is used by the function <a href="#Sdl-addtimer" class="wiki-page">SDL.addTimer</a>. It can be a path to a file or a function. The function takes the interval and must return the next time interval.</p>


<h2 >Function<a href="#Sdl-TimerCallback_Function" class="wiki-anchor">&para;</a></h2>


<h3 >SYNOPSIS<a href="#Sdl-TimerCallback_SYNOPSIS" class="wiki-anchor">&para;</a></h3>


<pre><code class="Lua syntaxhl"><span class="CodeRay">interval = <span class="keyword">function</span> <span class="function">callback</span>(interval)
</span></code></pre>

<h3 >ARGUMENTS<a href="#Sdl-TimerCallback_ARGUMENTS" class="wiki-anchor">&para;</a></h3>


	<ul>
	<li>interval, the interval</li>
	</ul>


<h3 >RETURNS<a href="#Sdl-TimerCallback_RETURNS" class="wiki-anchor">&para;</a></h3>


	<ul>
	<li>interval, the next interval</li>
	</ul>