# Experimental Analysis of Real-World Operating Systems
> **Operating Systems Final Project • Week 4 Checkpoint**  
> **Topic 1:** Anomaly Detection, Fault-Injection Correlation & Root Cause Analysis (OpenStack & Linux)

---

## 1. Ground-Truth Anomaly Mapping & Sessionization (Task 4.1)

### 1.1 Instance-Level Session Reconstruction
Building upon the structured templates and component-level temporal baselines established in Weeks 2 and 3, Week 4 correlates the parsed OpenStack log traces (`openstack_normal1.log`, `openstack_normal2.log`, and `openstack_abnormal.log`) against the repository's ground-truth label file (`anomaly_labels.txt`). By extracting 32-character hexadecimal Virtual Machine (VM) `instance_id` UUIDs from event payloads, individual log entries were grouped into lifecycle execution sessions.

| Metric | Value | Description |
| :--- | :---: | :--- |
| **Total VM Sessions** | **2,069** | Reconstructed via instance UUIDs |
| **Labeled Anomaly VMs** | **503** | 18,434 records in abnormal trace |
| **Unique Event Templates** | **43** | Drain-extracted log signatures |
| **Best Detection F1-Score** | **0.964** | Random Forest on Event Count Matrix |

---

### 1.2 Week 2 Exploratory Baselines (OpenStack Activity, Templates & Components)
To anchor Week 4's session-level anomaly modeling, the three core exploratory visualizations generated in Week 2 establish the temporal burst patterns, template frequency skew, and active OS service components across the OpenStack traces:

![OpenStack System Log Activity Over Time (1-Minute Intervals)](assets/chart1_activity_over_time.png)
> **Chart 1 (Week 2): OpenStack System Log Activity Over Time (1-Minute Intervals).**  
> Illustrates bursty operational windows (~135–170 events/min), quiescent intervals, and background heartbeat phases across the multi-day observation trace.

| Template Distribution | Component Breakdown |
| :---: | :---: |
| ![Top 10 Recurring Log Message Template Distribution](assets/chart2_template_distribution.png) | ![OS Service Component Distribution](assets/chart3_component_distribution.png) |
| **Chart 2 (Week 2): Top 10 Recurring Log Message Template Distribution.**<br>Drain-parsed template ranking showing extreme head dominance (Rank #1 exceeds 67,000 log lines) versus long-tail fault signatures. | **Chart 3 (Week 2): Active OS Service Components.**<br>Distribution of log events across core OpenStack subsystems (e.g., Nova Compute, Neutron, etc.). |

