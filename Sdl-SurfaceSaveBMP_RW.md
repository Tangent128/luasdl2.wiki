
<h1 >Surface:saveBMP_RW<a href="#Sdl-SurfaceSaveBMP_RW_SurfacesaveBMP_RW" class="wiki-anchor">&para;</a></h1>


	<p>Save the surface as BMP to a RWops.</p>


<h2 >Method<a href="#Sdl-SurfaceSaveBMP_RW_Method" class="wiki-anchor">&para;</a></h2>


<h3 >SYNOPSIS<a href="#Sdl-SurfaceSaveBMP_RW_SYNOPSIS" class="wiki-anchor">&para;</a></h3>


<pre><code class="Lua syntaxhl"><span class="CodeRay">ret, err = <span class="keyword">function</span> Surface:<span class="function">saveBMP_RW</span>(rwops)
</span></code></pre>

<h3 >ARGUMENTS<a href="#Sdl-SurfaceSaveBMP_RW_ARGUMENTS" class="wiki-anchor">&para;</a></h3>


	<ul>
	<li>rwops, the rwops (see <a href="#Sdl-RWops" class="wiki-page new">RWops</a>)</li>
	</ul>


<h3 >RETURNS<a href="#Sdl-SurfaceSaveBMP_RW_RETURNS" class="wiki-anchor">&para;</a></h3>


	<ul>
	<li>ret, true on success or false</li>
		<li>err, the error message</li>
	</ul>