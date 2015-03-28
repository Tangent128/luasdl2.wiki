
<h1 >image.is<a href="#Image-is_imageis" class="wiki-anchor">&para;</a></h1>


	<p>Check if the image is a certain type.</p>


<h2 >Function<a href="#Image-is_Function" class="wiki-anchor">&para;</a></h2>


<h3 >SYNOPSIS<a href="#Image-is_SYNOPSIS" class="wiki-anchor">&para;</a></h3>


<pre><code class="Lua syntaxhl"><span class="CodeRay">ret, err = <span class="keyword">function</span> image.<span class="function">is</span>(rwops, name)
</span></code></pre>

<h3 >ARGUMENTS<a href="#Image-is_ARGUMENTS" class="wiki-anchor">&para;</a></h3>


	<ul>
	<li>rwops, the RWops (see <a href="#Sdl-RWopsObject" class="wiki-page">RWops</a>)</li>
		<li>name, the type of file (PNG, JPG, etc.)</li>
	</ul>


<h3 >RETURNS<a href="#Image-is_RETURNS" class="wiki-anchor">&para;</a></h3>


	<ul>
	<li>ret, true if file is requested</li>
		<li>err, the error message</li>
	</ul>