
<h1 >HapticEffect<a href="#Sdl-HapticEffect_HapticEffect" class="wiki-anchor">&para;</a></h1>


	<ul class="toc right"><li><a href="#Sdl-HapticEffect_HapticEffect">HapticEffect</a><ul><li><a href="#Sdl-HapticEffect_Table">Table</a><ul><li><a href="#Sdl-HapticEffect_SYNOPSIS">SYNOPSIS</a></li><li><a href="#Sdl-HapticEffect_FIELDS">FIELDS</a><ul><li><a href="#Sdl-HapticEffect_Constant">Constant</a></li><li><a href="#Sdl-HapticEffect_Sine-Square-Triangle-SawToothUp-SawToothDown">Sine, Square, Triangle, SawToothUp, SawToothDown</a></li><li><a href="#Sdl-HapticEffect_Spring-Damper-Inertia-Friction">Spring, Damper, Inertia, Friction</a></li><li><a href="#Sdl-HapticEffect_Ramp">Ramp</a></li><li><a href="#Sdl-HapticEffect_LeftRight">LeftRight</a></li></ul></li></ul></li></ul></li></ul>


	<p>The effect description. The table is used for every effect type defined in <a href="Sdl-HapticType" class="wiki-page">SDL.hapticType</a>.</p>


<h2 >Table<a href="#Sdl-HapticEffect_Table" class="wiki-anchor">&para;</a></h2>


<h3 >SYNOPSIS<a href="#Sdl-HapticEffect_SYNOPSIS" class="wiki-anchor">&para;</a></h3>


<pre><code class="Lua syntaxhl"><span class="CodeRay"><span class="keyword">local</span> <span class="local-variable">effect</span> = <span class="map"><span class="delimiter">{</span>
    <span class="predefined">type</span>
    ...
</span></span></code></pre>

<h3 >FIELDS<a href="#Sdl-HapticEffect_FIELDS" class="wiki-anchor">&para;</a></h3>


	<ul>
	<li><strong>type</strong>, the type of effect (see <a href="Sdl-HapticType" class="wiki-page">SDL.hapticType</a>)</li>
		<li><strong>...</strong>, the other fields depending on the type, see below</li>
	</ul>


<h4 >Constant<a href="#Sdl-HapticEffect_Constant" class="wiki-anchor">&para;</a></h4>


	<ul>
	<li><strong>length</strong>, duration</li>
		<li><strong>delay</strong>, delay before starting the effect</li>
		<li><strong>button</strong>, the button that trigger the effects</li>
		<li><strong>interval</strong>, how soon it can be triggered again after button</li>
		<li><strong>level</strong>, the level</li>
		<li><strong>attackLength</strong>, the attack length</li>
		<li><strong>attackLevel</strong>, the attack level</li>
		<li><strong>fadeLength</strong>, the fade length</li>
		<li><strong>fadeLevel</strong>, the fade level</li>
		<li><strong>direction</strong>, the direction (see <a href="Sdl-HapticDirectionType" class="wiki-page">HapticDirectionType</a>)</li>
	</ul>


<h4 >Sine, Square, Triangle, SawToothUp, SawToothDown<a href="#Sdl-HapticEffect_Sine-Square-Triangle-SawToothUp-SawToothDown" class="wiki-anchor">&para;</a></h4>


	<ul>
	<li><strong>length</strong>, duration</li>
		<li><strong>delay</strong>, delay before starting the effect</li>
		<li><strong>button</strong>, the button that trigger the effects</li>
		<li><strong>interval</strong>, how soon it can be triggered again after button</li>
		<li><strong>period</strong>, wave period</li>
		<li><strong>magnitude</strong>, peak value</li>
		<li><strong>offset</strong>, mean value of the wave</li>
		<li><strong>phase</strong>, horizontal shift given by hundredths of a cycle</li>
		<li><strong>attackLength</strong>, the attack length</li>
		<li><strong>attackLevel</strong>, the attack level</li>
		<li><strong>fadeLength</strong>, the fade length</li>
		<li><strong>fadeLevel</strong>, the fade level</li>
		<li><strong>direction</strong>, the direction (see <a href="Sdl-HapticDirectionType" class="wiki-page">HapticDirectionType</a>)</li>
	</ul>


<h4 >Spring, Damper, Inertia, Friction<a href="#Sdl-HapticEffect_Spring-Damper-Inertia-Friction" class="wiki-anchor">&para;</a></h4>


	<ul>
	<li><strong>length</strong>, duration</li>
		<li><strong>delay</strong>, delay before starting the effect</li>
		<li><strong>button</strong>, the button that trigger the effects</li>
		<li><strong>interval</strong>, how soon it can be triggered again after button</li>
		<li><strong>rightSat</strong>, a sequence of 3 numbers for the level when joystick is positive side</li>
		<li><strong>leftSat</strong>, a sequence of 3 numbers for the level when joystick is positive side</li>
		<li><strong>rightCoeff</strong>, a sequence of 3 numbers for how fast to increase the force towards the positive side</li>
		<li><strong>leftCoeff</strong>, a sequence of 3 numbers for how fast to increase the force towards the negative side</li>
		<li><strong>deadband</strong>, a sequence of 3 numbers for the size of the dead band</li>
		<li><strong>center</strong>, a sequence of 3 numbers for position of the dead zone</li>
	</ul>


<h4 >Ramp<a href="#Sdl-HapticEffect_Ramp" class="wiki-anchor">&para;</a></h4>


	<ul>
	<li><strong>length</strong>, duration</li>
		<li><strong>delay</strong>, delay before starting the effect</li>
		<li><strong>button</strong>, the button that trigger the effects</li>
		<li><strong>interval</strong>, how soon it can be triggered again after button</li>
		<li><strong>start</strong>, the beginning strength level</li>
		<li><strong>end</strong>, the end stength level</li>
		<li><strong>attackLength</strong>, the attack length</li>
		<li><strong>attackLevel</strong>, the attack level</li>
		<li><strong>fadeLength</strong>, the fade length</li>
		<li><strong>fadeLevel</strong>, the fade level</li>
		<li><strong>direction</strong>, the direction (see <a href="Sdl-HapticDirectionType" class="wiki-page">HapticDirectionType</a>)</li>
	</ul>


<h4 >LeftRight<a href="#Sdl-HapticEffect_LeftRight" class="wiki-anchor">&para;</a></h4>


	<ul>
	<li><strong>length</strong>, duration</li>
		<li><strong>largeMagnitude</strong>, control of the large controller motor</li>
		<li><strong>smallMagnitude</strong>, control of the small controller motor</li>
	</ul>