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
<p>Generates a full optimization report in the console.</p>
<pre><code class="language-bash">./hwco --chart
</code></pre>
<p>Displays a graphical representation of the schedule.</p>
<pre><code class="language-bash">./hwco --service
</code></pre>
<p>Starts the application in service mode, polling and optimizing at regular intervals.</p>
<hr>
<!--EndFragment-->
</body>
</html>