
<h1 >Tutorial 02 - Opening a window<a href="#Tutorial_02_-_Opening_a_window_Tutorial-02-Opening-a-window" class="wiki-anchor">&para;</a></h1>


	<p>Open a window and close it. Don't forget to initialize the library as described in <a href="Tutorial_01_-_Initialization" class="wiki-page">Tutorial 01 - Initialization</a>.</p>


<h2 >Create the window<a href="#Tutorial_02_-_Opening_a_window_Create-the-window" class="wiki-anchor">&para;</a></h2>


	<p>To create the window, use the the <a href="Sdl-createWindow" class="wiki-page">SDL.createWindow</a> function. It takes a table with optional parameters.</p>


<pre><code class="Lua syntaxhl"><span class="CodeRay"><span class="keyword">local</span> <span class="local-variable">win</span>, <span class="local-variable">err</span> = SDL.createWindow <span class="map"><span class="delimiter">{</span>
        <span class="key">title</span>   = <span class="string"><span class="delimiter">&quot;</span><span class="content">02 - Opening a window</span><span class="delimiter">&quot;</span></span>,      <span class="comment">-- optional</span>
        <span class="key">width</span>   = <span class="integer">320</span>,                          <span class="comment">-- optional</span>
        <span class="key">height</span>  = <span class="integer">320</span>,                          <span class="comment">-- optional</span>
        <span class="key">flags</span>   = <span class="map"><span class="inline-delimiter">{</span> SDL.window.Resizable <span class="inline-delimiter">}</span></span>      <span class="comment">-- optional</span>
        <span class="key">x</span>       = <span class="integer">126</span>,                          <span class="comment">-- optional</span>
        <span class="key">y</span>       = <span class="integer">126</span>,                          <span class="comment">-- optional</span>
<span class="delimiter">}</span></span>

<span class="keyword">if</span> <span class="keyword">not</span> win <span class="keyword">then</span>
        <span class="predefined">error</span>(err)
<span class="keyword">end</span>
</span></code></pre>

	<p>As you may notice, all fields are completely optional.</p>


	<p><ins>Note</ins>: setting the initial coordinates <code>x</code> and <code>y</code> is a bad practice and some window manager and system may just ignore it.</p>


<h2 >Full example<a href="#Tutorial_02_-_Opening_a_window_Full-example" class="wiki-anchor">&para;</a></h2>


	<p>Download <a href="02-window.tgz" class="attachment">02-window.tgz</a></p>