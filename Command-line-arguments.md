<html>
<body>

<h2>🧭 Command-Line Arguments</h2>
<p>The <strong>Homewizard Charge Optimizer</strong> supports the following command-line options to control its behavior. These are useful for generating reports, visualizing schedules, or running the optimizer as a background service.</p>
<h3>🔧 Available Options</h3>

Argument | Description
---- | ----
--report (-r) | Generates a textual report of the optimized charge schedule. Outputs detailed hourly decisions, SoC, and cost summary.
--chart (-c) | Produces a visual chart of the charge/discharge schedule. Useful for quick analysis or presentation.
--service (-s) | Runs the optimizer as a background service. Ideal for continuous operation on devices like Raspberry Pi.

<h3>🧪 Example Usage</h3>
<pre><code class="language-bash">./hwco --report
</code></pre>
Example output:

```
Starting calculation of optimal charging schedule...
[12:42:55 INF] Requesting latest power measurement from Homewizard P1 meter...
-----------------------------------------------------------
Current battery mode:                         standby
Total battery capacity:                       2.7 kWh
Current state of charge (combined):           2.0790 kWh
Current house power consumption / production: -3239 Watt
Current tariff:                               23.1508 / kWh
Lowest tariff today:                          22.8471 / kWh
Highest tariff today:                         57.0780 / kWh
Charging efficiency:                          75 %
Discharging efficiency:                       100 %
-----------------------------------------------------------
Starting calculation of optimal charging schedule...
-----------------------------------------------------------
Local time  | C | D |  CQ   |  DQ   |  SoC | Tariff
29/09 12:00 |   |   |  0.00 |  0.00 | 2.08 | 23.15079
29/09 13:00 | Y |   |  0.43 |  0.00 | 2.08 | 22.84707
29/09 14:00 |   |   |  0.00 |  0.00 | 2.40 | 23.30930
29/09 15:00 |   |   |  0.00 |  0.00 | 2.40 | 23.87316
29/09 16:00 |   |   |  0.00 |  0.00 | 2.40 | 24.93433
29/09 17:00 |   |   |  0.00 |  0.00 | 2.40 | 29.41133
29/09 18:00 |   | Y |  0.00 |  0.80 | 2.40 | 46.10933
29/09 19:00 |   | Y |  0.00 |  0.80 | 1.60 | 57.07798
29/09 20:00 |   | Y |  0.00 |  0.80 | 0.80 | 34.15937
29/09 21:00 |   |   |  0.00 |  0.00 | 0.00 | 28.51714
29/09 22:00 |   |   |  0.00 |  0.00 | 0.00 | 26.84613
29/09 23:00 |   |   |  0.00 |  0.00 | 0.00 | 25.50787
-----------------------------------------------------------
Total charging cost:   €  0.10
Total discharge cost:  €  1.10
Net cost:              € -1.00
-----------------------------------------------------------
```

<p>Generates a full optimization report in the console.</p>
<pre><code class="language-bash">./hwco --chart
</code></pre>
Example output:
<img width="1200" height="600" alt="battery-schedule-29-09-2025-125641" src="https://github.com/user-attachments/assets/84e09953-a233-40a0-9de5-129f52d73422" />
<p>Displays a graphical representation of the schedule.</p>
<pre><code class="language-bash">./hwco --service
</code></pre>
<p>Starts the application in service mode, polling and optimizing at regular intervals.</p>
<hr>
</body>
</html>

