
<h1 >SDL.getMouseState<a href="#Sdl-getMouseState_SDLgetMouseState" class="wiki-anchor">&para;</a></h1>


	<p>Use this function to retrieve the current state of the mouse.</p>


<h2 >Function<a href="#Sdl-getMouseState_Function" class="wiki-anchor">&para;</a></h2>


<h3 >SYNOPSIS<a href="#Sdl-getMouseState_SYNOPSIS" class="wiki-anchor">&para;</a></h3>


<pre><code class="Lua syntaxhl"><span class="CodeRay">state, x, y = <span class="keyword">function</span> SDL.<span class="function">getMouseState</span>()
</span></code></pre>

<h3 >RETURNS<a href="#Sdl-getMouseState_RETURNS" class="wiki-anchor">&para;</a></h3>


	<ul>
	<li>state, the state of buttons as enumeration (see <a href="Sdl-MouseMask" class="wiki-page">SDL.mouseMask</a>)</li>
		<li>x, the current x coordinate</li>
		<li>y, the current y coordinate</li>
	</ul>


<h3 >EXAMPLES<a href="#Sdl-getMouseState_EXAMPLES" class="wiki-anchor">&para;</a></h3>


<pre><code class="Lua syntaxhl"><span class="CodeRay"><span class="keyword">local</span> <span class="local-variable">state</span>, <span class="local-variable">x</span>, <span class="local-variable">y</span> = SDL.getMouseState()

<span class="comment">-- Check for buttons left and right</span>
<span class="keyword">if</span> state[SDL.mouseMask.Left] <span class="keyword">then</span>
    <span class="predefined">print</span>(<span class="string"><span class="delimiter">&quot;</span><span class="content">Left is pressed</span><span class="delimiter">&quot;</span></span>)
<span class="keyword">end</span>
<span class="keyword">if</span> state[SDL.mouseMask.Right] <span class="keyword">then</span>
    <span class="predefined">print</span>(<span class="string"><span class="delimiter">&quot;</span><span class="content">Right is pressed</span><span class="delimiter">&quot;</span></span>)
<span class="keyword">end</span>

<span class="predefined">print</span>(<span class="string"><span class="delimiter">&quot;</span><span class="content">x = </span><span class="delimiter">&quot;</span></span> .. x)
<span class="predefined">print</span>(<span class="string"><span class="delimiter">&quot;</span><span class="content">y = </span><span class="delimiter">&quot;</span></span> .. y)
</span></code></pre>