# VMware Aria Operations VM Right-Sizing Quick Reference

---

## 1. Overview

Aria Operations provides continuous monitoring, badge-based health/risk/efficiency assessment, and automated right-sizing recommendations for vSphere VMs. By analyzing historical CPU and memory utilization against allocated resources, operators can identify over-provisioned VMs (reclaim capacity) and under-provisioned VMs (prevent performance degradation). This guide condenses the key metrics, decision criteria, and workflow into a quick-reference format for busy operators. Always base decisions on 2-4 weeks of historical data and maintain a 20-30% safety buffer above peak utilization.

---

## 2. Key Metrics Quick Reference

| Metric | Resource | What It Measures | Normal | Warning | Critical |
|--------|----------|-----------------|--------|---------|----------|
| CPU Usage (%) | CPU | Actual CPU time consumed vs. allocated vCPU capacity | 20-70% | < 20% or 70-85% | > 85% |
| CPU Ready (%) | CPU | Time vCPU waits for physical CPU scheduling | <= 5% | 5-10% | > 10% |
| Co-Stop (%) | CPU | Time vCPUs stalled due to co-scheduling failure | < 3% | 3-10% | > 10% |
| Memory Workload (%) | Memory | ESXi memory demand incl. active memory (sampling-based) | < 40% | 40-70% | > 85% |
| Guest Needed Memory | Memory | Guest OS's own assessment of memory requirements (requires VMware Tools) | < 80% of alloc | 80-95% of alloc | > 95% of alloc |
| Balloon (MB) | Memory | Memory reclaimed by vmmemctl balloon driver | 0 MB | < 5% of alloc | > 10% of alloc |
| Swap In/Out (KB/s) | Memory | Pages swapped to/from host .vswp file | 0 KB/s | N/A | Any > 0 is critical |

**Note:** Always install VMware Tools. Without it, memory metrics fall back to ESXi `Consumed`, which can show 90-100% even for idle VMs and leads to incorrect sizing decisions. Use **Guest Needed Memory** as the primary memory sizing metric, not raw Memory Usage %.

---

## 3. Right-Sizing Decision Criteria

| Condition | CPU Indicators | Memory Indicators | Action |
|-----------|---------------|-------------------|--------|
| **Over-provisioned** | Usage < 10-20% sustained; Demand < 30% of allocation; Efficiency badge Red/Yellow; Co-Stop not a concern | Guest Needed << allocated; Workload < 40%; Efficiency badge Red/Yellow | Remove 1-2 vCPUs (one at a time); reduce memory in 25% increments during maintenance window |
| **Well-sized** | Usage 20-70% peak; Ready < 5%; Co-Stop < 3%; Efficiency Green | Workload < 40%; no balloon/swap; Guest Needed close to allocated; Efficiency Green | No change. Continue monitoring. |
| **Under-provisioned** | Usage > 70-80% sustained; Demand >> Usage AND Usage > 70-80%; Ready > 5% | Workload > 85%; guest OOM errors; guest-level swap active | Add 1 vCPU (verify host capacity + NUMA); increase memory allocation |
| **High Co-Stop** (> 10%) | High usage + high Co-Stop | N/A | **Reduce** vCPUs (counter-intuitive but improves performance by easing co-scheduling pressure) |
| **Host memory pressure** (balloon/swap active) | N/A | Balloon > 0 or Swap > 0 on host | Right-size **other** over-provisioned VMs on same host to free capacity |

---

## 4. Workflow

1. **Prepare environment** -- Verify Aria Operations is collecting metrics (5-min intervals), has 2-4 weeks of history, and policies are configured with right-sizing thresholds. Engage stakeholders and define change management process.

2. **Analyze current state** -- Review cluster-level Efficiency and Workload badges. Identify clusters with worst efficiency scores and highest right-sizing potential.

3. **Identify candidates** -- Use Aria Operations built-in "Reclaim" recommendations and filter VMs by Efficiency badge (Red/Yellow). Categorize into Quick Wins (< 10% CPU, < 30% memory), Moderate (10-30% CPU or 30-50% memory), and Complex (databases, VMs with reservations). Exclude VMs with cyclical peaks, active Health issues, or documented special requirements.

4. **Validate and execute** -- Run What-If analysis for proposed changes. Compare with peer VMs. Obtain application owner approval. Execute incrementally during maintenance windows (1-2 vCPUs at a time; memory in 25% steps). Start with a pilot batch.

5. **Monitor continuously** -- Monitor right-sized VMs for 1-2 weeks post-change (watch CPU Ready, balloon/swap, Health badge). Schedule quarterly right-sizing reviews. Feed findings back into provisioning standards.

---

## 5. Percentile Analysis

### Why P95 > Average

Averages hide peaks. A VM idle 20 hours/day at 5% and at 95% for 4 hours averages 20% -- appearing over-provisioned -- but would fail during peaks if sized to average. **P95** (the value below which 95% of data points fall) captures sustained peaks while excluding rare extreme spikes.

### Percentile Thresholds

| Metric | P95 Value | Classification |
|--------|-----------|----------------|
| CPU Usage | < 20% | Over-provisioned |
| CPU Usage | 20-60% | Well-sized |
| CPU Usage | 60-75% | Attention -- monitor |
| CPU Usage | > 75% | Under-provisioned |
| Memory Workload | < 40% | Over-provisioned |
| Memory Workload | 40-70% | Well-sized |
| Memory Workload | 70-80% | Attention -- monitor |
| Memory Workload | > 80% | Under-provisioned |

### Percentile Decision Criteria

| Classification | CPU | Memory | Action |
|----------------|-----|--------|--------|
| Over-provisioned | P95 < 20% AND P50 < 10% | P95 < 20% AND P50 < 10% | Down-size |
| Well-sized | P50: 15-35%, P95: 40-60% | P50: 25-45%, P95: 50-70% | Monitor |
| Under-provisioned | P95 > 75% | P95 > 80% | Up-size |

### How to Get Percentile Data via View

1. Navigate to **Metrics > Views** in Aria Operations.
2. Create a new View (or edit an existing one).
3. Add target metrics: `CPU|Usage (%)`, `Memory|Workload (%)`, etc.
4. Set aggregation to **Percentile** and select P50/P90/P95/P99.
5. Save and drag the View into a dashboard widget.

**Tip:** Set the time range to 30+ days to cover a full business cycle. Use P95 as the default; P99 for mission-critical workloads; P90 for non-critical utility VMs.

---

## 6. Best Practices

- **Use 2-4 weeks of data minimum.** Never size based on a single snapshot. Four weeks captures at least one full business cycle including month-end peaks.
- **Maintain a 20-30% safety buffer above peak utilization.** Target 50-70% utilization during peaks after right-sizing. Use 30-40% buffer for mission-critical applications.
- **Apply changes incrementally.** Remove 1-2 vCPUs at a time, reduce memory in 25% increments. Monitor 1-2 weeks between changes. Always pilot on a small batch first.
- **Keep vCPU count within a single NUMA node.** Exceeding per-node core count causes cross-node latency. In vSphere 6.5+, vNUMA topology is automatic -- do NOT enable vCPU Hot Add as it disables vNUMA entirely.
- **Coordinate with application owners.** Check database buffer pools, JVM heap settings, and application caches before reducing memory. Adjust application configs to match new allocation.

---

## 7. Adjustment Safety Rules

| Rule | CPU | Memory |
|------|-----|--------|
| **Reduce increment** | Remove 1-2 vCPUs per change | Reduce by 25% per change |
| **Cooldown period** | Monitor 1-2 weeks before next change | Monitor 1-2 weeks before next change |
| **Downtime required** | vCPU hot-remove supported in some OS; reboot may be needed | vSphere does NOT support memory hot-remove; VM shutdown required |
| **Prerequisite check** | Verify host has capacity for up-size; check NUMA node core count; vCPU:pCPU ratio < 4:1 | Verify host free memory; check app configs (JVM heap, DB buffer pool, caches) |
| **Rollback trigger** | CPU Ready > 10%; Health badge degrades; app complaints | Balloon/swap activity; guest OOM errors; Health badge degrades |
| **Safety buffer target** | Peak utilization 50-70% after change | Peak utilization 50-70% after change |
| **Co-Stop exception** | If Co-Stop > 10%, reducing vCPUs can *improve* performance | N/A |

---

*Concise Quick Reference -- Derived from the full VMware Aria Operations VM Right-Sizing Guide (v1.0, June 2026)*
