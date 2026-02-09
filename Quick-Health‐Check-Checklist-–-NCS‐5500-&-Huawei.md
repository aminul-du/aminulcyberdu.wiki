# 📝 Quick Health-Check Checklist – NCS-5500 & Huawei 

| Area                    | Device         | Command                                                                                 | What to Check                | Recommended Threshold / Note         | Frequency                          |
| ----------------------- | -------------- | --------------------------------------------------------------------------------------- | ---------------------------- | ------------------------------------ | ---------------------------------- |
| **Platform & Hardware** | Cisco / Huawei | `show platform` / `display version`                                                     | Chassis, line cards, modules | All slots online, no hardware errors | Daily / After reboot               |
|                         | Cisco / Huawei | `show inventory` / `display device`                                                     | Installed cards/modules      | Validate installed hardware          | Initial deployment / After changes |
|                         | Cisco / Huawei | `show environment all` / `display environment`                                          | PSU, fans, temperature       | No critical alarms, temp < 70°C      | Daily                              |
|                         | Cisco / Huawei | `show alarms` / `display alarm active`                                                  | Active alarms                | 0 critical alarms                    | Daily / When alert                 |
| **CPU & Memory**        | Cisco / Huawei | `show processes cpu` / `display cpu-usage`                                              | CPU load                     | < 70% normal, spikes ok if short     | Daily / High load                  |
|                         | Cisco / Huawei | `show memory summary` / `display memory`                                                | Memory usage                 | < 70% normal, check leaks            | Daily                              |
|                         | Cisco / Huawei | `show processes blocked` / `display process-redundancy`                                 | Stuck processes              | None                                 | When slowness observed             |
| **Interfaces & Optics** | Cisco / Huawei | `show interfaces brief` / `display interface brief`                                     | Up/Down interfaces           | All operational                      | Daily                              |
|                         | Cisco / Huawei | `show interfaces counters errors` / `display interface counters`                        | CRC, errors, discards        | Errors = 0 or minimal                | Daily / On error                   |
|                         | Cisco / Huawei | `show controllers optics all` / `display transceiver interface all`                     | Optical power, signal health | Within vendor thresholds             | Daily / On link issues             |
| **NPU / ASIC / TCAM**   | Cisco / Huawei | `show controllers npu all` / `display packet-filter statistics`                         | NPU/ASIC status              | No drops, all NPUs online            | Daily / When traffic high          |
|                         | Cisco / Huawei | `show controllers npu internaltcam / externaltcam` / `display packet-filter statistics` | TCAM / ACL usage             | < 80% usage                          | When scaling policies/ACLs         |
|                         | Cisco / Huawei | `show dpa drops all` / `display traffic statistics`                                     | Forwarding drops             | Drops should be 0 normally           | During traffic spikes              |
| **Routing & MPLS**      | Cisco / Huawei | `show bgp summary` / `display bgp summary`                                              | BGP neighbors, session       | All sessions established             | Daily                              |
|                         | Cisco / Huawei | `show route summary` / `display ip routing-table count`                                 | Routing table size           | Within device capacity               | Daily / Scaling check              |
|                         | Cisco / Huawei | `show mpls forwarding` / `display mpls lsr`                                             | MPLS label programming       | No missing labels                    | During MPLS traffic issues         |
| **QoS / Policy**        | Cisco / Huawei | `show policy-map interface` / `display qos interface`                                   | Queues & policy map          | Drops minimal, within limits         | Daily / High traffic               |
|                         | Cisco / Huawei | `show qos interface statistics` / `display qos statistics`                              | Shaping, drops               | Verify applied policies              | During congestion                  |
| **Fabric / Backplane**  | Cisco / Huawei | `show controllers fabric health` / `display fabric status`                              | Fabric plane / backplane     | No congestion                        | During high throughput             |
|                         | Cisco / Huawei | `show controllers fabric drops` / `display fabric traffic`                              | Drops inside fabric          | Drops minimal                        | Daily / Performance check          |
| **Redundancy & HA**     | Cisco / Huawei | `show redundancy summary` / `display redundancy`                                        | RP/MPU, line card failover   | All standby ready                    | Daily / After failover             |
|                         | Cisco / Huawei | `show process restart history` / `display process-redundancy`                           | Process failover             | No repeated restarts                 | During instability                 |
| **Software & Logs**     | Cisco / Huawei | `show version` / `display version`                                                      | Software & patch version     | Latest approved patch                | After upgrade / Weekly             |
|                         | Cisco / Huawei | `show crashes` / `display crashinfo`                                                    | System crash history         | No unexpected crashes                | Weekly / When unstable             |
|                         | Cisco / Huawei | `show logging last 100` / `display logbuffer`                                           | System logs                  | No critical errors                   | Daily / Troubleshooting            |
| **Connectivity Tests**  | Cisco / Huawei | `ping / ping mpls`                                                                      | IP/MPLS reachability         | Should succeed                       | When troubleshooting               |
|                         | Cisco / Huawei | `traceroute / traceroute mpls`                                                          | Path verification            | Verify correct path                  | When routing issues                |

---

### ✅ Quick Reference / Pass-Fail Criteria

* **PASS:** CPU < 70%, memory < 70%, no critical alarms, interfaces up, drops minimal
* **WARNING:** CPU 70–85%, memory 70–85%, minor interface errors, some drops
* **FAIL / ACTION REQUIRED:** CPU > 85%, memory > 85%, hardware/alarm critical, persistent drops

---

### 🕒 Recommended Frequency

| Check Type                 | Frequency                                          |
| -------------------------- | -------------------------------------------------- |
| Core system / CPU / Memory | Daily                                              |
| Interfaces / Optics        | Daily or after changes                             |
| NPU / TCAM / Policy        | During scaling, high traffic, or ACL/route updates |
| Fabric / Backplane         | During high throughput / quarterly                 |
| Redundancy & HA            | Daily / After failover                             |
| Software & Logs            | Weekly / After upgrade                             |
| Connectivity Tests         | As needed                                          |

---

This **one-page checklist** lets engineers quickly:

* Detect **hardware issues**
* Monitor **CPU, memory, NPU, and TCAM**
* Verify **routing, MPLS, and QoS**
* Ensure **redundancy and HA**
* Run **connectivity tests**

Everything needed for **proactive monitoring, troubleshooting, and scale planning**.
