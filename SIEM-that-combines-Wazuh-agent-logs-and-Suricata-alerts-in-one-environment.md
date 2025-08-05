Good—here’s a practical path forward, with a version-aligned stack and what you should do to get a working SIEM that combines **Wazuh agent logs** and **Suricata alerts** in one environment, plus guidance for testing on a single machine.

---

## 1. Recommended “perfect” version-aligned stack (current stable approach)

### Core SIEM stack (modern, supported, avoids your Kibana/plugin mismatch)

* **Wazuh central components:** **4.12.0** (manager, indexer, dashboard). This version is built around **OpenSearch 2.19.1** and **Wazuh Dashboard**, not Kibana, because the Kibana plugin compatibility path is brittle and outdated. Using the built-in stack removes the Kibana-plugin version mismatch. ([[Wazuh Documentation](https://documentation.wazuh.com/current/release-notes/release-4-12-0.html?utm_source=chatgpt.com)][1]) ([[Wazuh Documentation](https://documentation.wazuh.com/current/upgrade-guide/index.html?utm_source=chatgpt.com)][2])
* **Wazuh agents:** **4.12.0** to match the central components exactly. Central and agent versions must be compatible; manager must be same or newer. ([[Wazuh Documentation](https://documentation.wazuh.com/current/upgrade-guide/index.html?utm_source=chatgpt.com)][2])
* **Indexer:** the Wazuh 4.12.0 indexer uses OpenSearch 2.19.1 (breaking change from earlier Elastic-based setups). Do **not** try to mix Elasticsearch/Kibana 7.x with Wazuh 4.12.0—those are incompatible. ([[Wazuh Documentation](https://documentation.wazuh.com/current/release-notes/release-4-12-0.html?utm_source=chatgpt.com)][1])
* **Dashboard:** Use **Wazuh Dashboard 4.12.0** (instead of the old Kibana + plugin approach) to avoid the “plugin/API version mismatch” problems. ([[GitHub](https://github.com/wazuh/wazuh-dashboard-plugins/issues/5752?utm_source=chatgpt.com)][3])

### Log collection / enrichment

* **Filebeat (OSS) 7.10.2:** Official compatibility notes indicate the Wazuh indexer 4.12.0 expects Filebeat-OSS 7.10.2 for certain ingestion patterns; use that for any external log shipping (e.g., pulling Suricata’s output if you want to normalize before handing to Wazuh). ([[Wazuh Documentation](https://documentation.wazuh.com/current/upgrade-guide/index.html?utm_source=chatgpt.com)][2])

### IDS integration

* **Suricata:** Latest stable Suricata (e.g., 6.x series as of mid-2025) to generate network alerts in `eve.json`. You can consume Suricata output via:

  * Direct ingestion into Wazuh by creating a custom decoders/rules pipeline, or
  * Shipping `eve.json` through Filebeat (tailing and parsing) into the Wazuh indexer/OpenSearch so alerts appear alongside other security data.

  (You’ll map Suricata fields into Wazuh for correlation—there are community examples of ingesting Suricata via Filebeat into Elasticsearch/OpenSearch for SIEM use; adapt those to the Wazuh dashboard.)

### Runtime dependencies

* **OpenJDK:** The current Wazuh/OpenSearch stack bundles its own Java runtime; you generally don’t need to manage a separate OpenJDK unless you have auxiliary components. If you do need Java for custom scripts/tools, stick to **Java 17+** only if required—avoid mixing with Elasticsearch 7.x expectations since you're on OpenSearch. (Your earlier use of OpenJDK 11.0.27 was likely from trying the older Elastic/Kibana path, which is why version mismatches surfaced.)
* **Node.js:** Not required for core Wazuh + Suricata SIEM. Only use it if you have custom alert enrichment or dashboard integrations you’re scripting yourself.

---

## 2. Why this path?

* **Avoid Kibana plugin mismatch:** Earlier setups that used Elasticsearch 7.x + Kibana needed strict pairing of plugin versions (and even then were fragile). The Wazuh 4.12+ upstream moved to OpenSearch/Dashboard to eliminate that class of misalignment. ([[GitHub](https://github.com/wazuh/wazuh-dashboard-plugins/issues/5752?utm_source=chatgpt.com)][3], [[Wazuh Documentation](https://documentation.wazuh.com/current/upgrade-guide/index.html?utm_source=chatgpt.com)][2])
* **Single-version central components:** Wazuh requires identical central component versions; mixing versions leads to errors or unsupported states. ([[Wazuh Documentation](https://documentation.wazuh.com/current/upgrade-guide/index.html?utm_source=chatgpt.com)][2])

---

## 3. Suggested architecture for a single-machine test (all-in-one lab)

1. **Deploy Wazuh all-in-one** using the official Docker Compose or package installer for 4.12.0. That gives you manager + indexer (OpenSearch) + dashboard prewired. ([[Wazuh Documentation](https://documentation.wazuh.com/current/upgrade-guide/index.html?utm_source=chatgpt.com)][2])
2. **Install Wazuh agent** on the same host (or separate container) and register it to the manager.
3. **Install Suricata** on the same machine, configure it to output to `eve.json`.
4. **Ship Suricata output:**

   * Option A: Use **Filebeat OSS 7.10.2** to tail/parse `eve.json` and forward into OpenSearch, then create Wazuh rules to correlate or ingest.
   * Option B: Write a lightweight parser that converts Suricata alerts into a format Wazuh can ingest natively (e.g., via custom rules/decoders).
5. **Correlate in Dashboard:** Create alerts/dashboards in Wazuh Dashboard that surface both agent log anomalies and Suricata network alerts.

---

## 4. Minimal hardware for testing (single machine lab)

* **CPU:** 4 vCPUs (higher if you simulate heavy traffic)
* **RAM:** 16 GB RAM minimum for decent responsiveness; 32 GB preferred if you ingest moderate volume.
* **Storage:** SSD with at least 100 GB free; SIEM indexes grow. Configure OpenSearch retention appropriately in lab.
* **OS:** Ubuntu 22.04 LTS (you already moved here, which is good for compatibility).

For production sizing, scale each component (indexer, manager, agents) to dedicated hosts and tune based on log volume.

---

## 5. Next actionable steps for you

1. **Drop the Elasticsearch/Kibana 7.x + plugin path** for 4.12.0; migrate to the built-in OpenSearch + Wazuh Dashboard stack.
2. **Install Wazuh 4.12.0 central components** on Ubuntu 22.04 (follow the official install/upgrade guide). ([[Wazuh Documentation](https://documentation.wazuh.com/current/upgrade-guide/index.html?utm_source=chatgpt.com)][2])
3. **Install and register Wazuh agent 4.12.0**.
4. **Deploy Suricata**, configure its `eve.json`.
5. **Install Filebeat OSS 7.10.2** to ship Suricata logs (or build the minimal ingestion bridge you prefer).
6. **Build or adapt correlation rules** in Wazuh for Suricata-derived events.
7. **Test end-to-end in dashboard**, tuning alert thresholds.

---

## 6. Optional alternatives / fallback

* If you *must* use Elasticsearch/Kibana instead of OpenSearch (e.g., due to existing dependencies), you'd have to downgrade to a Wazuh version compatible with the Elastic Stack path (e.g., something like **Wazuh 4.4.x** with **Elasticsearch/Kibana 7.17.9**), but that is older, has no access to newer features (and future upgrades are harder). ([[Reddit](https://www.reddit.com/r/Wazuh/comments/1ar07p4/whats_the_best_install_method_when_elastic_and/?utm_source=chatgpt.com)][4], [[GitHub](https://github.com/wazuh/wazuh-dashboard-plugins/issues/5752?utm_source=chatgpt.com)][3])

---

Would you like a concise diagram/flowchart next (ASCII, Mermaid, or a draft you can iterate), and do you want a sample docker-compose lab manifest for the all-in-one test?

[1]: https://documentation.wazuh.com/current/release-notes/release-4-12-0.html?utm_source=chatgpt.com "4.12.0 Release notes - 7 May 2025 - 4.x"
[2]: https://documentation.wazuh.com/current/upgrade-guide/index.html?utm_source=chatgpt.com "Upgrade guide"
[3]: https://github.com/wazuh/wazuh-dashboard-plugins/issues/5752?utm_source=chatgpt.com "Plugin installation was unsuccessful due to error \"Plugin ..."
[4]: https://www.reddit.com/r/Wazuh/comments/1ar07p4/whats_the_best_install_method_when_elastic_and/?utm_source=chatgpt.com "What's the best install method when Elastic and Kibana are ..."