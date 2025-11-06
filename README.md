<h1>Managing Local DNS Cache</h1>

<h2>Overview</h2>
<p>Flushed and inspected the Windows client DNS cache to resolve stale entries after DNS record changes on the server.</p>

<h2>Environments and Technologies Used</h2>
<ul>
  <li>Microsoft Azure (VMs)</li>
  <li>Windows Server DNS</li>
  <li>PowerShell commands (<code>ipconfig /displaydns</code>, <code>/flushdns</code>)</li>
</ul>

<h2>Operating Systems Used</h2>
<ul>
  <li>Windows Server 2019/2022</li>
  <li>Windows 10</li>
</ul>

<h2>High-Level Steps</h2>
<ol>
  <li>Observed cached DNS entries using <code>ipconfig /displaydns</code>.</li>
  <li>Updated an A-record on the server to a new IP.</li>
  <li>Flushed client cache with <code>/flushdns</code>.</li>
  <li>Confirmed new resolution.</li>
</ol>

<h2>Actions and Observations</h2>

<p><img src="https://i.imgur.com/DJmEXEB.png" width="80%" alt="Display DNS Cache"/></p>
<p>Client displayed old cached entries before flush.</p>

<p><img src="https://i.imgur.com/DJmEXEB.png" width="80%" alt="Flush DNS"/></p>
<p><code>ipconfig /flushdns</code> successfully cleared local DNS cache.</p>

<p><img src="https://i.imgur.com/DJmEXEB.png" width="80%" alt="DNS Cache Cleared"/></p>
<p>Subsequent lookups reflected updated DNS records from the server.</p>
