<html>
<body>
<!--StartFragment--><html><head></head><body><p>Here is a <strong>comparison table</strong> to help you decide between the <strong>Old ELK-based Wazuh stack</strong> vs. the <strong>New Wazuh-native (OpenSearch) SIEM stack</strong>, based on your goal: tracking <strong>Wazuh agent logs</strong> and <strong>Suricata alerts</strong> in one environment.</p>

Component | Legacy Stack (ELK + Wazuh Plugin) | Modern Stack (Wazuh 4.12.0 + OpenSearch) | Remarks / Recommendation
-- | -- | -- | --
Core Version | Wazuh 4.2–4.5 + ELK 7.10.x–7.17.x | Wazuh 4.12.0 | Modern Wazuh includes its own dashboard & indexer; no plugin needed
Search Engine | Elasticsearch 7.10.2 OSS or 7.17.x (non-OSS) | OpenSearch 2.19.1 (bundled with Wazuh 4.12.0) | Wazuh no longer supports Elasticsearch; use OpenSearch
Dashboard UI | Kibana 7.x + wazuh-kibana-plugin | Wazuh Dashboard (OpenSearch Dashboards) | Wazuh Dashboard is native and stable; avoids plugin version mismatch
Plugin Dependency | Requires exact Kibana plugin version match (e.g., 4.5.2) | No external plugin needed | Plugin mismatches caused your recent issue
Wazuh Manager | 4.2.x–4.5.x | 4.12.0 | Always match manager, agent, and dashboard versions
Wazuh Agent | 4.2.x–4.5.x | 4.12.0 | Compatible with manager only if versions match or manager is newer
Suricata Integration | Custom decoder + Filebeat or ingest pipeline | Same approach, compatible with OpenSearch stack | Use Filebeat to ship eve.json, or parse directly
Filebeat | Filebeat OSS 7.10.2 (for ingestion of external logs like Suricata) | Same (7.10.2 OSS) | Still works with OpenSearch (was forked before license change)
Java Runtime (JDK) | OpenJDK 11.x required for Elasticsearch & Kibana | Bundled with OpenSearch 2.x (no need to install separately) | Less manual management in new stack
Node.js | Needed for Kibana in old stack (for building plugins) | Not required | Simpler deployment in OpenSearch-based stack
Community Support | Less focus after license change of Elasticsearch | Active development, OpenSearch + Wazuh community | Wazuh's official stack is now OpenSearch-based
Stability | Frequent plugin compatibility issues | Stable, version-aligned all-in-one stack | Recommended for new deployments
Best For | Legacy users with existing ELK setups | New SIEM setups, better future-proofing | Recommended for you


<hr>
<h3>✅ <strong>Your Case (Recommendation):</strong></h3>
<p>Use the <strong>Modern Wazuh Stack with OpenSearch (Wazuh 4.12.0)</strong>. It avoids plugin mismatches, is actively maintained, and is easier to deploy and scale.</p>
<p>Let me know if you want a <strong>diagram</strong>, <strong>sample config</strong>, or <strong>deployment plan</strong> next.</p></body></html><!--EndFragment-->
</body>
</html>