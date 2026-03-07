# Enterprise VMware to Google Cloud Migration Architecture

A comprehensive migration architecture framework for transitioning enterprise VMware infrastructure to Google Cloud Platform. This document covers current state assessment, GCP landing zone design, migration wave planning, data transfer strategy, and risk management for a 500 VM / 200TB enterprise migration.

**Disclaimer:** All figures, metrics, cost estimates, infrastructure specifications, and organizational details are for illustrative and hypothetical purposes only. Architecture patterns and operational procedures reflect practical knowledge from production GCP deployments, but all numerical data and organizational references are fictitious. Perform your own due diligence before applying these concepts to real environments.

---

## Key Metrics

| Metric | Value |
|--------|-------|
| Virtual Machines | 500 across 3 datacenters |
| Total Data Volume | 200TB |
| Applications | 45 (15 Tier 1, 20 Tier 2, 10 Tier 3) |
| Migration Timeline | 16 weeks (5 waves) |
| On-Premises 3-Year TCO | $4,790,000 |
| GCP 3-Year TCO | $2,224,060 |
| Total 3-Year Savings | $2,565,940 (53.6%) |
| Break-Even Point | Month 14 |

---

## Architecture Diagram

![Migration Architecture](docs/vmware-gcp-architecture.svg)

---

## Documents

| File | Description |
|------|-------------|
| `VMware_to_GCP_Migration_Architecture.docx` | Full architecture document — tables, diagrams, and implementation detail |

---

## Current State

### Datacenter Inventory

| Datacenter | Role | VMs | Storage | ESXi Hosts | Compute |
|------------|------|-----|---------|-----------|---------|
| DC1 - Virginia | Primary Production | 220 | 80TB | 12 | 384 vCPU / 3TB RAM |
| DC2 - California | Secondary Production | 180 | 60TB | 10 | 320 vCPU / 2.5TB RAM |
| DC3 - Texas | DR / Dev / Test | 100 | 60TB | 6 | 192 vCPU / 1.5TB RAM |
| **Total** | | **500** | **200TB** | **28** | **896 vCPU / 7TB RAM** |

Storage platforms: Dell EMC Unity SAN (DC1), NetApp AFF A300 (DC2), Pure Storage FlashArray (DC3).

### Technical Debt

25% of hosts past recommended lifecycle, 18% of Windows servers on unsupported Server 2012 R2, 12% of Linux VMs on CentOS 7 approaching EOL, Oracle 11g and SQL Server 2012 on extended or out-of-support status, 60% of VMs exhibiting configuration drift, and 40% of operational runbooks outdated by more than two years.

### Operational Pain Points

- Capacity: 8-12 week hardware lead times, storage expansion requires forklift upgrades
- DR: 24-hour RPO / 8-12 hour RTO with manual recovery, semi-annual testing only
- Management: 4 FTE dedicated to infrastructure, 2-3 day VM provisioning cycle
- Cost: $480,000/year in facilities and power, 18% annual increase in maintenance contracts

### Performance Baselines (30-Day Window)

| Metric | Average | Peak | Post-Migration Target |
|--------|---------|------|-----------------------|
| CPU Utilization | 45% | 78% | Within 15% of baseline |
| Memory Utilization | 60% | 85% | Within 15% of baseline |
| Storage IOPS | 12,000 | 45,000 | >95% of baseline |
| Network Throughput | 2.5 Gbps | 8 Gbps | >95% of baseline |

---

## Target GCP Architecture

### Organization Structure

Three-folder hierarchy with dedicated projects per concern:

- **Production:** prod-compute, prod-gke, prod-data, prod-network (Shared VPC host), prod-security
- **Non-Production:** dev-compute, staging-compute, test-automation, sandbox
- **Shared Services:** shared-vpc, shared-logging, shared-monitoring, shared-security

Resource naming convention: `{env}-{service}-{resource}-{location}-{instance}`

### Regional Strategy

| Region | Role | Services |
|--------|------|---------|
| us-central1 (Primary) | All core workloads | Compute, databases, storage |
| us-east1 (Secondary) | DR failover, read replicas | Hot standby, CDN origin, backup |
| us-west1 (Tertiary) | Regional workloads | Caching, west coast users |

### Network Architecture

Shared VPC hub-and-spoke model reserving the full 10.0.0.0/8 CIDR block. Subnets organized by region and tier:

- **us-central1:** Web (10.1.0.0/20), App (10.1.16.0/20), Data (10.1.32.0/20), GKE pods (10.1.64.0/19), GKE services (10.1.96.0/20), Management (10.1.112.0/24)
- **us-east1:** Mirror layout using 10.2.x.x range
- **us-west1:** Web and app tiers using 10.3.x.x range

**Hybrid Connectivity:** 10 Gbps Dedicated Interconnect from Equinix Ashburn with 4 VLAN attachments (5-8ms latency). HA Cloud VPN with dual 3 Gbps tunnels as backup (15-20ms latency).

**Firewall — Defense in Depth:**

- Layer 7 (Cloud Armor): DDoS protection, OWASP Top 10 WAF, rate limiting at 1,000 req/min per client, ML-based adaptive protection
- Layer 4 (VPC Firewall): Default deny-all ingress, tiered allow rules scoped to minimum required ports and sources
- Segmentation: Web tier receives only from load balancers; app tier only from web tier; data tier only from app tier

### Compute Strategy

| Family | Use Case | VM Count | Optimization |
|--------|----------|----------|-------------|
| N2 Standard | Web/app, general workloads | ~280 | 3-year CUD |
| C2 Compute | Batch processing, encoding | ~30 | Preemptible/Spot |
| M2 Memory | In-memory DBs, caching | ~40 | Right-sized |

**GKE (Modernization Target):** Regional cluster in us-central1 with 99.95% SLA, three node pools — General (n2-standard-4, 6-20 nodes), Memory-Intensive (n2-highmem-4, 3-10 nodes), Batch (c2-standard-8, 0-15 nodes scale-to-zero). Features: Workload Identity, Binary Authorization, GKE Dataplane V2, VPA/HPA, Network Policy, Cloud Armor.

### Data Layer

| Engine | Instances | Type | HA Mode | Cost/mo |
|--------|-----------|------|---------|---------|
| MySQL | 20 | db-n1-highmem-4 | Regional HA | $450/instance |
| PostgreSQL | 12 | db-n1-standard-4 | Regional HA | $350/instance |
| SQL Server | 8 | db-custom-8-32768 | Regional HA | $1,200/instance |

**Cloud Storage lifecycle tiers:**

| Tier | Volume | Cost/GB/mo | Use Case |
|------|--------|-----------|---------|
| Standard | 80TB | $0.020 | Active files, app data |
| Nearline | 70TB | $0.010 | Monthly access, backups |
| Coldline | 40TB | $0.004 | Quarterly access, retention |
| Archive | 10TB | $0.0012 | Compliance archives |

### Security and Compliance

- **Encryption at rest:** Google-managed keys (Phase 1), CMEK via Cloud KMS with 90-day rotation (Phase 2)
- **Encryption in transit:** TLS 1.2+ enforced for all external connections, SSL required for Cloud SQL
- **Secrets:** Secret Manager with automatic rotation and versioning
- **Perimeter:** VPC Service Controls around sensitive projects
- **Monitoring:** Security Command Center Premium — vulnerability scanning, threat detection, CIS benchmarks, PCI-DSS compliance

---

## Migration Strategy

### Application Tiering

| Tier | Count | Description | Examples |
|------|-------|-------------|---------|
| Tier 1 (Mission-Critical) | 15 | Customer-facing, payment processing | E-Commerce, Customer Portal, Payment |
| Tier 2 (Business-Critical) | 20 | Internal business operations | CRM, ERP, Data Warehouse, BI Platform |
| Tier 3 (Non-Critical) | 10 | Internal tools, batch, reporting | Wiki, Legacy Reporting, Dev Environments |

### Migration Readiness

| Status | VM Count | Description |
|--------|----------|-------------|
| Green - Ready | 350 (70%) | Compatible OS, no blockers |
| Yellow - Conditional | 120 (24%) | OS update required, minor config changes |
| Red - Requires Refactoring | 30 (6%) | Licensing constraints, hardware dependencies |

### Migration Patterns

**Pattern 1 — Lift-and-Shift (Migrate for Compute Engine):** For compatible OS versions and applications without source code access. Process: create target VPC, configure migration manager, add vCenter source, create test clones, schedule cutover, execute final sync, validate.

**Pattern 2 — Modernize to GKE:** For stateless, container-ready applications with source code access. Involves Dockerfile creation, Cloud Build pipeline, Kubernetes manifests, and Strangler Fig traffic shifting.

**Pattern 3 — Migrate to Managed Services:** Self-managed databases via Database Migration Service (continuous replication, minimal-downtime cutover). File servers to Cloud Storage (gsutil rsync / Storage Transfer Service) or Filestore. Caching to Memorystore, queues to Pub/Sub.

**Strangler Fig Pattern:** Mission-critical applications shift traffic incrementally via Cloud Load Balancer URL path rules: 0% new service, then 20%, 40%, 70%, 100% over several weeks with continuous error rate and latency monitoring. Dual-write pattern maintains data consistency during transition.

### Wave Plan

| Wave | Weeks | VMs | Tier | Approach | Downtime |
|------|-------|-----|------|----------|---------|
| Wave 1 | 1-2 | 20 | Pilot (Dev/Test) | Lift-and-Shift | Flexible |
| Wave 2 | 3-5 | 80 | Tier 3 Non-Critical | Lift-and-Shift | 24-48 hrs |
| Wave 3 | 6-10 | 200 | Tier 2 Business-Critical | Phased + Parallel | 4-8 hrs |
| Wave 4 | 11-14 | 150 | Tier 1 Mission-Critical | Strangler Fig | Near-zero |
| Wave 5 | 15-16 | 50 | Modernization | Containerize / Cloud-Native | Varies |

Wave 4 war room is staffed 24/7 with automated rollback triggers if error rates exceed 1% or latency exceeds 2x baseline.

Wave 5 targets 60-90% cost reduction on modernized workloads through pay-per-use and scale-to-zero (Cloud Run, Cloud Functions, Cloud Scheduler).

---

## Data Migration

### Transfer Method Selection

| Data Set | Volume | Method | Duration | Cost |
|----------|--------|--------|---------|------|
| Active Data | 100TB | Dedicated Interconnect + Rsync | ~8 days | $4,500 |
| Cold/Archive Data | 100TB | Transfer Appliance | ~20 days | $30,000 |
| Live Databases | 40TB | Database Migration Service (CDC) | 6-12 hr initial + CDC | Included |
| File Shares | 20TB | Storage Transfer Service | 3-10 days | Bandwidth only |

**Total transfer cost:** $34,500
**Year 1 storage cost:** $29,664/year ($2,472/month)
**Total data migration + Year 1 storage:** $64,164

### Validation Framework

- **Pre-migration:** MD5 checksums, database row counts and aggregate checksums per table
- **Post-migration:** File count and 10% random sample checksum comparison, row count verification, critical business query validation, foreign key and data type consistency checks
- **Continuous:** Automated replication monitoring every 15 minutes, alerting on replication lag >10 seconds

---

## Risk Management

### Risk Register

| ID | Risk | Probability | Impact | Mitigation |
|----|------|------------|--------|-----------|
| R-001 | Extended downtime during cutover | Medium | Critical | Pre-migration dry runs, automated rollback |
| R-002 | Data loss during transfer | Low | Critical | Checksums, validation, source retention |
| R-003 | Performance degradation | High | High | 4-week baseline collection, load testing, rightsizing |
| R-004 | Network connectivity failure | Medium | High | Redundant paths (Interconnect + VPN) |
| R-005 | Compliance violations | Low | Critical | Automated compliance checks, audit trails |
| R-006 | Team skill gaps | High | Medium | Google Cloud Skills Boost, vendor support |
| R-007 | Unforeseen application dependencies | Medium | High | Comprehensive dependency mapping, phased testing |

### Rollback Strategy

| Level | Action | Time Target | Approval | Trigger |
|-------|--------|------------|---------|---------|
| Level 1 | Traffic rollback via load balancer | <5 minutes | On-call engineer | Error rate >5%, complete outage |
| Level 2 | Database rollback via PITR | 15-30 minutes | Migration lead | Data corruption, integrity issues |
| Level 3 | Full application revert | 1-2 hours | Lead + Architect | Widespread issues |
| Level 4 | Full data restoration | 2-4 hours | Change control board | Multi-system data corruption |

All rollback procedures are rehearsed during Week -1. DNS TTLs are reduced to 60 seconds during all migration windows.

---

## Key Recommendations

- Adopt the phased wave approach to minimize risk through incremental validation
- Run dry runs, load tests, and rollback rehearsals before every wave
- Use Terraform for all infrastructure to ensure consistency and repeatability — see [vmware-gcp-hybrid-connectivity](https://github.com/gbhorne/vmware-gcp-hybrid-connectivity)
- Define rollback triggers and approval chains before migration begins, not during
- Optimize post-migration through continuous rightsizing, CUD purchases, and lifecycle policy tuning

---

## Related Repositories

- [vmware-gcp-hybrid-connectivity](https://github.com/gbhorne/vmware-gcp-hybrid-connectivity) — Terraform modules and connectivity configurations for VMware-to-GCP hybrid infrastructure

---

## Author

**Gregory B. Horne**
Cloud Solutions Architect

[GitHub: gbhorne](https://github.com/gbhorne) | [LinkedIn](https://linkedin.com/in/gbhorne)

---

## License

This project is provided as-is for educational and reference purposes.
