
# ✅ Recommended Health-Check Order – Huawei VRP (NE40E / NetEngine 8000)

1. **System & Hardware** – Check chassis, line cards, MPU/IPU, SFU, LPU, and alarms.
2. **CPU & Memory** – Verify CPU load, memory usage, and process health.
3. **Interfaces & Optics** – Check interface status, errors, drops, and optical modules.
4. **ASIC / TCAM / Packet Forwarding** – Check forwarding plane health and resource usage.
5. **Routing & MPLS / TE** – Verify BGP, IGP, MPLS LDP, and TE tunnels.
6. **QoS & Policy** – Check traffic queues, policy maps, and drops.
7. **Fabric / Backplane** – Check SFU / LPU fabric traffic and congestion.
8. **Redundancy & HA** – Verify MPU/BKP failover, SFU redundancy, and VRP HA.
9. **Software & Logs** – Check VRP version, patches, crashes, and logs.
10. **Connectivity Tests** – Ping/traceroute to validate reachability.

---

# 📋 Summary Table – Huawei VRP (NE40E & NetEngine 8000)

| Area                                | Command                              | Purpose                                              | Use Case                                 | When to Run / Recommendation                  |
| ----------------------------------- | ------------------------------------ | ---------------------------------------------------- | ---------------------------------------- | --------------------------------------------- |
| **System & Hardware**               | `display version`                    | Shows VRP version, patch, uptime, and hardware slots | Confirm platform version and uptime      | Daily, after reboot, or before maintenance    |
|                                     | `display device`                     | List all active devices (MPU/IPU, SFU, LPU)          | Verify installed line cards and modules  | Initial deployment or after hardware changes  |
|                                     | `display alarm active`               | Shows all active alarms                              | Detect hardware faults                   | Immediately when alarms appear or daily       |
|                                     | `display environment`                | PSU, fan, temperature, voltage                       | Check environmental health               | Daily or when alarms triggered                |
| **CPU & Memory**                    | `display cpu-usage`                  | CPU load per slot                                    | Detect high CPU or processing bottleneck | Daily or during slowness                      |
|                                     | `display memory`                     | Memory usage summary                                 | Detect memory leaks or pressure          | Daily or during instability                   |
| **Interfaces & Optics**             | `display interface brief`            | Interface operational status                         | Quickly verify up/down status            | Daily or after config changes                 |
|                                     | `display interface`                  | Detailed interface info                              | Troubleshoot errors or packet loss       | When link issues occur                        |
|                                     | `display interface counters`         | CRC, errors, discards                                | Identify physical layer issues           | Periodic monitoring or troubleshooting        |
|                                     | `display transceiver interface all`  | Optical power and signal health                      | Verify transceivers                      | When interface errors or flaps                |
| **ASIC / TCAM / Packet Forwarding** | `display packet-filter statistics`   | TCAM/ACL usage                                       | Identify ACL / policy scale issues       | During large ACL deployments or drops         |
|                                     | `display traffic statistics`         | Forwarding plane traffic                             | Identify congestion on specific ports    | When throughput issues occur                  |
|                                     | `display ip routing-table count`     | Check routing table entries                          | Validate scale capacity                  | During routing issues                         |
| **Routing & MPLS / TE**             | `display bgp summary`                | BGP neighbor and session status                      | Verify BGP sessions                      | Daily or route issues                         |
|                                     | `display bgp peer`                   | BGP neighbor details                                 | Troubleshoot flaps or prefix issues      | When BGP instability occurs                   |
|                                     | `display ip routing-table`           | Routing table details                                | Validate routes                          | When route missing or traffic issues          |
|                                     | `display mpls lsr`                   | MPLS label forwarding                                | Check label programming                  | MPLS traffic issues                           |
|                                     | `display mpls ldp peer`              | LDP adjacency                                        | Verify LDP neighbors                     | Daily or MPLS issue                           |
|                                     | `display traffic-engineering tunnel` | TE tunnels status                                    | Check TE tunnel health                   | During SR/TE issues                           |
| **QoS & Policy**                    | `display qos interface`              | QoS applied per interface                            | Verify queues and policy-maps            | When customer complains of slowness           |
|                                     | `display qos statistics`             | Queue drops and shaping                              | Identify congestion points               | During traffic analysis                       |
| **Fabric / Backplane**              | `display fabric status`              | SFU/LPU health                                       | Check fabric plane                       | During high throughput or packet drops        |
|                                     | `display fabric traffic`             | Forwarding plane traffic                             | Identify congestion                      | Performance troubleshooting                   |
| **Redundancy & HA**                 | `display redundancy`                 | MPU/BKP, SFU redundancy status                       | Verify HA configuration                  | Daily or after failover                       |
|                                     | `display process-redundancy`         | VRP process failover                                 | Check process stability                  | When VRP process issues occur                 |
| **Software & Logs**                 | `display patch`                      | Shows patch version applied                          | Verify updates                           | Before/after upgrade                          |
|                                     | `display logbuffer`                  | Recent system logs                                   | Troubleshoot VRP issues                  | Periodically or when error occurs             |
|                                     | `display crashinfo`                  | Crash dump info                                      | Identify stability issues                | When device unstable or rebooted unexpectedly |
| **Connectivity Tests**              | `ping`                               | IP reachability test                                 | Basic connectivity test                  | As needed during troubleshooting              |
|                                     | `traceroute`                         | Path verification                                    | Identify routing path                    | When reachability issues occur                |
|                                     | `ping mpls`                          | MPLS path test                                       | Verify MPLS connectivity                 | MPLS network troubleshooting                  |
|                                     | `traceroute mpls`                    | MPLS path trace                                      | Check MPLS route path                    | MPLS troubleshooting                          |

---

### ✅ Notes & Recommendations:

* **Daily checks:** `display version`, `display environment`, `display cpu-usage`, `display memory`, `display interface brief`, `display redundancy`
* **Troubleshooting:** Run ASIC/TCAM, QoS, fabric, and routing commands when performance issues arise.
* **Before/After Maintenance:** Check software versions, patch, redundancy, and logs.
* **High Traffic / Scaling:** Check TCAM, MPLS LDP, routing table, and traffic statistics.

