## Welcome
<html>
<body>
<h1>🔋 Homewizard Charge Optimizer</h1>
<p>The <strong>Homewizard Charge Optimizer</strong> is a .NET 9 application that intelligently manages Homewizard battery charging using Zonneplan’s dynamic electricity tariffs. It runs autonomously on platforms like Raspberry Pi, Windows, or Linux, and aims to maximize savings by charging during low-tariff hours and discharging during high-tariff periods—unlike Homewizard’s default “zero meter mode.”</p>
<hr>
<h2>⚙️ Optimization Algorithm</h2>
<p>The optimizer uses <strong>linear programming</strong> to calculate the most cost-effective battery schedule. It evaluates:</p>
<ul>
<li>📈 Hourly electricity tariffs from Zonneplan</li>
<li>🔋 Battery capacity and current state of charge (SoC)</li>
<li>⚡ Household power consumption/production</li>
<li>🔌 Charging and discharging efficiency</li>
<li>🚀 Maximum charge/discharge rates</li>
</ul>
<p>Every 5 minutes (configurable), the optimizer polls the Homewizard P1 meter and battery status, recalculating the optimal schedule to adapt to real-time conditions.</p>
<hr>
<h2>🧪 Example Output</h2>
<h3>System Snapshot</h3>
<ul>
<li><strong>Battery Mode:</strong> standby</li>
<li><strong>Total Capacity:</strong> 2.7 kWh</li>
<li><strong>Current SoC:</strong> 1.404 kWh</li>
<li><strong>House Power:</strong> -837 W (net production)</li>
<li><strong>Current Tariff:</strong> €0.2319/kWh</li>
<li><strong>Lowest Tariff Today:</strong> €0.2319/kWh</li>
<li><strong>Highest Tariff Today:</strong> €0.3035/kWh</li>
<li><strong>Charging Efficiency:</strong> 75%</li>
<li><strong>Discharging Efficiency:</strong> 100%</li>
</ul>
<hr>
<h3>📊 Full Optimization Schedule</h3>

Local Time | C | D | ChargeQty | DischargeQty | SoC | Tariff €/kWh
-- | -- | -- | -- | -- | -- | --
26/09 13:00 |   |   | 0.00 | 0.00 | 1.40 | 23.19072
26/09 14:00 |   |   | 0.00 | 0.00 | 1.40 | 23.32624
26/09 15:00 |   |   | 0.00 | 0.00 | 1.40 | 24.46606
26/09 16:00 |   |   | 0.00 | 0.00 | 1.40 | 25.64097
26/09 17:00 |   |   | 0.00 | 0.00 | 1.40 | 26.82435
26/09 18:00 |   | Y | 0.00 | 0.60 | 1.40 | 28.87409
26/09 19:00 |   | Y | 0.00 | 0.80 | 0.80 | 30.35392
26/09 20:00 |   |   | 0.00 | 0.00 | 0.00 | 28.75914
26/09 21:00 |   |   | 0.00 | 0.00 | 0.00 | 27.13774
26/09 22:00 |   |   | 0.00 | 0.00 | 0.00 | 26.01123
26/09 23:00 |   |   | 0.00 | 0.00 | 0.00 | 25.16422
27/09 00:00 |   |   | 0.00 | 0.00 | 0.00 | 24.54713
27/09 01:00 |   |   | 0.00 | 0.00 | 0.00 | 24.36079
27/09 02:00 |   |   | 0.00 | 0.00 | 0.00 | 23.96633
27/09 03:00 |   |   | 0.00 | 0.00 | 0.00 | 23.96633
27/09 04:00 |   |   | 0.00 | 0.00 | 0.00 | 23.73764
27/09 05:00 |   |   | 0.00 | 0.00 | 0.00 | 24.16235
27/09 06:00 |   |   | 0.00 | 0.00 | 0.00 | 24.93554
27/09 07:00 |   |   | 0.00 | 0.00 | 0.00 | 26.50612
27/09 08:00 |   |   | 0.00 | 0.00 | 0.00 | 27.17767
27/09 09:00 |   |   | 0.00 | 0.00 | 0.00 | 25.71357
27/09 10:00 |   |   | 0.00 | 0.00 | 0.00 | 24.81938
27/09 11:00 |   |   | 0.00 | 0.00 | 0.00 | 22.23240
27/09 12:00 | Y |   | 0.80 | 0.00 | 0.00 | 20.64972
27/09 13:00 | Y |   | 0.80 | 0.00 | 0.60 | 18.20673
27/09 14:00 | Y |   | 0.80 | 0.00 | 1.20 | 19.39979
27/09 15:00 |   |   | 0.00 | 0.00 | 1.80 | 22.40543
27/09 16:00 |   |   | 0.00 | 0.00 | 1.80 | 23.87921
27/09 17:00 |   |   | 0.00 | 0.00 | 1.80 | 26.72513
27/09 18:00 |   | Y | 0.00 | 0.80 | 1.80 | 30.01633
27/09 19:00 |   | Y | 0.00 | 0.80 | 1.00 | 31.94265
27/09 20:00 |   | Y | 0.00 | 0.20 | 0.20 | 28.70348
27/09 21:00 |   |   | 0.00 | 0.00 | 0.00 | 27.56487
27/09 22:00 |   |   | 0.00 | 0.00 | 0.00 | 26.94777
27/09 23:00 |   |   | 0.00 | 0.00 | 0.00 | 25.96525


<hr>
<h3>💰 Summary</h3>
<ul>
<li><strong>Total Charging Cost:</strong> €0.47</li>
<li><strong>Total Discharging Value:</strong> €0.97</li>
<li><strong>Net Savings:</strong> €0.50</li>
</ul>
<hr>

<hr>
<h2>📘 Table Column Overview</h2>

Column | Meaning
-- | --
Local Time | The timestamp for each hourly interval in local time (e.g., 26/09 13:00).
C | Indicates whether the battery is scheduled to Charge during this hour. 'Y' means yes, 'n' means no.
D | Indicates whether the battery is scheduled to Discharge during this hour. 'Y' means yes, 'n' means no.
ChargeQty | The expected amount of energy (in kWh) to be charged during this hour.
DischargeQty | The expected amount of energy (in kWh) to be discharged during this hour.
SoC | The expected State of Charge of the battery at the end of the hour (in kWh).
Tariff €/kWh | The electricity price for that hour, in euro cents per kilowatt-hour.


<hr>
<p>This structure allows the optimizer to transparently show when and how much energy is being moved in or out of the battery, and at what cost. The <code>C</code> and <code>D</code> flags are binary indicators for scheduling decisions, while the quantities and SoC reflect the actual energy flow and battery status.</p>

</body>
</html>
