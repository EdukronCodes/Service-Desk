# P1 — Critical incidents (13)

Typical **P1** traits: org-wide or safety/regulatory impact, major security, no workaround, or revenue-critical outage.

---

## 1) Complete internet/WAN outage (HQ)

**Incident:** All sites lose outbound internet and cloud SaaS at the same time.

**Symptoms:** No web, VPN down, calls fail if VoIP is cloud-only.

**Step-by-step fix:**

1. Confirm scope (all users vs one VLAN) via monitoring and bridge call.
2. Check ISP circuit status portal / NOC ticket; verify demarc/router interface errors.
3. If BGP/MPLS: validate neighbor state, prefix advertisements, recent change window.
4. Failover to backup circuit if designed; otherwise expedite ISP dispatch.
5. Communicate ETA every 15–30 minutes; log timestamps and actions.

---

## 2) Active Directory / authentication meltdown

**Incident:** Users cannot sign in to Windows, apps, or Wi‑Fi (Kerberos/LDAP failures).

**Symptoms:** Event 5719/5805 spikes, DC replication errors, mass lockouts.

**Step-by-step fix:**

1. Identify if issue is DC reachability vs account policy vs time skew.
2. Verify PDC emulator reachable; check **w32tm** skew on DCs and clients.
3. Review replication (`repadmin /replsummary`); isolate broken DC if needed.
4. Restore from backup only per AD recovery runbook (authoritative restore risk).
5. Stabilize DNS (SRV records) and confirm DHCP hands correct DNS suffix/search.

---

## 3) Email completely down (Exchange Online / on‑prem)

**Incident:** No mail flow in or out for the organization.

**Symptoms:** SMTP queues backing up, transport service stopped, MX misroute.

**Step-by-step fix:**

1. Check service health dashboard (cloud) or transport logs (on‑prem).
2. Validate MX/DNS/SPF/DKIM/DMARC for accidental changes.
3. Inspect connectors, TLS certs, throttling, IP blocks on spam filters.
4. For on‑prem: restart transport cautiously; clear poison queues per policy.
5. Restore from known-good config snapshot if change-caused.

---

## 4) Ransomware / mass encryption alert

**Incident:** EDR alerts “mass file modifications,” shares show ransom notes.

**Symptoms:** High CPU on endpoints, suspicious processes, SMB churn.

**Step-by-step fix:**

1. Invoke **incident response** play: isolate segments, preserve evidence.
2. Disable compromised accounts; revoke sessions/tokens; block IOCs.
3. Identify patient zero via EDR timeline; stop lateral movement (RDP/SMB).
4. Engage security/IR vendor; begin legal/comms per policy.
5. Recovery only from clean backups after containment approval.

---

## 5) Core ERP unavailable (finance month-end)

**Incident:** SAP/Oracle/NetSuite unavailable; booking halted.

**Symptoms:** App gateway timeouts, DB connection pool exhausted.

**Step-by-step fix:**

1. Confirm DB up (`listener`, cluster, AG status).
2. Check app servers, JVM heap, thread dumps, recent deploy.
3. Review DB blocking sessions/long queries; kill only per DBA approval.
4. Scale/read-replica redirect if architecture supports it.
5. Roll back bad release if correlated; document RTO/RPO decisions.

---

## 6) Data center power/cooling failure

**Incident:** Rack thermal trip or PDU fault; hosts shutting down.

**Symptoms:** iDRAC/iLO unreachable clusters; red environmental alarms.

**Step-by-step fix:**

1. Contact facilities/DC ops; verify CRAC/PDU load and failover paths.
2. Graceful shutdown order if required; protect storage arrays first per runbook.
3. Bring hosts up in dependency order: storage → network → hypervisor → VMs.
4. Validate VM integrity, cluster quorum, database recovery.
5. Post-incident: capacity review and monitoring thresholds.

---

## 7) Major DDoS against public web property

**Incident:** Public site/API unreachable externally but internal OK.

**Symptoms:** Edge saturation, high SYN rates, origin overload.

**Step-by-step fix:**

1. Engage WAF/CDN/mitigation provider; enable under-attack mode.
2. Rate limit/geo block cautiously; validate legit traffic patterns.
3. Tune origin protection (keep-alive, caching, circuit breakers).
4. Law enforcement/legal if extortion; preserve logs.
5. Post-mortem: architecture hardening + monitoring SLOs.

---

## 8) Identity provider outage (Okta / Entra ID SSO)

**Incident:** SSO breaks for most SaaS apps.

**Symptoms:** SAML/OIDC errors, cert mismatches, token failures.

**Step-by-step fix:**

1. Check IdP status page; verify signing cert expiry and rollover.
2. Validate federation metadata, redirect URIs, clock skew.
3. If cert issue: restore prior cert or upload correct metadata to SPs.
4. Temporary break-glass local accounts only if approved and audited.
5. Communicate workaround limits and re-enable SSO safely.

---

## 9) Storage array failure (LUNs offline)

**Incident:** VMs crash; databases dismount.

**Symptoms:** SCSI errors, paths down, datastore inaccessible.

**Step-by-step fix:**

1. Check multipathing and single points of failure; confirm SAN fabric zoning.
2. Engage storage vendor support; collect logs/SNMP traps.
3. Attempt controller failover; avoid destructive rebuild without guidance.
4. Restore from replica/backup if corruption risk.
5. Validate backups before declaring recovery complete.

---

## 10) Critical security breach: domain admin compromise suspected

**Incident:** Alerts for DCSync/Golden Ticket patterns.

**Symptoms:** Unexpected admin logons, new GPO, shadow admin accounts.

**Step-by-step fix:**

1. Treat as **P1 security incident**; isolate AD management jump hosts.
2. Plan KRBTGT reset carefully, reset privileged creds, revoke tickets per IR runbook.
3. Disable suspect accounts; review AD changes and GPO edits.
4. Full EDR sweep; preserve logs to SIEM.
5. Recovery per IR: rebuild trust boundaries if backdoors persist.

---

## 11) Payroll processing batch failed on deadline

**Incident:** Payroll engine errors; pay file not generated.

**Symptoms:** Job abort codes, DB constraint violations, missing tax tables.

**Step-by-step fix:**

1. Stop reruns that could duplicate payments; open “freeze” comms to HR.
2. Identify failing stage (import/calc/export); restore staging dataset if needed.
3. Vendor hotfix or parameter correction; validate in test tenant.
4. Generate audit reconciliation report before release.
5. Execute approved manual workaround if legally allowed.

---

## 12) Hospital/clinical system outage (EHR read/write)

**Incident:** EHR down; patient safety procedures invoked.

**Symptoms:** Citrix farm saturation, DB offline, interface engine stopped.

**Step-by-step fix:**

1. Notify clinical leadership; switch to downtime forms per policy.
2. Triage Citrix/VDI vs app vs DB; check interface queues (HL7).
3. Engage vendor TAM; prioritize patient-critical workflows.
4. Recover in validated order; verify orders/results sync integrity.
5. Run reconciliation for missed messages after recovery.

---

## 13) Cloud region-wide provider incident affecting primary workloads

**Incident:** AWS/Azure/GCP health event impacts multiple services.

**Symptoms:** Elevated error rates across AZ/region; control plane issues.

**Step-by-step fix:**

1. Confirm via provider status + internal synthetic monitors.
2. Fail over to DR region if designed (DNS/global LB, DB replication role swap).
3. Reduce blast radius: disable nonessential jobs, scale caches, shed load.
4. Communicate externally per comms plan.
5. Post-incident: DR drill gaps and dependency mapping updates.
