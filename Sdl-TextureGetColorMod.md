
<h1 >Texture:getColorMod<a href="#Sdl-TextureGetColorMod_TexturegetColorMod" class="wiki-anchor">&para;</a></h1>


	<p>Get the color mod.</p>


<h2 >Method<a href="#Sdl-TextureGetColorMod_Method" class="wiki-anchor">&para;</a></h2>


<h3 >SYNOPSIS<a href="#Sdl-TextureGetColorMod_SYNOPSIS" class="wiki-anchor">&para;</a></h3>


<pre><code class="Lua syntaxhl"><span class="CodeRay">hex, c = <span class="keyword">function</span> Texture:<span class="function">getColorMod</span>()
</span></code></pre>

<h3 >RETURNS<a href="#Sdl-TextureGetColorMod_RETURNS" class="wiki-anchor">&para;</a></h3>


	<ul>
	<li>hex, the color as hexadecimal or nil on failure (see <a href="Sdl-ColorHex" class="wiki-page">Color (hexadecimal)</a>)</li>
		<li>c, the color as table or nil on failure (see <a href="Sdl-ColorTable" class="wiki-page">Color (table)</a>)</li>
		<li>err, the error message</li>
	</ul>