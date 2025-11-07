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

<img width="2559" height="1264" alt="Screenshot 2025-11-07 114103" src="https://github.com/user-attachments/assets/3e625675-564a-442c-9a05-245b03e72233" />

<p>Client displayed old cached entries before flush.</p>

<img width="2556" height="1266" alt="Screenshot 2025-11-07 114718" src="https://github.com/user-attachments/assets/5d06bc91-dc2b-40c4-a97a-9b8a659b0332" />

<p><code>ipconfig /flushdns</code> successfully cleared local DNS cache.</p>

<img width="2559" height="1189" alt="Screenshot 2025-11-07 114736" src="https://github.com/user-attachments/assets/6d13b467-a0a1-4aad-87d6-4e31661f3e6b" />

<p>Subsequent lookups reflected updated DNS records from the server.</p>
