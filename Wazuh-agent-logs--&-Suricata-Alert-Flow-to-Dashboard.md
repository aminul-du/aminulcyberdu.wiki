<html>
<body>
<!--StartFragment--><html><head></head><body><p>Sure! Here's a <strong>step-by-step text-based flowchart</strong> that describes the <strong>detailed process flow</strong> for both:</p>
<ol>
<li>
<p><strong>Suricata alerts → Dashboard</strong>, and</p>
</li>
<li>
<p><strong>Wazuh agent logs → Dashboard</strong>,</p>
</li>
</ol>
<p>using the <strong>ELK-based Wazuh SIEM stack</strong> (with tools &amp; versions included).</p>
<hr>
<h2>🔁 FLOW 1: <strong>Suricata Alert Flow to Dashboard</strong></h2>
<p>(When a Suricata rule is triggered)</p>
<pre><code>1. Suricata (v6.x)
   └─ Detects suspicious network activity
       └─ Writes alert to `eve.json`

2. Filebeat OSS (v7.10.2)
   └─ Tails the `eve.json` file
       └─ Parses and forwards logs to Elasticsearch

3. Elasticsearch OSS (v7.10.2)
   └─ Indexes Suricata alert data
       └─ Stores data in searchable format

4. Kibana (v7.10.2) + Wazuh Plugin (v4.12.0)
   └─ Visualizes Suricata alerts (via saved searches, dashboards, etc.)
</code></pre>
<p>➡️ <strong>Result:</strong> Suricata alerts are visible on the Kibana dashboard, possibly with custom dashboards or via prebuilt templates if configured.</p>
<hr>
<h2>🔁 FLOW 2: <strong>Wazuh Agent Log Flow to Dashboard</strong></h2>
<p>(When a Wazuh Agent sends logs)</p>
<pre><code>1. Wazuh Agent (v4.12.0)
   └─ Collects system, file integrity, login, or security logs
       └─ Sends logs to Wazuh Manager

2. Wazuh Manager (v4.12.0)
   └─ Receives logs
       └─ Applies rules &amp; decoders
           └─ Generates security alerts (if rules match)

3. Filebeat OSS (v7.10.2)
   └─ Reads Wazuh alert logs (typically from `/var/ossec/logs/alerts/alerts.json`)
       └─ Forwards to Elasticsearch

4. Elasticsearch OSS (v7.10.2)
   └─ Indexes Wazuh alerts and logs
       └─ Makes data searchable

5. Kibana (v7.10.2) + Wazuh Plugin (v4.12.0)
   └─ Visualizes Wazuh alerts in the Wazuh app (custom dashboards, alerts, timelines)
</code></pre>
<p>➡️ <strong>Result:</strong> Wazuh agent-generated alerts and logs are searchable and visualized in the Kibana UI under the Wazuh app/plugin.</p>
<hr>
<h2>✅ Summary Table</h2>

Flow Origin | Processing Path | Final Destination
-- | -- | --
Suricata | Suricata → Filebeat → Elasticsearch → Kibana (custom dashboards) | Visible as alerts/logs
Wazuh Agent | Wazuh Agent → Wazuh Manager → Filebeat → Elasticsearch → Kibana (Wazuh plugin) | Visible under Wazuh app


<hr>
<p>Would you like me to turn this into a <strong>visual image/flowchart diagram</strong> as well?</p></body></html><!--EndFragment-->
</body>
</html>