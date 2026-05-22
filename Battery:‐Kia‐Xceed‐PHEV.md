<html>
<body>
<!--StartFragment--><html><head></head><body><h1>Kia Xceed (8.9 kWh) Battery</h1>
<h2>Overview</h2>
<p>The Kia Xceed (and Hyundai equivalent) uses a <strong>dual-pack 8.9 kWh high-voltage battery system</strong>, consisting of a <strong>Main Pack</strong> and a <strong>Sub Pack</strong>, each rated at approximately <strong>4.45 kWh at 180V nominal</strong>.</p>

Parameter | Value
-- | --
Total Capacity | 8.9 kWh
Pack Configuration | 2 × packs (Main + Sub)
Capacity per Pack | ~4.45 kWh
Nominal Voltage per Pack | ~180V


<hr>
<h2>Pack Architecture</h2>
<h3>Sub Pack</h3>
<ul>
<li>Contains the <strong>BMS (Battery Management System)</strong> for <strong>both</strong> packs</li>
<li>The <strong>HV output from the Sub Pack feeds directly into the Main Pack</strong> — this connection is always live unless the safety plug is removed</li>
<li>Acts as the primary control hub for the combined battery system</li>
</ul>
<h3>Main Pack</h3>
<ul>
<li>Contains the <strong>relay assembly</strong> for the main pack HV circuit</li>
<li>Receives HV input from the Sub Pack</li>
<li><strong>HV output from the Main Pack</strong> goes to the inverter, controlled via the onboard relays</li>
<li>Passes BMS data back to the Sub Pack via the HV harness</li>
</ul>
<hr>
<h2>Connectors &amp; Wiring</h2>
<h3>BB12 — BMS Data (12-pin)</h3>
<ul>
<li>Part of the HV harness physically attached to the Main Pack</li>
<li>Carries <strong>BMS data from the Main Pack back to the Sub Pack</strong></li>
<li>Pinout: 12-pin</li>
</ul>
<h3>BF21 / BF11 — Relay Control</h3>
<ul>
<li><strong>BF21</strong> (24-pin): Relay control signal originating from the Sub Pack side</li>
<li><strong>BF11</strong> (10-pin): Corresponding connector on the Main Pack side</li>
<li>Together these form the relay control path that governs HV output to the inverter</li>
</ul>
<hr>
<h2>High Voltage Circuit Flow</h2>
<pre><code>[Sub Pack]
    │
    │  HV output (always live — breaks only at safety plug)
    ▼
[Main Pack]
    │  Relay assembly
    │  (controlled via BF21 → BF11)
    ▼
[Inverter]
</code></pre>
<hr>
<h2>Safety</h2>
<blockquote>
<p>⚠️ <strong>Warning:</strong> The HV connection between the Sub Pack and Main Pack is <strong>always live</strong> when the safety plug is installed. Always remove the safety (service disconnect) plug before working on either pack.</p>
</blockquote>
<hr>
<h2>Notes</h2>
<ul>
<li>BMS data and relay control travel on <strong>separate harnesses/connectors</strong> — do not confuse BB12 (data) with BF21/BF11 (relay control)</li>
<li>The Sub Pack hosts the BMS for the entire system, meaning the Main Pack has no standalone BMS capability</li>
<li>This architecture is shared across the <strong>Kia/Hyundai platform</strong> for this battery generation</li>
</ul></body></html><!--EndFragment-->
</body>
</html>