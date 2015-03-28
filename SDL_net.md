
<h1 >SDL net<a href="#SDL_net_SDL-net" class="wiki-anchor">&para;</a></h1>


	<p>Additional module for <a href="https://www.libsdl.org/projects/SDL_net/" class="external">SDL_net</a>.</p>


<h2 >Module<a href="#SDL_net_Module" class="wiki-anchor">&para;</a></h2>


<pre><code class="Lua syntaxhl"><span class="CodeRay"><span class="keyword">local</span> <span class="local-variable">net</span> = require <span class="string"><span class="delimiter">&quot;</span><span class="content">SDL.net</span><span class="delimiter">&quot;</span></span> 
</span></code></pre>

<h2 >Types<a href="#SDL_net_Types" class="wiki-anchor">&para;</a></h2>


	<table>
		<tr>
			<th>Type </th>
			<th>Description </th>
		</tr>
		<tr>
			<td> <a href="Net-IpAddress" class="wiki-page">IpAddress</a> </td>
			<td> An internet IP address definition </td>
		</tr>
	</table>




<h2 >Objects<a href="#SDL_net_Objects" class="wiki-anchor">&para;</a></h2>


	<table>
		<tr>
			<th>Object </th>
			<th>Description </th>
		</tr>
		<tr>
			<td> <a href="Net-SetObject" class="wiki-page">Set</a> </td>
			<td> A set of sockets </td>
		</tr>
		<tr>
			<td> <a href="Net-UdpSocketObject" class="wiki-page">UdpSocket</a> </td>
			<td> A UDP socket </td>
		</tr>
		<tr>
			<td> <a href="Net-TcpSocketObject" class="wiki-page">TcpSocket</a> </td>
			<td> A TCP socket </td>
		</tr>
	</table>




<h2 >Functions<a href="#SDL_net_Functions" class="wiki-anchor">&para;</a></h2>


	<table>
		<tr>
			<th>Function </th>
			<th>Description </th>
		</tr>
		<tr>
			<td> <a href="Net-init" class="wiki-page">net.init</a> </td>
			<td> Initialize the module </td>
		</tr>
		<tr>
			<td> <a href="Net-resolveHost" class="wiki-page">net.resolveHost</a> </td>
			<td> Resolve a hostname </td>
		</tr>
		<tr>
			<td> <a href="Net-resolveIp" class="wiki-page">net.resolveIp</a> </td>
			<td> Resolve an ip address </td>
		</tr>
		<tr>
			<td> <a href="Net-set" class="wiki-page">net.set</a> </td>
			<td> Create a new set </td>
		</tr>
		<tr>
			<td> <a href="Net-openTcp" class="wiki-page">net.openTcp</a> </td>
			<td> Create a TCP socket </td>
		</tr>
		<tr>
			<td> <a href="Net-openUdp" class="wiki-page">net.openUdp</a> </td>
			<td> Create a UDP socket </td>
		</tr>
		<tr>
			<td> <a href="Net-quit" class="wiki-page">net.quit</a> </td>
			<td> Close the module </td>
		</tr>
	</table>