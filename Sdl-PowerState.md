
<h1 >SDL.powerState</h1>


<p>Represents the current power state.</p>


<h2 >Enum</h2>


<h3 >SYNOPSIS</h3>


<pre><code class="Lua syntaxhl"><span class="CodeRay">SDL.powerState = <span class="map"><span class="delimiter">{</span>
    Unknown,  
    OnBattery,
    NoBattery,
    Charging,
    Charged
<span class="delimiter">}</span></span>
</span></code></pre>

<h3 >VALUES</h3>


<ul>
<li><strong>Unknown</strong>, cannot determine power status</li>
<li><strong>OnBattery</strong>, not plugged in, running on the battery</li>
<li><strong>NoBattery</strong>, plugged in, no battery available</li>
<li><strong>Charging</strong>, plugged in, charging battery</li>
<li><strong>Charged</strong>, plugged in, battery charged</li>
</ul>