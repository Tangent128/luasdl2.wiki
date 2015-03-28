
<h1 >SDL.hapticType<a href="#Sdl-HapticType_SDLhapticType" class="wiki-anchor">&para;</a></h1>


	<p>The haptic type.</p>


<h2 >Enum<a href="#Sdl-HapticType_Enum" class="wiki-anchor">&para;</a></h2>


<h3 >SYNOPSIS<a href="#Sdl-HapticType_SYNOPSIS" class="wiki-anchor">&para;</a></h3>


<pre><code class="Lua syntaxhl"><span class="CodeRay">SDL.hapticType = <span class="map"><span class="delimiter">{</span>
    Constant,
    Sine,
    Square,            <span class="comment">-- only if SDL_HAPTIC_SQUARE is defined in the SDL_haptic.h file!</span>
    Triangle,
    SawToothUp,
    SawToothDown,
    Spring,
    Damper,
    Inertia,
    Friction,
    Ramp,
    LeftRight,
    Custom
<span class="delimiter">}</span></span>
</span></code></pre>

<h3 >VALUES<a href="#Sdl-HapticType_VALUES" class="wiki-anchor">&para;</a></h3>


	<ul>
	<li><strong>Constant</strong>, SDL_HAPTIC_CONSTANT</li>
		<li><strong>Sine</strong>, SDL_HAPTIC_SINE</li>
		<li><strong>Square</strong>, SDL_HAPTIC_SQUARE</li>
		<li><strong>Triangle</strong>, SDL_HAPTIC_TRIANGLE</li>
		<li><strong>SawToothUp</strong>, SDL_HAPTIC_SAWTOOTHUP</li>
		<li><strong>SawToothDown</strong>, SDL_HAPTIC_SAWTOOTHDOWN</li>
		<li><strong>Spring</strong>, SDL_HAPTIC_SPRING</li>
		<li><strong>Damper</strong>, SDL_HAPTIC_DAMPER</li>
		<li><strong>Inertia</strong>, SDL_HAPTIC_INERTIA</li>
		<li><strong>Friction</strong>, SDL_HAPTIC_FRICTION</li>
		<li><strong>Ramp</strong>, SDL_HAPTIC_RAMP</li>
		<li><strong>LeftRight</strong>, SDL_HAPTIC_LEFTRIGHT</li>
		<li><strong>Custom</strong>, SDL_HAPTIC_CUSTOM</li>
	</ul>