
<h1 >image.is</h1>


<p>Check if the image is a certain type.</p>


<h2 >Function</h2>


<h3 >SYNOPSIS</h3>


<pre><code class="Lua syntaxhl"><span class="CodeRay">ret, err = <span class="keyword">function</span> image.<span class="function">is</span>(rwops, name)
</span></code></pre>

<h3 >ARGUMENTS</h3>


<ul>
<li>rwops, the RWops (see <a  class="wiki-page">RWops</a>)</li>
<li>name, the type of file (PNG, JPG, etc.)</li>
</ul>


<h3 >RETURNS</h3>


<ul>
<li>ret, true if file is requested</li>
<li>err, the error message</li>
</ul>