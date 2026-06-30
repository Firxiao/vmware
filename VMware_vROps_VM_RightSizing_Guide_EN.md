# VMware vROps VM Right-Sizing Guide

## Table of Contents

1. [Overview](#1-overview)
2. [Theoretical Foundation](#2-theoretical-foundation)
3. [CPU Metrics in Detail](#3-cpu-metrics-in-detail)
4. [Memory Metrics in Detail](#4-memory-metrics-in-detail)
5. [Practice Guide](#5-practice-guide)
6. [Percentile-Based Utilization Analysis](#6-percentile-based-utilization-analysis)
7. [Quick Reference Card](#7-quick-reference-card)
8. [References](#8-references)

---

## 1. Overview

### 1.1 Problem Statement

Virtual machine right-sizing is one of the most critical and persistent challenges in VMware vSphere environments. Over-provisioned virtual machines waste expensive hardware resources -- CPU cycles, memory capacity, storage I/O, and network bandwidth -- leading to inflated infrastructure costs, reduced host density, and diminished return on investment. Under-provisioned virtual machines, on the other hand, suffer from performance degradation, application latency, and end-user dissatisfaction that can directly impact business operations.

The root cause of this problem is straightforward: VMs are typically configured at creation time based on estimated peak requirements, often with a generous safety margin. Over time, actual workloads evolve, but VM configurations remain static. Applications are deployed, upgraded, or retired, and their resource consumption profiles change -- yet the allocated CPU and memory seldom keep pace. This creates a growing gap between what is allocated and what is actually needed.

In large environments with hundreds or thousands of VMs, manually auditing and adjusting each VM's configuration is impractical. Administrators lack the visibility into historical utilization patterns, the time to perform detailed analysis, and the confidence to make sizing changes without risking application performance. Without a systematic, data-driven approach, right-sizing efforts are either abandoned entirely or performed sporadically based on guesswork, which can cause more harm than good.

The business impact is significant:

- **Cost inefficiency:** Over-provisioned VMs consume host resources that could otherwise host additional workloads, forcing organizations to purchase and maintain more physical servers, licenses, and datacenter footprint than necessary.
- **Performance risk:** Under-provisioned VMs contend for scarce resources, leading to CPU ready time, memory ballooning, swapping, and ultimately SLA violations.
- **Operational overhead:** Without automation and visibility, administrators spend excessive time on reactive troubleshooting instead of proactive optimization.
- **Licensing costs:** VMware licensing is typically based on physical CPU or per-VM entitlements. Over-provisioning directly inflates software licensing costs.

### 1.2 The Role of vRealize Operations Manager (vROps)

VMware vRealize Operations Manager (vROps) is the purpose-built operations management platform for vSphere environments that directly addresses the right-sizing challenge. It provides continuous, automated monitoring, intelligent analytics, and actionable recommendations that transform VM right-sizing from a manual, error-prone process into a systematic, data-driven discipline.

vROps delivers the following capabilities that are essential for effective right-sizing:

**Comprehensive Metric Collection:** vROps collects thousands of metrics across every layer of the infrastructure -- from individual VMs and their guest operating systems, to hosts, clusters, and datastores. For right-sizing, the most critical metrics include CPU usage, CPU demand, CPU ready time, memory usage, memory workload, balloon activity, swap rates, and guest-level resource consumption. These metrics are collected at configurable intervals (typically every 5 minutes for standard and every 20 seconds for real-time), providing a rich historical dataset for analysis.

**Badge System:** vROps distills the vast quantity of collected data into intuitive, color-coded badges that provide an at-a-glance assessment of object health, risk, efficiency, and workload. These badges use a scoring methodology that enables administrators to quickly identify VMs that are candidates for right-sizing -- specifically those with poor efficiency scores or high workload scores -- without manually reviewing individual metrics.

**Capacity Analytics:** vROps performs predictive capacity analysis using both demand-based and allocation-based methodologies. It can forecast when a cluster will run out of capacity based on current growth trends, and model the impact of right-sizing actions on overall infrastructure capacity. This allows administrators to prioritize right-sizing efforts where they will have the greatest impact.

**Automated Right-Sizing Recommendations:** One of vROps's most powerful features is its ability to generate automated right-sizing recommendations. By analyzing historical utilization patterns and applying configurable policies, vROps can identify VMs that are over-provisioned or under-provisioned and suggest specific configuration changes -- such as removing vCPUs, reducing memory, or adding resources. These recommendations can be reviewed, approved, and in some cases executed directly from the vROps interface.

**What-If Analysis:** Before committing to any right-sizing changes, vROps allows administrators to perform what-if scenario analysis. This feature models the potential impact of resource changes on VM and cluster performance, helping administrators validate that proposed changes will not negatively affect application performance.

**Policy-Driven Automation:** vROps allows organizations to define custom policies that govern how right-sizing recommendations are generated, what thresholds trigger alerts, and what actions can be automated. This ensures that right-sizing efforts align with organizational standards, application SLAs, and risk tolerance levels.

**Continuous Monitoring:** Right-sizing is not a one-time activity. vROps provides continuous monitoring that tracks the impact of right-sizing changes over time and identifies new candidates as workload patterns evolve. This creates a virtuous cycle of optimization that delivers sustained efficiency gains.

In summary, vROps serves as the central nervous system for VM right-sizing, providing the visibility, analytics, automation, and governance needed to systematically optimize VM configurations at scale. The following chapters will detail the theoretical foundations, specific metrics, practical workflows, and advanced techniques for leveraging vROps to achieve optimal VM sizing.

---

## 2. Theoretical Foundation

### 2.1 Badge System

The vROps badge system is the cornerstone of its ability to communicate complex operational data in an intuitive, immediately actionable format. Each object in vROps -- whether a VM, host, cluster, or datastore -- is assigned a set of badges that summarize its current state across four key dimensions. Understanding these badges is essential for identifying right-sizing candidates and assessing overall infrastructure health.

#### 2.1.1 The Four Badges

**Health Badge:**
The Health badge indicates the current operational status of an object. It reflects whether the object is functioning normally or experiencing active problems that require immediate attention. A poor Health score means the object has active symptoms -- such as high CPU ready time, memory ballooning, or storage latency -- that are impacting performance right now. For right-sizing purposes, a VM with a degraded Health score should be investigated before any sizing changes are considered, as reducing resources on an already struggling VM would compound existing problems.

**Risk Badge:**
The Risk badge predicts future problems based on current trends and configurations. It identifies objects that are likely to experience issues if current conditions persist or worsen. A VM with a high Risk score may not be experiencing problems today, but it is on a trajectory that will lead to problems -- such as approaching memory exhaustion, growing CPU contention, or insufficient capacity headroom. For right-sizing, the Risk badge helps identify VMs that are trending toward under-provisioning and may need additional resources, or clusters where right-sizing could free up capacity to reduce risk.

**Efficiency Badge:**
The Efficiency badge is arguably the most directly relevant badge for right-sizing. It measures how well an object is utilizing its allocated resources. A VM with a poor Efficiency score is one that has more resources allocated than it needs -- it is over-provisioned and wasting capacity. Conversely, a VM with good efficiency may still be under-provisioned if its workload is high, but the Efficiency badge primarily highlights waste. Right-sizing candidates are most often identified through the Efficiency badge.

**Workload Badge:**
The Workload badge indicates the intensity of the current workload on an object relative to its capacity. It reflects how hard the object is being pushed. A high Workload score means the object is operating near its capacity limits. For right-sizing, a VM with a persistently low Workload score is a strong candidate for down-sizing, while a VM with a high Workload score may need up-sizing or may be suffering from resource contention.

#### 2.1.2 Score Range: 0-100

Each badge is calculated using a score ranging from 0 to 100. The scoring methodology considers multiple underlying metrics and applies weighted algorithms to produce a single composite score. The specific metrics and weights vary by badge type and object type (VM vs. host vs. cluster), but the scoring range is consistent across all badges.

A score of 0 represents the worst possible state (e.g., critically ill health, maximum risk, zero efficiency, or maximum workload), while a score of 100 represents the ideal state (e.g., perfect health, zero risk, perfect efficiency, or zero workload). The intermediate scores represent gradations between these extremes.

#### 2.1.3 Color Coding

The badge scores are translated into three color zones for rapid visual interpretation:

| Score Range | Color   | Meaning                          |
|-------------|---------|----------------------------------|
| 0 - 33      | Green   | Normal / Good / Healthy          |
| 34 - 66     | Yellow  | Attention / Warning / Degraded    |
| 67 - 100    | Red     | Critical / Bad / Problem         |

**Green (0-33):** The object is operating within normal parameters. No immediate action is required, although there may always be room for optimization. For the Efficiency badge, a green score indicates the VM is well-sized or slightly over-provisioned. For the Health badge, green means no active problems.

**Yellow (34-66):** The object is in a state that warrants attention. It is not yet in crisis, but it is outside the optimal range and may be trending toward a problem. For the Efficiency badge, a yellow score indicates moderate over-provisioning. For the Health badge, yellow means active symptoms that may be impacting performance.

**Red (67-100):** The object is in a critical state that requires immediate action. For the Efficiency badge, a red score indicates severe over-provisioning -- the VM has vastly more resources than it needs. For the Health badge, red means serious active problems. For the Workload badge, red means the object is at or exceeding its capacity limits.

It is important to note that the color interpretation depends on the badge type. A "bad" color means different things for different badges:
- For Health: Red = Bad (active problems)
- For Risk: Red = Bad (high future risk)
- For Efficiency: Red = Bad (severe waste)
- For Workload: Red = Bad (excessive load)

When using badges for right-sizing, look for VMs with:
- **Red or Yellow Efficiency badges** -- These are over-provisioned candidates for down-sizing.
- **Red or Yellow Health badges** -- Investigate these before making any sizing changes.
- **Red or Yellow Risk badges** -- These may need up-sizing or may be suffering from cluster-level contention.
- **Red or Yellow Workload badges** -- High workload VMs need careful analysis; they may need more resources or may already be causing contention.

### 2.2 Capacity Planning Methodology

vROps employs two complementary methodologies for capacity analysis: demand-based and allocation-based. Understanding both is critical for making informed right-sizing decisions.

#### 2.2.1 Demand-Based Capacity Planning

Demand-based capacity planning focuses on the actual resource consumption of workloads. It measures how much CPU, memory, storage, and network resources VMs are genuinely using and demanding, independent of what has been allocated to them. This approach answers the question: "How much capacity do my workloads actually need?"

**Key concepts:**

- **CPU Demand:** The amount of CPU time a VM is actively requesting. This includes both the CPU time the VM is currently using and any additional CPU it is waiting for (visible as CPU ready time). CPU demand represents the true CPU need of the VM, regardless of how many vCPUs are assigned.
- **Memory Demand:** The amount of memory a VM's guest operating system and applications actually need. This is often less than the allocated memory and can be estimated through guest-level metrics (when VMware Tools is installed) or through host-level observed memory consumption.
- **Active Memory:** The portion of a VM's memory that is actively being used (touched) within a recent time window. Inactive pages can be reclaimed by the hypervisor.

Demand-based analysis is the foundation of right-sizing because it reveals the true resource requirements of workloads. A VM with 8 vCPUs allocated but a CPU demand equivalent to only 1.5 vCPUs is a strong candidate for right-sizing, regardless of its allocation.

**Advantages:**
- Reflects actual workload behavior
- Identifies true resource needs
- Enables precise right-sizing recommendations
- Independent of over-allocation

**Limitations:**
- Requires VMware Tools for accurate guest-level metrics
- Historical data is needed for reliable analysis
- Does not account for application-level SLA requirements that may justify over-allocation

#### 2.2.2 Allocation-Based Capacity Planning

Allocation-based capacity planning focuses on the resources that have been assigned to VMs, regardless of whether those resources are being used. It answers the question: "How much capacity have I given to my workloads?"

**Key concepts:**

- **vCPU Allocation:** The number of virtual CPUs assigned to a VM. Each vCPU represents a share of physical CPU resources.
- **Memory Allocation:** The amount of memory configured for a VM at creation or through reconfiguration.
- **Reservation:** The guaranteed minimum amount of CPU (in MHz) or memory (in MB) that is reserved for a VM. Reserved resources cannot be used by other VMs, even if the VM is not using them.
- **Limit:** The maximum amount of CPU (in MHz) or memory (in MB) that a VM can consume, even if more is available.
- **Shares:** The relative priority for accessing resources when contention occurs. Shares determine how available resources are distributed among contending VMs.

Allocation-based analysis is important for understanding the configuration landscape and for capacity planning at the cluster level. However, it is insufficient on its own for right-sizing because it does not distinguish between allocated and used resources.

**Advantages:**
- Easy to measure and compare
- Shows the configuration state
- Important for licensing and compliance tracking
- Useful for cluster-level capacity planning

**Limitations:**
- Does not reflect actual usage
- Cannot identify waste without demand data
- May misrepresent resource needs

#### 2.2.3 Combining Both Methodologies

Effective right-sizing requires combining both methodologies. The allocation-based view shows what is configured, and the demand-based view shows what is actually needed. The gap between allocation and demand represents the right-sizing opportunity.

For example:
- A VM with 16 GB memory allocated (allocation-based) but only 6 GB of active memory (demand-based) has a 10 GB right-sizing opportunity.
- A VM with 8 vCPUs allocated (allocation-based) but only using 15% CPU on average (demand-based metric) is likely over-provisioned.

**Aria Operations 8.x Capacity Analysis:**

In Aria Operations 8.x, the relationship between Demand and Allocation analysis has evolved significantly:

- **Both modes serve distinct purposes** and are exposed as separate analysis views in the product. Demand mode answers "How much capacity do workloads actually need?" while Allocation mode answers "How much capacity have I assigned, and am I within cluster limits?"
- **Risk Level Configuration:** Aria Operations 8.x introduces configurable Risk Level settings (Aggressive, Conservative, Peak Focused) in the policy engine. These settings directly influence how right-sizing recommendations are generated -- an Aggressive risk level targets tighter utilization targets with less headroom, while Conservative retains larger safety margins.
- **Allocation as a constraint (not just secondary):** In high-overcommit private cloud scenarios, Allocation mode serves as a **veto mechanism** -- cluster-level allocation constraints (total allocated vCPU/memory vs. physical capacity) must be respected regardless of per-VM demand levels. Even if a VM's demand suggests it could be further right-sized, the cluster may already be at its allocation ceiling, and additional allocation changes would require new hardware capacity.
- **It is no longer simply "demand primary, allocation secondary."** The two methodologies must be evaluated together: Demand identifies the per-VM right-sizing opportunity, Allocation ensures the proposed changes remain within cluster-level capacity constraints, and Risk Level settings control the aggressiveness of the entire analysis.

vROps integrates both methodologies in its analytics engine, using demand data to generate right-sizing recommendations while respecting allocation-based constraints (such as reservations, limits, and cluster-level capacity boundaries).

### 2.3 Memory Reclamation Mechanisms

VMware ESXi employs a sophisticated set of memory reclamation techniques to maximize the efficiency of physical memory usage across VMs. Understanding these mechanisms is critical for interpreting vROps memory metrics and making informed right-sizing decisions. The reclamation mechanisms form a progressive chain, with each mechanism activating at progressively lower levels of free host memory.

#### 2.3.1 Transparent Page Sharing (TPS)

**Trigger threshold:** Host free memory >= 6%

TPS is the first line of defense in memory reclamation. It works by scanning memory pages across all VMs on a host and identifying identical pages. When duplicate pages are found, ESXi merges them into a single shared page, freeing up the redundant copies. This is particularly effective in environments where multiple VMs run the same operating system or applications, as they often have many identical memory pages (e.g., common DLLs, shared libraries, OS kernel code).

**How it works:**
1. ESXi periodically scans memory pages (the rate depends on free memory pressure).
2. Pages are hashed and compared across VMs.
3. When identical pages are found, they are mapped to a single physical page using copy-on-write semantics.
4. If a VM later modifies a shared page, ESXi creates a private copy for that VM.

**Key characteristics:**
- Transparent to guest OS and applications.
- Most effective with similar OS/applications across VMs.
- Minimal performance overhead under normal conditions.
- Can reclaim significant memory in homogeneous environments.
- Note: Starting with ESXi 6.5, inter-VM TPS is disabled by default for security reasons (to mitigate the L1TF side-channel vulnerability). It can be re-enabled per-host if the security implications are understood and accepted.

> **Important Update (vSphere 6.0+):** For side-channel security reasons (e.g., Meltdown/Spectre-class vulnerabilities), inter-VM TPS has been **disabled by default** since vSphere 6.0. TPS now only operates within individual VMs (intra-VM TPS). Cross-VM sharing requires manual enablement via `Mem.ShareForceSalting=0`, and VMware no longer recommends relying on cross-VM TPS for capacity planning. Therefore, in modern vSphere environments, TPS memory savings are typically minimal and should NOT be factored into memory overcommit calculations.

#### 2.3.2 Balloon Driver (vmmemctl)

**Trigger threshold:** Host free memory drops to approximately 4%

The balloon driver is VMware Tools-based memory reclamation. When host free memory reaches approximately 4%, ESXi begins inflating the balloon driver inside VMs that have sufficient free memory in their guest OS. The balloon driver asks the guest OS to yield memory pages by making them appear as if they are being used by an application. The guest OS, following its own memory management policies, determines which pages to yield -- typically choosing least-recently-used or inactive pages first.

**How it works:**
1. ESXi signals the balloon driver (vmmemctl) inside the VM via the VMX.
2. The balloon driver allocates physical pages within the guest OS.
3. The guest OS, sensing memory pressure, pages out less-active memory to its own swap file or cache.
4. ESXi reclaims the physical pages backing the balloon allocation and reassigns them to other VMs.
5. When host memory pressure eases, ESXi deflates the balloon, returning pages to the guest.

**Key characteristics:**
- Requires VMware Tools to be installed in the guest OS.
- Collaborative: works with the guest OS's own memory management, not against it.
- Guest OS chooses which pages to yield (it knows best which pages are least valuable).
- Introduces mild memory pressure within the guest, which is preferable to hypervisor-level swapping.
- Visible in vROps as the "Balloon" metric.

#### 2.3.3 Memory Compression

**Trigger threshold:** Host free memory drops to approximately 2%

Memory compression is the third layer of defense, activating when free memory drops to approximately 2%. Instead of immediately swapping pages to disk (which is very slow), ESXi compresses memory pages in a compression cache held in RAM. This allows more pages to be kept in physical memory, significantly reducing the performance penalty compared to disk swapping.

**How it works:**
1. When free memory reaches ~2%, ESXi begins compressing cold memory pages.
2. Compressed pages are stored in the compression cache (a portion of RAM).
3. When a compressed page is accessed, it is decompressed on-the-fly.
4. The compression ratio is typically 2:1 or better for data pages.
5. If the compression cache fills up, the least-recently-used compressed pages are swapped to disk.

**Key characteristics:**
- Transparent to guest OS and applications.
- Much faster than disk-based swapping (memory-speed compression vs. disk-speed swap).
- CPU overhead for compression/decompression operations.
- Visible in vROps as the "Compressed" metric.
- Introduced in ESXi 5.0.

#### 2.3.4 Swapping

**Trigger threshold:** Host free memory drops to approximately 2% (in conjunction with compression) or lower

Host-level swapping is the last resort in the memory reclamation chain. When free memory is critically low and compression alone is insufficient, ESXi begins swapping entire memory pages to disk. This is the most performance-impacting reclamation mechanism because disk I/O is orders of magnitude slower than memory access.

**How it works:**
1. ESXi selects memory pages to swap (it cannot use guest OS intelligence like the balloon driver).
2. Pages are written to the host swap file (.vswp).
3. When a swapped page is accessed, it is read back from disk, causing significant latency.
4. Swap activity is a clear indicator that the host is under severe memory pressure.

**Key characteristics:**
- Does not require VMware Tools.
- Severely impacts VM performance due to disk latency.
- Visible in vROps as "Swap In Rate" and "Swap Out Rate."
- Should never occur in a well-provisioned, properly right-sized environment.
- Any swap activity is a red flag that requires immediate investigation.

#### 2.3.5 Crisis Mode (Host Memory Hard Threshold)

**Trigger threshold:** Host free memory drops to approximately 1%

When free memory drops to approximately 1%, ESXi enters crisis mode. In this state, the hypervisor takes aggressive action to prevent a host crash:

- All reclamation mechanisms operate at maximum intensity.
- Large memory pages may be forcibly broken down into smaller pages for reclamation.
- VMs may be suspended or even killed if memory cannot be freed.
- This is a catastrophic scenario that indicates severe misconfiguration or capacity exhaustion.

**Summary of the Reclamation Chain:**

| Free Memory Level | Mechanism              | Severity | Performance Impact |
|-------------------|------------------------|----------|-------------------|
| >= 6%             | TPS (Page Sharing)     | Low      | Minimal           |
| ~ 4%              | Balloon Driver         | Medium   | Mild              |
| ~ 2%              | Compression + Swapping | High     | Significant (swap) / Moderate (compression) |
| ~ 1%              | Crisis Mode            | Critical | Severe / Host at risk |

Understanding this chain is essential because vROps memory metrics directly reflect which reclamation mechanisms are active. Seeing balloon activity in vROps means the host is in the ~4% free memory zone. Seeing swap activity means the host is in the ~2% free memory zone. Seeing both means the host is under severe memory pressure and VM right-sizing (to reduce overall memory consumption) is urgently needed.

---

## 3. CPU Metrics in Detail

### 3.1 Key CPU Metrics

Understanding the specific CPU metrics collected and analyzed by vROps is fundamental to making accurate right-sizing decisions. Each metric provides a different perspective on CPU utilization and contention, and interpreting them in combination yields the most reliable insights.

#### 3.1.1 CPU Usage

CPU Usage represents the percentage of time the VM's vCPUs are actively executing instructions. It is measured as the ratio of active CPU time to the total available CPU time based on the VM's vCPU configuration.

- **What it measures:** Actual CPU time consumed by the VM.
- **Unit:** Percentage (0-100% per vCPU, or aggregate across all vCPUs).
- **Significance:** Shows how much of the allocated CPU capacity the VM is actually using. A VM with 4 vCPUs showing 10% CPU usage is using only 0.4 vCPUs worth of compute.
- **Limitation:** Does not account for time the VM is ready to run but waiting for CPU scheduling (ready time). A VM may show low CPU usage but high CPU demand if it is being delayed by scheduling contention.

#### 3.1.2 CPU Ready

CPU Ready is one of the most critical CPU metrics for identifying performance problems. It measures the amount of time a VM's vCPU is ready to run but is waiting for a physical CPU to become available on the host. This waiting occurs because the VM is contending with other VMs for physical CPU resources.

- **What it measures:** Time a vCPU spends in the "ready" state, waiting for CPU scheduling.
- **Unit:** Typically reported in milliseconds (ms) or as a percentage.
- **Significance:** High CPU ready time is a direct indicator of CPU overcommitment at the host level. It means the VM wants to run but cannot, which translates to application latency and degraded performance.

**Important -- vCenter vs. esxtop Conversion:**

CPU ready time is reported differently in vCenter and esxtop, which is a common source of confusion:

- **vCenter reports CPU Ready in milliseconds (ms):** This is an absolute time value.
- **esxtop reports CPU Ready as a percentage (%):** This is the percentage of total time the vCPU was in the ready state.

The conversion formula is:

```
vCenter Ready (ms) = esxtop Ready (%) x 200
```

This conversion factor of 200 comes from the default update interval. esxtop updates every 2 seconds (2000 ms), and the percentage is calculated over this interval. To convert from percentage to milliseconds:

```
Ready (ms) = Ready (%) x 2000 ms / 100 = Ready (%) x 20
```

However, vCenter typically aggregates and samples metrics over longer intervals, and the commonly referenced conversion uses a factor of 200, which accounts for the vCenter statistics collection interval and how it maps to the per-vCPU metric. The practical formula used in the field is:

```
vCenter Ready ms = esxtop Ready % x 200
```

For example, if esxtop shows a CPU ready percentage of 5%, the equivalent vCenter value would be approximately 1000 ms. This conversion is important because different threshold guidelines reference different units.

**Key point:** The vCenter-ready millisecond values are typically aggregated over the statistics collection interval (default 5 minutes in vCenter, or 20 seconds for real-time). When evaluating CPU ready, always be aware of the aggregation interval, as short spikes may be averaged out over longer intervals.

#### 3.1.3 CPU Demand

CPU Demand represents the total amount of CPU resources a VM is requesting, including both the CPU it is actively using and the CPU it is waiting for (ready time). It is the most comprehensive measure of a VM's true CPU need.

- **What it measures:** CPU Usage + CPU Ready. The total CPU the VM would consume if it had unlimited access to physical CPUs.
- **Unit:** Percentage or MHz.
- **Significance:** In vSphere, CPU Demand ≈ CPU Usage + CPU Ready (assuming no CPU limits or hyper-threading penalty). This is a widely-used approximation that helps understand the relationship, not the exact formula used internally by vROps. vROps CPU Demand is calculated from ESXi scheduler estimates involving scheduling entropy and CPU weight algorithms. In practice, this approximation is sufficient for identifying CPU-constrained VMs. High Demand with low Usage typically means scheduling contention (high Ready time), not necessarily that the VM needs more resources -- in fact, it may indicate too many vCPUs competing for physical cores. If CPU Demand is low, the VM genuinely does not need much CPU, regardless of how many vCPUs are allocated.
- **Right-sizing relevance:** This is the primary metric for determining how many vCPUs a VM actually needs. A VM with 8 vCPUs allocated but a CPU Demand equivalent to 1 vCPU is a strong down-sizing candidate.

#### 3.1.4 Co-Stop (CPU Co-Scheduling Stop)

Co-Stop measures the amount of time a VM's vCPUs are stalled because ESXi cannot simultaneously schedule all of the VM's vCPUs on the same physical CPU NUMA node. This metric is relevant for VMs with multiple vCPUs (specifically, VMs with more vCPUs than the number of physical cores on a single NUMA node).

- **What it measures:** Time a VM's vCPUs are descheduled or "stopped" because ESXi cannot find simultaneous scheduling slots for all vCPUs on the same NUMA node.
- **Unit:** Percentage.
- **Significance:** High Co-Stop indicates that the VM has too many vCPUs relative to the host's physical CPU topology. ESXi tries to schedule all of a VM's vCPUs simultaneously (co-scheduling) to avoid lock-holder preemption issues. When it cannot do so, some vCPUs are stopped (co-stopped) while waiting for others to be scheduled.
- **Right-sizing relevance:** A VM with high Co-Stop is a candidate for vCPU reduction. Removing vCPUs reduces the co-scheduling requirement and often improves performance. This is counter-intuitive but well-documented: giving a VM fewer vCPUs can actually make it run faster if Co-Stop is the bottleneck.

### 3.2 CPU Threshold Guidelines

The following thresholds provide actionable benchmarks for interpreting CPU metrics and determining whether a VM is properly sized.

#### 3.2.1 CPU Ready Thresholds

| Ready Value    | Status    | Interpretation                                      |
|----------------|-----------|------------------------------------------------------|
| <= 5%          | Normal    | No significant CPU contention. VM is scheduled well.|
| 5% - 10%       | Attention | Mild contention. Monitor for trends.                 |
| > 10%          | Problem   | Significant contention. Investigate host overcommit.|

Note: When using vCenter millisecond values (ms), convert using the formula: vCenter ms = esxtop % x 200.

> **Important: Percentage-to-Millisecond Conversion Depends on Sampling Interval**
>
> The conversion "5% ≈ 1000ms" only holds under esxtop/vCenter's **20-second real-time sampling interval**. If viewing CPU Ready through vROps's **5-minute aggregated data**, the same 5% would correspond to 15,000ms -- a 15x difference.
>
> Therefore:
> - **esxtop / vCenter real-time (20s interval):** Ready 5% ≈ 1000ms per vCPU
> - **vROps 5-minute aggregation:** Ready 5% ≈ 15,000ms per vCPU
>
> The percentage thresholds in this guide (< 5% normal / 5%-10% attention / > 10% problem) are based on esxtop-style percentages and are applicable to vROps percentage displays. However, do NOT directly compare these percentage thresholds against millisecond values shown in vROps without first confirming the sampling interval.

#### 3.2.2 CPU Usage Thresholds

| Usage Level    | Status           | Interpretation                                      |
|----------------|------------------|------------------------------------------------------|
| < 20%          | Over-provisioned | VM has more CPU than it needs. Candidate for right-sizing. |
| 20% - 70%      | Healthy          | Good utilization. VM is appropriately sized.         |
| 70% - 85%      | Attention        | Elevated utilization. Monitor for trends.            |
| > 85%          | Critical         | VM may need more CPU. Risk of contention.            |

#### 3.2.3 Co-Stop Thresholds

| Co-Stop Level  | Status    | Interpretation                                      |
|----------------|-----------|------------------------------------------------------|
| < 3%           | Normal    | Co-scheduling is not an issue.                      |
| 3% - 10%       | Attention | Some co-scheduling pressure. Consider vCPU reduction.|
| > 10%          | Critical  | Severe co-scheduling problems. Reduce vCPU count.   |

#### 3.2.4 vCPU-to-pCPU Ratio Guidelines

The ratio of virtual CPUs to physical CPUs (vCPU:pCPU) on a host is a key indicator of CPU overcommitment risk. While the optimal ratio depends on workload characteristics, the following general guidelines apply:

| vCPU:pCPU Ratio | Risk Level  | Recommendation                                     |
|-----------------|-------------|------------------------------------------------------|
| 1:1 - 2:1       | Ideal       | No overcommit. Best performance for latency-sensitive workloads. |
| 2:1 - 4:1       | Moderate    | Acceptable for most workloads with proper monitoring.|
| > 4:1           | High Risk   | Significant overcommit. Expect elevated CPU ready time. Not suitable for latency-sensitive applications. |

Important: These ratios are guidelines, not hard rules. The actual safe ratio depends on:
- Workload variability (steady vs. bursty)
- CPU usage patterns of individual VMs
- Host CPU count (more physical cores allow higher ratios)
- NUMA topology (affects co-scheduling behavior)
- Application sensitivity to latency

#### 3.2.5 NUMA Alignment

Non-Uniform Memory Access (NUMA) alignment is a critical factor in VM performance, particularly for memory-intensive and multi-vCPU VMs. A VM is NUMA-aligned when all of its vCPUs and memory are allocated from a single NUMA node. Misalignment occurs when a VM's memory or vCPUs span multiple NUMA nodes, which increases remote memory access latency.

**NUMA alignment guidelines:**
- A VM's vCPU count should not exceed the number of physical cores per NUMA node (typically 4-10 cores depending on the CPU model).
- VMs with vCPU counts exceeding the per-node core count may be split across NUMA nodes, increasing latency.
- vROps identifies NUMA alignment issues through specific metrics and alerts.
- Right-sizing a VM's vCPU count to fit within a single NUMA node can improve performance.

### 3.3 CPU Right-Sizing Decision Matrix

The following decision matrix provides a systematic framework for determining whether a VM's CPU configuration should be adjusted.

#### 3.3.1 Identifying Over-Provisioned VMs (Down-Size Candidates)

A VM is considered over-provisioned in CPU when multiple indicators converge:

| Indicator                       | Threshold / Condition                          | Interpretation                                      |
|---------------------------------|------------------------------------------------|------------------------------------------------------|
| CPU Usage                       | < 10-20% sustained over 2-4 weeks            | VM is using only a fraction of its CPU allocation.  |
| CPU Demand                      | Demand << Allocation (demand < 30% of allocated) | VM genuinely does not need the allocated vCPUs.    |
| CPU Workload Badge (vROps)      | Low (Green)                                    | Workload intensity is low.                           |
| vROps Efficiency Badge          | Yellow or Red                                 | vROps has identified waste.                          |
| vROps Recommendation            | "Reclaim CPU"                                  | vROps suggests removing vCPUs.                       |
| Co-Stop                         | Not applicable (but check for other issues)    | Low usage VMs typically do not have Co-Stop issues.  |

**Recommended action:** Reduce vCPU count. When removing vCPUs, remove one or two at a time (not a large batch), and monitor the VM for 1-2 weeks after each change to ensure no performance regression. Schedule vCPU removal during maintenance windows and coordinate with application owners.

**Special consideration -- Co-Stop:** If a VM has high CPU usage AND high Co-Stop, it may still benefit from vCPU reduction. In this scenario, the VM has enough workload to use the vCPUs, but the co-scheduling overhead is causing performance problems. Reducing vCPUs (counter-intuitively) can improve performance by reducing co-scheduling pressure.

#### 3.3.2 Identifying Under-Provisioned VMs (Up-Size Candidates)

A VM is considered under-provisioned in CPU when:

| Indicator                       | Threshold / Condition                          | Interpretation                                      |
|---------------------------------|------------------------------------------------|------------------------------------------------------|
| CPU Usage                       | > 70-80% sustained over 2-4 weeks             | VM is consistently near its CPU capacity.            |
| CPU Demand                      | Demand significantly higher than Usage AND Usage > 70-80% | VM is genuinely CPU-starved: high demand + high usage confirms real resource insufficiency (not just scheduling contention). |
| CPU Ready                       | > 5% sustained                                 | Scheduling contention is delaying execution. If Ready is high but Usage is low, this indicates too many vCPUs (over-provisioning), not under-provisioning. |
| Stress / Workload Badge (vROps) | High (Yellow or Red)                           | VM is under persistent CPU pressure.                 |
| Application complaints          | Performance degradation reports               | End-users or application owners report slowness.    |

**Recommended action:** Add vCPUs. Before adding vCPUs, verify that:
1. The high CPU usage is genuinely caused by insufficient vCPUs (not by a runaway process, infinite loop, or application bug).
2. The host has available CPU capacity to support additional vCPUs.
3. Adding vCPUs will not push the vCPU:pCPU ratio beyond safe limits.
4. The new vCPU count will not exceed the per-NUMA-node core count (to avoid NUMA misalignment).

Add vCPUs one at a time when possible, and monitor the impact. Note that some guest operating systems may require a reboot for vCPU additions to take effect (Windows, for example, requires a reboot to recognize new vCPUs).

#### 3.3.3 Well-Sized VMs

A VM is well-sized in CPU when:
- CPU usage is consistently in the 20-70% range during peak periods.
- CPU ready time is below 5%.
- Co-Stop is below 3%.
- The vCPU count fits within a single NUMA node.
- The Efficiency badge is Green.
- There are no application performance complaints related to CPU.

Well-sized VMs should be left as-is and monitored for changes in workload patterns over time.

---

## 4. Memory Metrics in Detail

### 4.1 Key Memory Metrics

Memory metrics are more complex than CPU metrics because VMware ESXi employs multiple layers of memory management and reclamation. Understanding each metric and its relationship to the reclamation chain (described in Section 2.3) is essential for accurate right-sizing.

#### 4.1.1 Memory Usage

Memory Usage represents the percentage of the VM's allocated memory that is currently being used. However, the accuracy and interpretation of this metric depends critically on whether VMware Tools is installed in the guest OS.

**When VMware Tools IS installed:**
- Memory|Usage is derived from Guest|Needed Memory (the Guest OS perspective), which is the most accurate representation of the VM's true memory needs.
- This value reflects what the Guest OS actually requires for its working set, including kernel structures, application memory, and essential caches.
- This is the **recommended** source for memory right-sizing decisions.

**When VMware Tools is NOT installed:**
- vROps falls back to ESXi Memory|Consumed (%). This is a host-level metric that tracks all memory pages touched by the VM.
- Long-running VMs frequently show 90-100% Memory|Consumed because ESXi marks every page the VM has ever touched as "consumed" and rarely releases them -- even if the guest OS has long since freed those pages.
- This is an **ESXi reporting artifact, not an indication of real memory pressure**. The VM may have abundant free memory inside the guest, yet Consumed will remain near 100%.

> **WARNING: DO NOT use Memory|Usage derived from the Consumed fallback (when VMware Tools is not installed) for memory sizing decisions.** Relying on Consumed will lead to incorrect conclusions -- typically overestimating memory needs by a wide margin. Always ensure VMware Tools is installed and up to date for accurate memory analysis.

**Threshold guidance:** There is no universally "normal" percentage range for Memory Usage because the correct interpretation depends entirely on which data source is behind the metric. Use Guest Needed Memory (via VMware Tools) as the primary sizing reference rather than raw percentage thresholds on Memory|Usage.

#### 4.1.2 Memory Workload

Memory Workload is a vROps-specific metric based on ESXi Memory Demand, which in turn includes Guest Active Memory. While it provides a useful view of memory pressure, it has important limitations for right-sizing.

**How it works:**
- Memory|Workload is based on ESXi Memory Demand, which includes Guest Active Memory.
- Active Memory is estimated through heuristic sampling -- ESXi samples 100 pages per 5-minute interval by default. Pages that have been accessed within the sampling window are classified as "active."
- This means Active Memory inherently misses long-held file cache pages and cold data that the guest OS considers part of its working set but does not touch frequently enough to be sampled.

**Critical limitation for right-sizing:**
- Because of the sampling methodology, Memory|Workload can **UNDERESTIMATE** true memory needs.
- Relying on Workload alone for memory reduction decisions risks causing Guest OS kernel paging (Page In/Out), application OOM kills, and performance degradation.
- This is especially dangerous for VMs running databases (large buffer pools with infrequent access), file servers (large page cache), and applications with significant startup-allocated memory.

**Recommendation:**
- Use **Memory|Guest Needed** (via VMware Tools) as the **PRIMARY** metric for memory right-sizing decisions. Guest Needed reflects the guest OS's own assessment of its memory requirements.
- Memory|Workload is **supplementary only** -- useful for detecting host-level memory pressure and reclamation activity, but not as the sole basis for determining how much memory a VM should have.

#### 4.1.3 Guest Needed Memory

Guest Needed Memory is an estimate of the amount of memory the guest operating system actually needs to function optimally. This metric is available when VMware Tools is installed and is derived from guest-level memory statistics.

- **What it measures:** The guest OS's own assessment of its memory requirements, which includes active memory and essential working sets.
- **Unit:** MB or GB.
- **Significance:** This is one of the most valuable metrics for memory right-sizing because it represents the guest's own view of what it needs. If Guest Needed Memory is significantly lower than allocated memory, the VM is over-provisioned.

#### 4.1.4 Balloon

The Balloon metric shows the amount of memory being reclaimed from the VM through the balloon driver (vmmemctl). As described in Section 2.3.2, ballooning is triggered when host free memory drops to approximately 4%.

- **What it measures:** Amount of memory (in MB) being held by the balloon driver within the guest.
- **Unit:** MB.
- **Significance:** Any balloon activity indicates the host is under moderate memory pressure. Persistent or high balloon activity means the VM is being squeezed, and the host may be overcommitted.

#### 4.1.5 Swap In Rate / Swap Out Rate

Swap In Rate and Swap Out Rate measure the rate at which memory pages are being swapped to and from disk. Swapping is the most performance-impacting reclamation mechanism and is triggered when host free memory drops to approximately 2%.

- **What it measures:** Rate of page swap activity between RAM and the host swap file (.vswp).
- **Unit:** MB/s or KB/s.
- **Significance:** Any swap activity is a critical red flag. Swap In Rate > 0 means pages that were previously swapped out are being read back from disk, which causes significant latency. Swap Out Rate > 0 means active memory pages are being written to disk, which will cause latency when those pages are needed again.

#### 4.1.6 Compressed

The Compressed metric shows the amount of memory that has been compressed by ESXi's memory compression mechanism (triggered at approximately 2% free memory).

- **What it measures:** Amount of memory held in the compression cache.
- **Unit:** MB.
- **Significance:** Compression is less impactful than swapping but still indicates memory pressure. High compression rates mean the host is working hard to keep pages in RAM instead of swapping them to disk.

#### 4.1.7 Granted

Granted memory is the total amount of physical memory that the VMkernel has granted to a VM. This includes memory that is actively used, memory held by the balloon driver, and memory that has been touched but may not be currently active.

- **What it measures:** Total physical memory backing the VM's memory pages.
- **Unit:** MB or GB.
- **Significance:** Granted memory is typically close to the allocated memory, but may be lower if memory is being shared via TPS or reclaimed via ballooning.

#### 4.1.8 Consumed

Consumed memory is the amount of host physical memory that is actually consumed by the VM. This is the memory that the VMkernel has mapped to the VM's memory pages and cannot be reclaimed without reclamation mechanisms (balloon, swap, compression).

- **What it measures:** Actual host physical memory consumed by the VM.
- **Unit:** MB or GB.
- **Significance:** Consumed memory is the "true cost" of the VM from the host's perspective. It accounts for TPS savings (shared pages are counted once) and reclamation effects. This metric is more accurate than Granted for understanding the real memory footprint of a VM.

#### 4.1.9 Failover Chain When VMware Tools Is Not Installed

When VMware Tools is not installed in a VM, the hypervisor cannot directly interact with the guest OS's memory manager. This means:
- The balloon driver is unavailable (no ballooning can occur).
- Guest Needed Memory cannot be measured.
- The hypervisor must rely on host-level metrics (granted, consumed, active memory estimates) to determine the VM's memory needs.

**The failover chain for memory metrics without VMware Tools:**

1. **Memory Usage** (still available from host-level tracking)
2. **Active Memory** (estimated by ESXi by tracking page accesses)
3. **Consumed Memory** (actual host physical memory used)
4. **Granted Memory** (total memory pages backed by host)
5. **Swap metrics** (if host-level swapping occurs)

Without VMware Tools, the hypervisor has less visibility into the guest's true memory needs, which makes right-sizing less precise. This is one reason why VMware strongly recommends installing VMware Tools in all VMs -- it provides the guest-level metrics that enable accurate right-sizing.

**The memory reclamation behavior without VMware Tools:**
- TPS: Still functional (host-level, no guest interaction needed).
- Balloon: Not available (requires VMware Tools).
- Compression: Still functional (host-level).
- Swapping: Still functional (host-level, but less intelligent than ballooning because the hypervisor chooses pages blindly without guest OS input).

This means hosts without VMware Tools will progress directly from TPS to compression/swapping, skipping the balloon phase entirely. This makes memory reclamation less efficient and more performance-impacting.

### 4.2 Memory Threshold Guidelines

#### 4.2.1 Memory Usage Thresholds

> **Important:** There is no universally "normal" percentage range for Memory Usage because the correct interpretation depends entirely on the data source. Use Guest Needed Memory (via VMware Tools) and Memory Workload as primary sizing references, not raw Memory Usage percentages. When VMware Tools is installed, Memory Usage reflects Guest Needed Memory and is the most reliable; when VMware Tools is NOT installed, Memory Usage falls back to Memory|Consumed, which is an ESXi reporting artifact that can show 90-100% even for idle VMs. Do NOT apply generic percentage thresholds to Memory Usage without first confirming the data source.

#### 4.2.2 Memory Workload Thresholds

| Workload Level | Status           | Interpretation                                      |
|-----------------|------------------|------------------------------------------------------|
| < 40%           | Over-provisioned | No significant memory pressure.                     |
| 40% - 70%       | Healthy          | Moderate memory pressure. VM is appropriately sized.|
| 70% - 85%       | Attention        | Increasing pressure. Begin monitoring.               |
| > 85%           | Critical         | Significant pressure. Balloon activity likely.      |

#### 4.2.3 Balloon Thresholds

| Balloon Level   | Status    | Interpretation                                      |
|-----------------|-----------|------------------------------------------------------|
| 0 MB            | No pressure | Host has adequate free memory.                     |
| > 0 MB and < 5% of allocated | Mild    | Host is in the ~4% free memory zone. Monitor.       |
| 5% - 10% of allocated | Moderate | Host memory pressure is building. Assess overall host capacity. |
| > 10% of allocated | Severe   | Host is under significant memory pressure. Urgent review needed. |

#### 4.2.4 Swap Thresholds

| Swap Level      | Status    | Interpretation                                      |
|-----------------|-----------|------------------------------------------------------|
| 0 MB/s          | Normal    | No swap activity.                                    |
| > 0 MB/s        | Critical  | Host is swapping. This is a severe performance issue. |

**Any non-zero swap rate is considered critical** and should trigger immediate investigation.

#### 4.2.5 Host Free Memory Thresholds

These thresholds correspond to the reclamation chain described in Section 2.3:

| Free Memory Level | Status    | Active Reclamation Mechanism           |
|-------------------|-----------|----------------------------------------|
| >= 6%             | Normal    | TPS (Transparent Page Sharing)         |
| ~ 4%              | Warning   | Balloon Driver activated               |
| ~ 2%              | Critical  | Compression + Swapping activated        |
| ~ 1%              | Crisis    | All mechanisms at maximum; host at risk|

### 4.3 Memory Right-Sizing Decision Matrix

#### 4.3.1 Identifying Over-Provisioned VMs (Memory Down-Size Candidates)

A VM is considered over-provisioned in memory when:

| Indicator                       | Threshold / Condition                          | Interpretation                                      |
|---------------------------------|------------------------------------------------|------------------------------------------------------|
| Memory Usage                    | < 50% sustained over 2-4 weeks               | VM is using less than half its allocated memory.     |
| Guest Needed Memory             | Significantly lower than allocated memory     | Guest OS reports it needs less than allocated.       |
| Active Memory                   | Low relative to allocation                    | Most allocated pages are inactive.                   |
| Consumed Memory                 | Much lower than Granted/Allocated             | TPS or sharing is reducing actual consumption.       |
| vROps Efficiency Badge         | Yellow or Red                                 | vROps has identified memory waste.                    |
| vROps Recommendation            | "Reclaim Memory"                              | vROps suggests reducing memory allocation.            |
| Application Characteristics     | Non-memory-intensive (e.g., web server, app tier) | Application does not need large memory buffers.  |

**Recommended action:** Reduce memory allocation. When reducing memory:
1. **vSphere only supports memory Hot-Add (increasing), NOT Hot-Remove (decreasing). Memory reduction requires a VM shutdown and reconfiguration. Never attempt online memory reduction in production environments.**
2. Schedule memory reduction during planned maintenance windows. Coordinate with application owners for required downtime.
3. Reduce in reasonable increments (e.g., 25% at a time), not to arbitrary low values.
4. After reconfiguring memory, power on the VM and monitor guest-level memory metrics to ensure the guest OS has enough memory for its working set.
5. Watch for application-specific memory requirements (database buffer pools, application caches, JVM heap sizes) that may need reconfiguration.

**Special considerations:**
- **Database VMs:** Check database buffer pool configurations (e.g., Oracle SGA, SQL Server buffer pool). Reducing VM memory may require reducing buffer pool settings to match.
- **Java VMs:** Check JVM heap settings (-Xmx, -Xms). If JVM heap is set to 80% of VM memory and you reduce VM memory, the JVM may crash.
- **Application caches:** Some applications allocate large memory caches at startup. Verify that cache sizes will fit within the reduced memory allocation.

#### 4.3.2 Identifying Under-Provisioned VMs (Memory Up-Size Candidates)

A VM is considered under-provisioned in memory when:

| Indicator                       | Threshold / Condition                          | Interpretation                                      |
|---------------------------------|------------------------------------------------|------------------------------------------------------|
| Memory Usage                    | > 85% sustained over 2-4 weeks                | VM is consistently near its memory limit.            |
| Memory Workload                 | > 85%                                         | Severe memory pressure detected.                     |
| Guest OS Memory Pressure        | Guest reports low free memory                  | Guest OS is struggling with memory.                   |
| Swap Activity (Guest Level)     | Guest OS swapping to its own page file          | Guest-level swapping indicates insufficient VM memory. |
| Application Errors              | Out-of-memory errors, OOM kills                | Applications are crashing due to memory exhaustion.   |
| Balloon Activity                | High balloon (VM being squeezed by host)       | Host is reclaiming memory from this VM.              |

**Recommended action:** Increase memory allocation. When adding memory:
1. Verify the host has available physical memory.
2. Consider adding memory in increments and monitoring the impact.
3. If the VM is under-provisioned due to host-level memory pressure (balloon activity), the right solution may be to right-size OTHER VMs on the same host (reduce their memory) rather than adding memory to this one, if the host is the bottleneck.
4. Re-evaluate application configurations (e.g., increase JVM heap, database buffer pool) to take advantage of the additional memory.

#### 4.3.3 Well-Sized VMs

A VM is well-sized in memory when:
- Memory Usage has no universally "normal" percentage range (depends on data source); use Guest Needed Memory and Memory Workload as the primary indicators.
- Memory Workload is below 40%.
- No balloon or swap activity.
- Guest Needed Memory is close to but slightly below the allocated memory.
- The Efficiency badge is Green.
- No application OOM errors or memory-related performance complaints.

---

## 5. Practice Guide

### 5.1 vROps Workflow: 5-Step Right-Sizing Process

This section provides a step-by-step workflow for conducting a systematic VM right-sizing initiative using vROps. The process is designed to be repeatable and scalable across environments of any size.

#### Step 1: Environment Preparation

Before beginning any right-sizing analysis, ensure the environment is properly prepared:

**a. Verify vROps Configuration:**
- Confirm vROps is connected to all vCenter servers and collecting metrics from all relevant objects.
- Verify the statistics collection interval is appropriate (5-minute intervals for standard analysis; consider shorter intervals for detailed investigation).
- Ensure at least 2-4 weeks of historical data has been collected. Newer vROps deployments need time to build a meaningful baseline.

**b. Define Policies:**
- Configure vROps policies with appropriate threshold settings for your environment.
- Define custom alert thresholds that align with your organization's SLAs and risk tolerance.
- Set up automated right-sizing recommendations in the vROps policy (enable "Reclaim CPU" and "Reclaim Memory" recommendations).

**c. Identify Stakeholders:**
- Engage application owners, DBAs, and system administrators who will need to approve or validate sizing changes.
- Establish a change management process for right-sizing actions.

**d. Baseline Documentation:**
- Document the current state: total VM count, total allocated CPU, total allocated memory, average utilization rates.
- Establish baseline metrics that will be used to measure the success of the right-sizing initiative.

#### Step 2: Current State Analysis

Analyze the overall environment to understand the scope of right-sizing opportunities:

**a. Environment-Level Overview:**
- Use vROps Environment Overview dashboards to assess overall Health, Risk, Efficiency, and Workload scores.
- Identify clusters or datastores with the worst Efficiency scores -- these are the areas with the most right-sizing potential.
- Review cluster-level CPU and memory utilization trends over the past 2-4 weeks.

**b. Workload Distribution Analysis:**
- Identify peak usage periods (time of day, day of week) for the environment.
- Understand which workloads are batch-oriented (predictable peaks) vs. interactive (variable demand).
- Note any seasonal or cyclical workload patterns.

**c. Host-Level Analysis:**
- Evaluate vCPU:pCPU ratios per host/cluster.
- Check host free memory levels against the reclamation threshold chain.
- Identify hosts with high CPU ready time or memory ballooning/swapping.

#### Step 3: Identify Right-Sizing Candidates

This is the core analysis step where individual VMs are evaluated for right-sizing.

**a. Use vROps Built-in Recommendations:**
- Navigate to the vROps "Optimize" or "Reclaim" views.
- Review automated right-sizing recommendations for CPU and memory.
- Filter recommendations by cluster, business group, or resource pool to align with organizational structure.

**b. Custom Analysis Using Badges and Metrics:**
- Filter VMs by Efficiency badge (Yellow and Red = over-provisioned candidates).
- Cross-reference with Workload badge (consistently Green = low workload = strong down-size candidate).
- Use the CPU and Memory decision matrices from Sections 3.3 and 4.3.

**c. Categorize Candidates:**
- **Quick Wins:** VMs with <10% CPU and <30% memory usage, no reservations, non-critical applications. Low risk, high confidence.
- **Moderate Candidates:** VMs with 10-30% CPU or 30-50% memory usage. Require more analysis and application owner consultation.
- **Complex Cases:** Database VMs, application servers with specific memory requirements, VMs with reservations or limits. Require careful evaluation and testing.

**d. Apply Filters and Exclusions:**
- Exclude VMs that are known to have cyclical peaks (e.g., end-of-month reporting).
- Exclude VMs with active performance problems (red Health badge).
- Exclude VMs with specific requirements documented by application owners.
- Flag any VM with reservations for careful review (reducing allocated memory below a reservation can cause issues).

**Aria Operations 8.x Systematic Filtering Capabilities:**
In addition to manual exclusions, Aria Operations 8.x provides several built-in mechanisms for systematic filtering:
- **Business Hours Schedule:** Configure a Business Hours Schedule in the policy to exclude non-working hours (nights, weekends, holidays) from right-sizing analysis. This prevents off-hours low-utilization data from skewing results and making production VMs appear over-provisioned.
- **Policy Groups:** Create Policy Groups to assign different right-sizing policies to different VM categories (e.g., production vs. development, database tier vs. web tier). This ensures each group is analyzed with thresholds appropriate to its SLA and risk profile, rather than applying a single policy to all VMs.
- **VM Reclamation Dashboard:** Aria Operations 8.x includes a purpose-built VM Reclamation Dashboard that applies built-in 99th percentile filtering to its recommendations. This dashboard pre-filters VMs by excluding those with high workload scores and automatically identifies the strongest right-sizing candidates, reducing manual filtering effort.

#### Step 4: Validate and Execute

Before making changes, validate each recommendation:

**a. What-If Analysis:**
- Use vROps What-If scenarios to model the impact of proposed changes.
- Verify that the proposed vCPU and memory reductions will not push any metrics into warning or critical zones.
- Check cluster-level impact: will freeing resources from these VMs improve overall cluster health?

**b. Peer Comparison:**
- Compare the candidate VM's resource utilization with similar VMs running the same application or OS.
- If a candidate VM has 8 GB allocated but similar VMs run well on 4 GB, this strengthens the case for right-sizing.

**c. Application Owner Approval:**
- Present the data: show 2-4 weeks of utilization history, peak and average values, and the proposed change.
- Explain the safety margins and monitoring that will be in place.
- Obtain formal approval before making changes.

**d. Execute Changes:**
- Schedule changes during maintenance windows.
- Make changes incrementally (reduce vCPUs by 1-2 at a time; reduce memory in reasonable increments).
- Apply changes to a small batch of VMs first (pilot group) before scaling to the full candidate list.
- Document each change for audit and rollback purposes.

#### Step 5: Continuous Monitoring

Right-sizing is a continuous process, not a one-time project:

**a. Post-Change Monitoring:**
- Monitor each right-sized VM for 1-2 weeks after the change.
- Watch for: increased CPU ready time, elevated memory ballooning/swapping, application performance complaints, Health badge degradation.
- If performance degrades, revert the change immediately.

**b. Trend Analysis:**
- Review right-sizing outcomes after 30, 60, and 90 days.
- Calculate total resources reclaimed and cost savings achieved.
- Identify any patterns (e.g., certain application types consistently over-provisioned).

**c. Regular Recurrence:**
- Schedule quarterly right-sizing reviews.
- As workloads evolve, new over-provisioned and under-provisioned VMs will emerge.
- Update vROps policies based on lessons learned.

**d. Feedback Loop:**
- Incorporate findings into future VM provisioning standards.
- Provide guidelines to application owners and infrastructure teams for right-sizing new VMs at creation time.
- Use vROps dashboards to create ongoing visibility into resource efficiency.

### 5.2 What-If Scenario Analysis

What-If analysis is a powerful vROps feature that allows administrators to model the impact of configuration changes before committing to them. For right-sizing, this capability is invaluable for building confidence in proposed changes and avoiding unintended consequences.

**How to Use What-If Analysis in vROps:**

1. **Navigate to the What-If Scenario:** In vROps, go to the "What-If" or "Plan" section. This is available in both the standard and custom dashboards.

2. **Select Target Objects:** Choose the VMs or clusters you want to model changes for. You can select individual VMs or entire groups.

3. **Define Scenarios:**
   - **Reduce vCPU scenario:** Specify the new vCPU count for each VM.
   - **Reduce Memory scenario:** Specify the new memory allocation for each VM.
   - **Add Resources scenario:** Model the impact of adding resources to under-provisioned VMs.
   - **Cluster-level scenario:** Model the impact of right-sizing multiple VMs on overall cluster capacity.

4. **Review Projected Impact:**
   - vROps will display projected changes to Health, Risk, Efficiency, and Workload badges.
   - Review projected metric values (CPU usage, memory usage, ready time, etc.).
   - Verify that no projected values enter warning or critical zones.
   - Check cluster-level metrics: projected host utilization, projected free memory.

5. **Compare Scenarios:** Run multiple scenarios with different right-sizing targets and compare the projected outcomes to find the optimal configuration.

6. **Document and Approve:** Save the scenario results for documentation and include them in change management requests.

**Best Practices for What-If Analysis:**
- Always model conservative scenarios first (smaller reductions) before aggressive ones.
- Include peak workload periods in your time window (don't just model average-load periods).
- Consider seasonal variations -- if the VM has a known peak period (e.g., end of quarter), ensure the What-If model accounts for it.
- Remember that What-If analysis is based on historical patterns; it cannot predict unprecedented events. Apply a safety margin to all recommendations.

### 5.3 Industry Best Practices

The following best practices have been established through extensive real-world experience with VM right-sizing across diverse environments.

#### 5.3.1 Data-Driven Approach with Minimum 2-4 Weeks of Data

**Never make right-sizing decisions based on a single data point or a short observation window.** VM workloads are variable, and a snapshot may capture either an unusually quiet or unusually busy period.

- **Minimum data collection period:** 2 weeks of continuous metrics.
- **Recommended data collection period:** 4 weeks for comprehensive analysis.
- **Reasoning:** 4 weeks captures at least one full business cycle (including month-end processing, weekly batch jobs, and typical daily patterns).
- **Exceptions:** For VMs with known seasonal peaks (annual, semi-annual), the analysis period should span a full seasonal cycle or include data from comparable historical periods.

#### 5.3.2 Business-Aware Decision Making

Technical metrics alone should not drive right-sizing decisions. Business context is equally important:

- **Application criticality:** Tier-1/mission-critical applications may warrant higher safety margins (more over-provisioning) than Tier-3/utility applications.
- **SLA requirements:** Applications with strict latency SLAs may need more headroom than those with relaxed SLAs.
- **Growth expectations:** Applications that are expected to grow in the near future should retain more headroom.
- **Compliance requirements:** Some regulatory environments mandate specific resource allocation standards.
- **License models:** Applications licensed per-CPU or per-core may require specific vCPU configurations that are not based on utilization.

#### 5.3.3 Phased Approach

Do not attempt to right-size all VMs simultaneously. A phased approach reduces risk and allows for learning and adjustment:

- **Phase 1 -- Quick Wins:** Non-critical VMs with very low utilization (<10% CPU, <30% memory). Small number, low risk, fast results.
- **Phase 2 -- Moderate Targets:** VMs with moderate over-provisioning. Medium number, requires application owner consultation.
- **Phase 3 -- Complex Cases:** Database VMs, application servers, VMs with reservations. Small number, high effort per VM, requires careful planning and testing.
- **Phase 4 -- Continuous:** Integrate right-sizing into regular operations. Schedule quarterly reviews.

#### 5.3.4 Maintain a 20-30% Safety Buffer

Never right-size a VM down to its exact current peak utilization. Always leave a safety buffer:

- **CPU:** After right-sizing, target CPU utilization at 50-70% during peak periods. This leaves 30-50% headroom for unexpected spikes.
- **Memory:** After right-sizing, target memory utilization at 50-70% during peak periods. This provides headroom for increased working sets during peak activity.
- **Reasoning:** The safety buffer accounts for:
  - Unpredictable workload spikes
  - Application updates that may change resource requirements
  - Short-term data collection limitations (you may not have captured the true peak)
  - Operational safety margin for peace of mind

A 20-30% buffer above peak utilization is the industry standard recommendation. For mission-critical applications, consider a larger buffer (30-40%).

#### 5.3.5 Leverage DRS (Distributed Resource Scheduler)

DRS can complement right-sizing efforts by dynamically redistributing workloads across hosts:

- **Before right-sizing:** Use DRS to balance workloads so that right-sized VMs can be placed on appropriate hosts.
- **After right-sizing:** With reduced VM footprints, DRS has more flexibility to optimize placement.
- **DRS Automation:** DRS automation (fully automated mode) can handle day-to-day placement decisions, allowing administrators to focus on right-sizing policy and governance.

However, DRS is not a substitute for right-sizing. DRS optimizes placement; right-sizing optimizes allocation. Both are needed for a fully efficient environment.

#### 5.3.6 Ensure NUMA Alignment and Correct vCPU Topology

When right-sizing VMs, always consider NUMA alignment and vCPU topology:

**NUMA Alignment:**
- Right-sizing a VM to have fewer vCPUs can improve NUMA alignment (fitting within a single NUMA node).
- Conversely, adding vCPUs to a VM may push it across NUMA boundaries, degrading performance.
- Use vROps NUMA-related metrics and alerts to identify alignment issues.
- As a rule of thumb, keep vCPU counts within the number of physical cores per NUMA node of the target host.

**vCPU and vNUMA Guidance (vSphere 6.5+):**

> **IMPORTANT: The practice of "keep vSockets unchanged, reduce Cores per Socket" is outdated for vSphere 6.5 and later.** From vSphere 6.5 onward, vNUMA topology is no longer controlled by Cores per Socket or Sockets values -- ESXi automatically presents optimal vNUMA topology to the guest OS regardless of how you split vCPUs between sockets and cores.

When reducing vCPUs in vSphere 6.5+ environments, follow these guidelines:
1. **Keep total vCPU count within a single physical NUMA node's core count.** This ensures the VM remains NUMA-aligned and avoids cross-node memory access penalties.
2. **Avoid odd vCPU counts when the VM exceeds the NUMA node size.** An asymmetric vCPU split across NUMA nodes can cause scheduling inefficiency. If the VM must exceed a NUMA node, use an even count that splits evenly.
3. **Do NOT enable vCPU Hot Add.** Enabling vCPU Hot Add disables vNUMA presentation entirely, which prevents the guest OS from optimizing its memory and CPU access patterns. This is particularly harmful for large VMs and database workloads. Accept that vCPU changes require a reboot.
4. **Cores per Socket vs. Sockets split does not affect vNUMA in vSphere 6.5+**, but it does affect software licensing. For applications licensed per socket (e.g., SQL Server per-core/per-socket licensing), keep Cores per Socket as high as possible to minimize the number of licensed sockets. For example, a 4-vCPU VM configured as 1 Socket x 4 Cores uses 1 socket license; configured as 4 Sockets x 1 Core uses 4 socket licenses -- despite identical performance.

#### 5.3.7 Document Everything

Maintain thorough documentation of all right-sizing activities:

- Pre-change state: allocated resources, utilization metrics, application information.
- Proposed change: new resource allocation, rationale, approval chain.
- Post-change state: utilization metrics after the change, any issues observed.
- Rollback plan: steps to revert the change if problems occur.

This documentation is invaluable for auditing, troubleshooting, and building institutional knowledge.

---

## 6. Percentile-Based Utilization Analysis

### 6.1 Why Average Is Not Enough

Relying on average utilization values for right-sizing decisions is a common and dangerous mistake. Averages hide peaks, and peaks are what determine whether a VM has sufficient resources.

**Example:**

Consider a VM observed over a 24-hour period:
- **20 hours** at 5% CPU utilization (idle overnight and during light-activity periods)
- **4 hours** at 95% CPU utilization (peak business hours / batch processing)

The arithmetic average is:

```
Average = (20 hours x 5% + 4 hours x 95%) / 24 hours
Average = (100 + 380) / 24
Average = 480 / 24
Average = 20%
```

An average of 20% suggests the VM is massively over-provisioned. However, during the 4-hour peak period, the VM is at 95% -- nearly maxed out. If this VM were right-sized based on the average (say, reducing vCPUs by 80% to match the 20% average), it would catastrophically fail during peak hours.

This example illustrates the fundamental problem with averages: they compress the distribution and obscure the true demand profile. A VM right-sized to its average utilization would be starved during peak periods and would experience severe performance degradation or failure.

Percentile-based analysis solves this problem by preserving the shape of the utilization distribution and providing visibility into the actual peaks.

### 6.2 Percentile Definitions

Percentiles divide a sorted dataset into 100 equal parts. The Nth percentile is the value below which N% of the data points fall. For utilization analysis, percentiles reveal the proportion of time that utilization was at or below a certain level.

#### P50 (Median / 50th Percentile)

The P50 value is the median -- the middle value when all data points are sorted. 50% of the time, utilization was at or below the P50 value, and 50% of the time it was above.

- **Interpretation:** Represents the "typical" or "normal" utilization level.
- **Use for right-sizing:** Helps identify the baseline workload level. VMs with very low P50 values are idle most of the time.

#### P90 (90th Percentile)

The P90 value means that 90% of the time, utilization was at or below this level. Only 10% of the time did utilization exceed it.

- **Interpretation:** Represents the "high-normal" utilization level. Useful for sizing decisions that need to accommodate most (but not all) peak periods.
- **Use for right-sizing:** P90 captures most peak activity while excluding the extreme outliers. It is a good target for non-critical workloads where occasional saturation is acceptable.

#### P95 (95th Percentile)

The P95 value means that 95% of the time, utilization was at or below this level. Only 5% of the time did utilization exceed it.

- **Interpretation:** Represents the "near-peak" utilization level. Captures almost all peak activity.
- **Use for right-sizing:** P95 is the most commonly recommended percentile for right-sizing. It captures the sustained peaks while excluding rare extreme spikes. Right-sizing to P95 with a safety buffer provides a balance between efficiency and reliability.

#### P99 (99th Percentile)

The P99 value means that 99% of the time, utilization was at or below this level. Only 1% of the time did utilization exceed it.

- **Interpretation:** Represents the "extreme peak" utilization level. Includes almost all peak activity.
- **Use for right-sizing:** P99 is used for latency-sensitive, mission-critical applications where any resource starvation is unacceptable. Right-sizing to P99 is conservative but ensures that the VM can handle virtually all peak periods.

### 6.3 Percentile Thresholds

The following thresholds provide benchmarks for interpreting percentile-based utilization values:

#### 6.3.1 CPU Percentile Thresholds

| P95 CPU Value  | Status           | Interpretation                                      |
|----------------|------------------|------------------------------------------------------|
| < 20%          | Over-provisioned | VM has ample CPU headroom at the near-peak level.    |
| 20% - 60%      | Healthy          | Good CPU utilization during peak periods.           |
| 60% - 75%      | Attention        | VM is using significant CPU during peaks. Monitor.  |
| > 75%          | Critical         | VM is nearly maxed out during peak periods. May need more CPU. |

#### 6.3.2 Memory Percentile Thresholds

| P95 Memory Workload Value | Status           | Interpretation                                      |
|---------------------------|------------------|------------------------------------------------------|
| < 40%                     | Over-provisioned | VM has ample memory headroom during peak periods.    |
| 40% - 70%                 | Healthy          | Good memory utilization during peak periods.         |
| 70% - 80%                 | Attention        | VM is using significant memory during peaks. Monitor. |
| > 80%                     | Critical         | VM is near memory exhaustion during peaks. May need more memory. |

### 6.4 Percentile-Based Right-Sizing Decision

Using percentile values in combination, VMs can be classified into three categories:

#### Over-Provisioned (Down-Size Candidates)

A VM is classified as over-provisioned when:
- **CPU:** P95 < 20% AND P50 < 10%
- **Memory:** P95 < 20% AND P50 < 10%

These thresholds indicate that even during peak periods, the VM is barely using its resources. The P50 threshold (representing typical/normal utilization) being very low confirms the VM is consistently idle.

**Additional supporting indicators:**
- Low vROps Efficiency score (Yellow or Red badge).
- Low Workload badge (consistently Green).
- CPU Demand is much lower than vCPU allocation.
- Guest Needed Memory is much lower than allocated memory.

#### Well-Sized

A VM is well-sized when:

**CPU:**
- P50: 15% - 35%
- P95: 40% - 60%

**Memory:**
- P50: 25% - 45%
- P95: 50% - 70%

These ranges indicate that the VM has healthy utilization during normal periods and reasonable headroom during peaks. The gap between P50 and P95 shows that the VM does have peak periods (it is not completely flat), but the peaks are well within the allocated capacity.

**Additional supporting indicators:**
- Green Efficiency badge.
- Green or low-Yellow Health badge.
- CPU ready time < 5%.
- No balloon or swap activity.

#### Under-Provisioned (Up-Size Candidates)

A VM is classified as under-provisioned when:
- **CPU:** P95 > 75%
- OR
- **Memory Workload P95:** > 80%

These thresholds indicate that during peak periods, the VM is near or exceeding its capacity. Even though the VM may be fine during normal periods (P50 may be moderate), the peak periods are too close to the limit.

**Additional supporting indicators:**
- High Workload badge (Yellow or Red).
- CPU ready time > 5%.
- Memory ballooning or swapping.
- Application performance complaints during peak periods.

### 6.5 Combining Percentile Analysis with vROps Metrics

Percentile analysis and vROps metrics are complementary. The strongest right-sizing decisions combine both:

| Analysis Method    | Strengths                                      | Limitations                                      |
|--------------------|------------------------------------------------|--------------------------------------------------|
| Percentile Analysis | Captures peak behavior, distribution-aware, precise  | Requires custom data export and calculation     |
| vROps Metrics      | Automated, badge-based, continuous, holistic   | Uses averages internally, may miss peak patterns |
| Combined Approach  | Best of both: vROps identifies candidates, percentile validates | Slightly more effort, but far more reliable  |

**Recommended combined workflow:**
1. Use vROps badges and recommendations to identify initial right-sizing candidates.
2. Export detailed metric data for those candidates.
3. Calculate P50/P90/P95/P99 values for CPU and memory.
4. Compare percentile values against the thresholds in Section 6.4.
5. Use the combined assessment to make the final right-sizing decision.

This approach leverages vROps's automation for broad identification and percentile analysis for precise validation.

### 6.6 How to Obtain Percentile Data

vROps does not natively display P50/P90/P95/P99 percentile values in its standard dashboards. However, there are three practical methods to obtain this data:

**Aria Operations 8.x Built-in Percentile Display:**
- The **VM Reclamation Dashboard** and **Cluster Capacity Dashboard** in Aria Operations 8.x already display 99th percentile performance metrics natively. These built-in dashboards apply P99 filtering automatically, providing a ready-to-use view of peak utilization without requiring custom calculation or data export.
- However, the **capacity policy engine does NOT support configurable percentile settings**. You cannot set a policy to analyze at P50, P90, or P95 -- the engine uses its own internal aggregation. For right-sizing decisions at specific percentile levels other than P99, you must use the methods below.
- **For custom percentile analysis (P50/P95 and other levels), CSV export and external calculation remains the primary method.** Export the raw metric data using Method 1 or Method 3 below, then calculate the desired percentile values using Python, a spreadsheet, or your preferred analysis tool.

#### Method 1: Export CSV + Python Script

This is the most flexible and commonly used approach:

**Step 1: Export data from vROps**
1. Navigate to the VM detail page in vROps.
2. Go to the "Metrics" tab.
3. Select CPU Usage (%) and Memory Usage (%) metrics.
4. Set the time range to 2-4 weeks.
5. Export the data as a CSV file.

**Step 2: Calculate percentiles using Python**

```python
import pandas as pd
import numpy as np

# Load the exported CSV file
df = pd.read_csv('vrops_metrics_export.csv')

# Calculate percentile values for CPU Usage
cpu_p50 = np.percentile(df['cpu_usage'], 50)
cpu_p90 = np.percentile(df['cpu_usage'], 90)
cpu_p95 = np.percentile(df['cpu_usage'], 95)
cpu_p99 = np.percentile(df['cpu_usage'], 99)

# Calculate percentile values for Memory Usage
mem_p50 = np.percentile(df['memory_usage'], 50)
mem_p90 = np.percentile(df['memory_usage'], 90)
mem_p95 = np.percentile(df['memory_usage'], 95)
mem_p99 = np.percentile(df['memory_usage'], 99)

# Print results
print("CPU Usage Percentiles:")
print(f"  P50: {cpu_p50:.1f}%")
print(f"  P90: {cpu_p90:.1f}%")
print(f"  P95: {cpu_p95:.1f}%")
print(f"  P99: {cpu_p99:.1f}%")
print()
print("Memory Usage Percentiles:")
print(f"  P50: {mem_p50:.1f}%")
print(f"  P90: {mem_p90:.1f}%")
print(f"  P95: {mem_p95:.1f}%")
print(f"  P99: {mem_p99:.1f}%")

# Classify the VM
if cpu_p95 < 30 and cpu_p50 < 15:
    print("\nCPU Classification: OVER-PROVISIONED")
elif cpu_p95 > 75:
    print("\nCPU Classification: UNDER-PROVISIONED")
elif 20 <= cpu_p50 <= 40 and 40 <= cpu_p95 <= 60:
    print("\nCPU Classification: WELL-SIZED")
else:
    print("\nCPU Classification: REQUIRES FURTHER ANALYSIS")

if mem_p95 < 30 and mem_p50 < 15:
    print("Memory Classification: OVER-PROVISIONED")
elif mem_p95 > 80:
    print("Memory Classification: UNDER-PROVISIONED")
elif 30 <= mem_p50 <= 50 and 50 <= mem_p95 <= 70:
    print("Memory Classification: WELL-SIZED")
else:
    print("Memory Classification: REQUIRES FURTHER ANALYSIS")
```

#### Method 2: vROps Custom Dashboard

vROps allows the creation of custom dashboards with custom widgets that can display percentile-like information:

1. **Create a Custom Metric Chart Widget:** Use the "Metric Chart" widget type and configure it to show "Max" values for the selected metrics over the time range. While this is not exactly a P95, the "Max" over a 5-minute interval can approximate a high-percentile value.
2. **Use the "Top-N" Widget:** Configure a Top-N widget to show VMs ranked by peak CPU or memory usage. This highlights the VMs with the highest peak utilization.
3. **Create Super Metrics:** Advanced users can create Super Metrics in vROps that approximate percentile calculations. While vROps does not have a native percentile function, Super Metrics can combine aggregate functions (min, max, average) over different time ranges to approximate percentile behavior.

#### Method 3: vROps REST API with curl

For automated, programmatic access to vROps data, the REST API provides the most flexibility:

```bash
# Example: Query CPU usage metric for a specific VM over a 4-week period
# Replace the placeholder values with your environment details

VROPS_HOST="vrops.example.local"
VROPS_USER="admin"
VROPS_PASS="password"
VM_ID="vm-123"
# RollupType: AVG=1, MIN=2, MAX=3, SUM=4, LATEST=5
# Use MAX (3) to approximate P99/P100 behavior
ROLLUP_TYPE="3"
INTERVAL_TYPE="5"  # 5-minute intervals
BEGIN_TIME=$(($(date +%s) - 2419200))  # 4 weeks ago in epoch seconds
END_TIME=$(date +%s)  # now in epoch seconds

curl -k -u "${VROPS_USER}:${VROPS_PASS}" \
  "https://${VROPS_HOST}/suite-api/api/resources/${VM_ID}/statkeys/cpu|usage_average/rolluptype/${ROLLUP_TYPE}/intervaltype/${INTERVAL_TYPE}/begin/${BEGIN_TIME}/end/${END_TIME}" \
  -H "Accept: application/json" \
  -o vm_cpu_usage.json

# The response will contain time-series data that can be processed
# to calculate percentiles using Python, jq, or other tools
```

**Processing the API response:**

The API returns JSON data with time-stamped values. To calculate percentiles:
1. Parse the JSON response to extract all data point values.
2. Use Python, a spreadsheet application, or a statistical tool to calculate P50/P90/P95/P99 from the values.
3. The API approach is best suited for automation and integration with existing tooling.

### 6.7 Practical Recommendations

Based on real-world experience with percentile-based right-sizing, the following recommendations will help maximize the value of this approach:

#### 6.7.1 Always Use P95 as the Primary Sizing Metric

P95 provides the best balance between capturing peak behavior and excluding rare outliers. It is the recommended default for right-sizing most workloads. Use P99 for mission-critical applications and P90 for non-critical utility VMs.

#### 6.7.2 Account for Data Granularity

vROps collects metrics at specific intervals (typically 5 minutes for standard metrics). A 5-minute sample represents the average over that 5-minute window, which means very short spikes (< 5 minutes) may be averaged out. If your application has very short, intense spikes, consider using real-time metrics (20-second intervals) or P99 values to ensure these spikes are captured.

#### 6.7.3 Analyze Full Business Cycles

Ensure your analysis period covers at least one complete business cycle:
- **Daily cycle:** 24 hours to capture day vs. night patterns.
- **Weekly cycle:** 7 days to capture weekday vs. weekend differences.
- **Monthly cycle:** 4 weeks to capture end-of-month/period processing peaks.
- **Seasonal cycle:** For workloads with known seasonal peaks, include comparable historical data.

#### 6.7.4 Consider Application-Specific Patterns

Different applications have different utilization profiles:
- **Web servers:** Typically have moderate, predictable utilization patterns.
- **Database servers:** May have sharp, unpredictable query-driven spikes.
- **Batch processing:** May have very low utilization most of the time with intense, predictable peaks.
- **Development/test VMs:** Often severely over-provisioned; excellent right-sizing candidates.

Tailor your percentile thresholds and safety buffers to the application type.

#### 6.7.5 Use Percentile Gaps to Assess Variability

The gap between P50 and P95 (or P99) indicates how variable the workload is:
- **Small gap (P50 ~ P95):** Workload is steady and predictable. Lower safety buffer is acceptable.
- **Large gap (P50 << P95):** Workload is highly variable. Larger safety buffer is recommended.

For example:
- VM A: P50 = 30%, P95 = 35% (steady workload)
- VM B: P50 = 20%, P95 = 80% (variable workload)

Both VMs have similar P50 values, but VM B requires a much larger safety buffer due to its high variability. If right-sized to P95 alone, VM B would have no headroom during peak periods.

#### 6.7.6 Combine Percentile Analysis with vROps Alerts

Set up vROps alerts based on both average and peak thresholds:
- **Average-based alerts:** Trigger when average utilization exceeds thresholds for sustained periods (e.g., CPU > 80% for > 30 minutes).
- **Peak-based alerts:** Trigger when instantaneous usage exceeds critical thresholds (e.g., CPU > 95% at any point).

This dual approach ensures that both sustained overcommit and short-duration spikes are detected.

#### 6.7.7 Automate Where Possible

For large environments, manual percentile analysis of every VM is impractical. Automate the process:
- Use the vROps REST API to extract metric data programmatically.
- Use Python scripts (as shown in Section 6.6) to calculate percentiles at scale.
- Generate automated reports that classify VMs into over-provisioned, well-sized, and under-provisioned categories.
- Schedule these reports to run weekly or monthly as part of the ongoing right-sizing process.

---

## 7. Quick Reference Card

### 7.1 CPU Quick Reference

| Metric          | Normal Range    | Warning Range    | Critical Range   | Action                                         |
|-----------------|-----------------|------------------|------------------|------------------------------------------------|
| CPU Usage       | 20% - 70%       | < 20% or 70%-85% | > 85%            | < 20%: Consider down-sizing; > 85%: Consider up-sizing |
| CPU Ready       | <= 5%           | 5% - 10%        | > 10%            | > 10%: Investigate host overcommit, reduce vCPU count |
| CPU Demand      | < 60% of alloc  | 60% - 80%       | > 80% of alloc   | Ready > 5% AND Usage > 70%: Real contention (under-provisioned). Ready > 5% AND Usage low: Too many vCPUs (reduce vCPUs). |
| Co-Stop         | < 3%            | 3% - 10%        | > 10%            | > 10%: Reduce vCPU count                       |
| vCPU:pCPU Ratio | 1:1 - 2:1       | 2:1 - 4:1       | > 4:1            | > 4:1: Review host overcommit level           |

**vCenter to esxtop Conversion:** vCenter Ready (ms) = esxtop Ready (%) x 200

### 7.2 Memory Quick Reference

| Metric          | Normal Range    | Warning Range    | Critical Range   | Action                                         |
|-----------------|-----------------|------------------|------------------|------------------------------------------------|
| Memory Usage    | No universal normal range -- depends on data source (see Section 4.1.1). Use Guest Needed Memory and Memory Workload instead. | | | See Section 4.1.1 for detailed guidance |
| Memory Workload | < 40%           | 40% - 70%        | > 85%            | > 85%: Investigate balloon/swap activity        |
| Guest Needed Mem| < 80% of alloc  | 80% - 95%        | > 95%            | > 95%: Memory is tight                         |
| Balloon         | 0 MB            | < 5% of alloc    | > 10% of alloc   | Any balloon = host under ~4% free memory       |
| Swap In/Out     | 0 KB/s          | N/A              | > 0 KB/s         | Any swap = critical, investigate immediately   |
| Compressed      | < 5% of consum  | 5% - 10%         | > 10%            | High compression = host under ~2% free memory  |
| Host Free Mem   | >= 6%           | ~ 4%             | ~ 2%             | ~ 2%: Swap active; ~ 1%: Crisis               |

### 7.3 Right-Sizing Action Summary

| Condition | CPU Action | Memory Action |
|-----------|------------|---------------|
| Over-provisioned (Efficiency Red/Yellow, Usage < 20%, P95 < 20%) | Remove 1-2 vCPUs. Monitor for 1-2 weeks. | Reduce allocation in 25% increments. Reconfigure app settings if needed. |
| Well-sized (Efficiency Green, Usage 20-70%, P50/P95 in normal range) | No change. Continue monitoring. | No change. Continue monitoring. |
| Under-provisioned (Usage > 85%, P95 > 75%, Ready > 5%) | Add 1 vCPU. Verify host capacity. Consider NUMA. | Increase allocation. Check host free memory. |
| High Co-Stop (> 10%) despite high usage | Reduce vCPUs (counter-intuitive improvement). | N/A -- CPU-only issue. |
| Host-level memory pressure (balloon/swap) | N/A -- May need to reduce other VMs' memory. | Reduce memory on OTHER over-provisioned VMs on the same host. |
| NUMA misalignment | Reduce vCPUs to fit within one NUMA node. | N/A -- CPU configuration issue. |

### 7.4 Percentile Decision Quick Reference

| Classification | CPU Criteria              | Memory Criteria            | Action          |
|----------------|---------------------------|----------------------------|-----------------|
| Over-provisioned | P95 < 20% AND P50 < 10% | P95 < 20% AND P50 < 10%   | Down-size       |
| Well-sized       | P50: 15-35%, P95: 40-60%  | P50: 25-45%, P95: 50-70%  | Monitor         |
| Under-provisioned | P95 > 75%              | P95 > 80%                  | Up-size         |

### 7.5 Reclamation Chain Quick Reference

| Host Free Memory | Active Mechanism         | VM-Level Indicator    | Severity |
|-------------------|--------------------------|-----------------------|----------|
| >= 6%             | TPS (Page Sharing)       | N/A                   | Low      |
| ~ 4%              | Balloon Driver           | Balloon > 0 MB        | Medium   |
| ~ 2%              | Compression + Swapping    | Compressed > 0, Swap > 0 | High    |
| ~ 1%              | Crisis Mode              | All indicators active | Critical |

### 7.6 vROps Badge Quick Reference

| Badge       | 0-33 (Green)              | 34-66 (Yellow)             | 67-100 (Red)               |
|-------------|---------------------------|----------------------------|----------------------------|
| Health      | No active problems        | Active symptoms            | Serious problems           |
| Risk        | Low future risk           | Moderate future risk       | High future risk           |
| Efficiency  | Well-sized                | Moderately over-provisioned | Severely over-provisioned |
| Workload    | Low workload intensity    | Moderate workload          | Near or at capacity limits |

### 7.7 Workflow Summary

| Step | Action                         | Key Deliverable                          |
|------|--------------------------------|------------------------------------------|
| 1    | Environment Preparation        | vROps configured, policies set, stakeholders engaged |
| 2    | Current State Analysis         | Baseline metrics, cluster-level assessment |
| 3    | Identify Candidates            | Categorized candidate list (Quick Wins, Moderate, Complex) |
| 4    | Validate and Execute           | What-If analysis complete, changes approved and applied |
| 5    | Continuous Monitoring          | Post-change metrics reviewed, process recurring quarterly |

---

## 8. References

1. VMware, "vRealize Operations Manager Documentation," VMware Documentation Portal. https://docs.vmware.com/en/vRealize-Operations-Manager/

2. VMware, "vSphere Monitoring and Performance Guide," VMware Documentation Portal. https://docs.vmware.com/en/VMware-vSphere/

3. VMware, "Understanding Memory Management in VMware vSphere," VMware Technical White Paper. https://www.vmware.com/content/dam/digitalmarketing/vmware/en/pdf/techpaper/vsphere-memory-management.pdf

4. VMware, "CPU Performance and Tuning Guide for vSphere," VMware Technical White Paper. https://www.vmware.com/content/dam/digitalmarketing/vmware/en/pdf/techpaper/vsphere-cpu-performance.pdf

5. VMware, "vRealize Operations Manager: Right-Sizing VMs," VMware Blog and KB Articles. https://docs.vmware.com/en/vRealize-Operations-Manager/

6. VMware, "vSphere Resource Management Guide," VMware Documentation Portal. https://docs.vmware.com/en/VMware-vSphere/

7. VMware, "vRealize Operations Manager API Documentation," VMware Developer Portal. https://code.vmware.com/apis/1129/vrealize-operations

8. VMware, "NUMA Deep Dive," VMware Technical White Paper. https://www.vmware.com/content/dam/digitalmarketing/vmware/en/pdf/techpaper/vsphere-numa-paper.pdf

9. VMware Knowledge Base (KB), "Troubleshooting CPU Ready Time," VMware KB Articles. https://kb.vmware.com/

10. VMware Knowledge Base (KB), "Memory ballooning and swapping in ESXi," VMware KB Articles. https://kb.vmware.com/

---

*Document Version: 1.0*
*Last Updated: June 2026*
*Scope: VMware vSphere / vRealize Operations Manager VM Right-Sizing*
