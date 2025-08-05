<html>
<body>
<!--StartFragment--><html><head></head><body><p>Sure! Below is a <strong>text-based flowchart</strong> that shows the <strong>workflow and version-specific tools</strong> for a complete SIEM system, starting from <strong>Wazuh agents</strong> and <strong>Suricata</strong>, going through <strong>ELK</strong>, and ending at the <strong>Dashboard</strong>.</p>
<hr>
<h3>🔁 <strong>Flowchart: Wazuh + Suricata SIEM Architecture (ELK Stack Version)</strong></h3>
<pre><code>+--------------------+
| Wazuh Agent        |  (v4.12.0)
| - Logs             |
+--------+-----------+
         |
         v
+--------+-----------+
| Wazuh Manager      |  (v4.12.0)
| - Receives Agent   |
|   logs &amp; alerts    |
+--------+-----------+
         |
         v
+--------+-----------+              +----------------------+
| Filebeat OSS       | &lt;---------+ | Suricata             |  (v6.x)
| (v7.10.2)           |           | | - Outputs eve.json   |
| - Ships to ES       |           +------------------------+
+--------+-----------+
         |
         v
+---------------------+
| Elasticsearch OSS   |  (v7.10.2)
| - Stores logs       |
+---------------------+
         |
         v
+---------------------+
| Kibana              |  (v7.10.2)
| + Wazuh Plugin      |  (v4.12.0)
| - Dashboard for     |
|   Wazuh &amp; Suricata  |
|   alerts            |
+---------------------+
</code></pre>
<hr>
<h3>📦 <strong>Component List with Versions</strong></h3>

Component | Version | Role
-- | -- | --
Wazuh Agent | 4.12.0 | Collects logs from hosts
Wazuh Manager | 4.12.0 | Analyzes logs and generates alerts
Suricata | 6.x | Network IDS; outputs alerts to eve.json
Filebeat OSS | 7.10.2 | Ships logs and alerts to Elasticsearch
Elasticsearch OSS | 7.10.2 | Stores logs and alert data
Kibana | 7.10.2 | Visualizes data from Elasticsearch
Wazuh Kibana Plugin | 4.12.0 | Integrates Wazuh data into Kibana


<hr>
<h3>📌 Notes:</h3>
<ul>
<li>
<p>Ensure version <strong>compatibility between ELK and Wazuh plugin</strong>.</p>
</li>
<li>
<p>For <strong>Suricata</strong>, use Filebeat to tail and forward <code inline="">eve.json</code> to Elasticsearch.</p>
</li>
<li>
<p>Custom <strong>decoders/rules</strong> may be needed in Wazuh Manager to correlate Suricata data if not normalized.</p>
</li>
</ul>
<p>Let me know if you want a version using <strong>OpenSearch</strong> + <strong>Wazuh Dashboard</strong> instead of Kibana.</p></body></html><!--EndFragment-->
</body>
</html>