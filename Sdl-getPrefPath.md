
<h1 >SDL.getPrefPath<a href="#Sdl-getPrefPath_SDLgetPrefPath" class="wiki-anchor">&para;</a></h1>


	<p><strong>Available since <a href="Version-2-0-3-2" class="wiki-page">2.0.3-2</a></strong></p>


	<p>Use this function to get the "pref dir". This is meant to be where the application can write personal files (Preferences and save games, etc.) that are specific to the application. This directory is unique per user and per application.</p>


<h2 >Function<a href="#Sdl-getPrefPath_Function" class="wiki-anchor">&para;</a></h2>


<h3 >SYNOPSIS<a href="#Sdl-getPrefPath_SYNOPSIS" class="wiki-anchor">&para;</a></h3>


<pre><code class="lua syntaxhl"><span class="CodeRay">path, err = SDL.getPrefPath(organization, application)
</span></code></pre>

<h3 >ARGUMENTS<a href="#Sdl-getPrefPath_ARGUMENTS" class="wiki-anchor">&para;</a></h3>


	<ul>
	<li>organization, the organization name</li>
		<li>application, the application name</li>
	</ul>


<h3 >RETURNS<a href="#Sdl-getPrefPath_RETURNS" class="wiki-anchor">&para;</a></h3>


	<ul>
	<li>path, the directory or nil on failure</li>
		<li>err, the error message</li>
	</ul>