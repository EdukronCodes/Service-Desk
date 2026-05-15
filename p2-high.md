# P2 — High incidents (13)

Typical **P2** traits: large group affected, key business process impaired, or significant degradation without full org outage.

---

## 14) Single site LAN down (switch stack failure)

**Incident:** One office cannot access corp resources.

**Symptoms:** APs up but no DHCP, uplink errors, spanning-tree loop symptoms.

**Step-by-step fix:**

1. Identify failed switch/stack member; check power and optics.
2. If loop: isolate new cabling drops; enable BPDU guard best practices after.
3. Restore uplink redundancy; validate routing to core.
4. Re-test DHCP/DNS and captive portal.
5. Replace hardware RMA; update inventory.

---

## 15) VPN concentrator at capacity

**Incident:** Remote users cannot connect intermittently during peak.

**Symptoms:** “No licenses,” tunnel negotiation failures, high CPU.

**Step-by-step fix:**

1. Confirm license counts and session caps.
2. Add node/cluster member or shift users to alternate gateway.
3. Optimize split tunnel policy cautiously with security review.
4. Identify heavy clients (bulk sync) and throttle non-work traffic if policy allows.
5. Capacity plan for recurring peaks.

---

## 16) Microsoft Teams calling/meetings degraded

**Incident:** Audio drops, cannot join meetings for many users.

**Symptoms:** UDP blocked, local ISP congestion, proxy misconfig.

**Step-by-step fix:**

1. Check M365 service health.
2. Validate firewall rules for Teams media ports; bypass SSL inspection for Teams if required.
3. Test from multiple ISPs; compare Wi‑Fi vs wired.
4. Update clients; clear Teams cache if isolated corruption cases.
5. Escalate to network if packet loss on edge.

---

## 17) File server permissions broken after ACL change

**Incident:** Finance share inaccessible; “access denied” widespread.

**Symptoms:** Broken inheritance, wrong security groups applied.

**Step-by-step fix:**

1. Identify change record; compare ACL backup/snapshot.
2. Restore ACLs from backup or revert GPO “restricted groups” change.
3. Validate effective permissions on sample folders.
4. Re-test application service accounts.
5. Add change control evidence and monitoring for share ACL drift.

---

## 18) Print server spooler crashing (department impact)

**Incident:** Printing stops for a site.

**Symptoms:** Print spooler service stops, corrupt driver jobs.

**Step-by-step fix:**

1. Restart spooler on server (maintenance window if risky).
2. Remove offending driver/package; isolate bad printer model.
3. Update/replace driver; enable point-and-print restrictions per security baseline.
4. Clear stuck jobs; validate queues.
5. Consider driver isolation mode / universal drivers.

---

## 19) Wi‑Fi authentication failures (802.1X)

**Incident:** Many users cannot connect to corporate SSID.

**Symptoms:** RADIUS rejects, cert errors, machine auth fails.

**Step-by-step fix:**

1. Check NPS/RADIUS logs; verify NAS secret/config drift.
2. Validate Wi‑Fi cert expiry on controller and client trust chain.
3. Confirm AD computer accounts exist for machine auth.
4. Test with known-good device; compare EAP type settings.
5. Roll back controller config if change-induced.

---

## 20) Antivirus definition push bricks endpoints (false positive quarantine)

**Incident:** AV quarantines legit binaries; apps won’t start.

**Symptoms:** Mass detections, SOC noise, business apps blocked.

**Step-by-step fix:**

1. Pause policy updates centrally if possible.
2. Create allowlist/suppression with hash/path per vendor guidance.
3. Restore quarantined files safely; validate integrity/signing.
4. Redeploy corrected definitions.
5. Post-incident: QA channel for definitions before broad rollout.

---

## 21) Backup failures for 48+ hours (risk to recovery)

**Incident:** Backup jobs failing across multiple agents.

**Symptoms:** Credential errors, repository full, network timeouts.

**Step-by-step fix:**

1. Identify common failure denominator (repo space, key rotation, firewall).
2. Free space or expand backup target; repair catalog if vendor supports.
3. Re-run full/incremental; validate random restore test.
4. Track SLA breach to storage owners.
5. Add proactive alerts for repo utilization.

---

## 22) CRM (Salesforce) integration broken — sales blocked

**Incident:** Opportunity sync fails; reps cannot update pipeline reliably.

**Symptoms:** API 429 limits, bad OAuth token, endpoint 500s.

**Step-by-step fix:**

1. Check integration logs/middleware (Mulesoft/Boomi).
2. Refresh OAuth secrets; verify IP allowlists and cert pinning.
3. Reduce batch frequency if throttled; implement backoff.
4. Replay failed transactions after fix with dedupe checks.
5. Business validation on reconciled records.

---

## 23) Citrix/VDI farm login storms after image update

**Incident:** Post-golden-image update, logons hang or fail.

**Symptoms:** FSLogix profile issues, GPO scripts slow, UPM corruption.

**Step-by-step fix:**

1. Drain hosts; identify failing VDA version mismatch.
2. Check FSLogix profile share latency/permissions/quota.
3. Roll back image if widespread; validate in pilot group first next time.
4. Review GPO loopbacks and drive mappings at logon.
5. Increase capacity temporarily if CPU saturation.

---

## 24) Database blocking causing app timeouts (non-ERP but important)

**Incident:** Customer portal slow/unusable.

**Symptoms:** Long-running transactions, lock waits.

**Step-by-step fix:**

1. Capture blocking chain (who blocks who).
2. Contact app owner; approve kill only if safe.
3. Add missing index only after plan review (avoid prod experiments).
4. Scale read replica if supported.
5. Schedule maintenance to fix bad job schedule overlap.

---

## 25) Certificate expiry on reverse proxy (public site errors)

**Incident:** Browser shows cert invalid; customers impacted.

**Symptoms:** `NET::ERR_CERT_DATE_INVALID`, TLS handshake fails.

**Step-by-step fix:**

1. Install renewed cert on LB/reverse proxy; include full chain.
2. Reload services with zero downtime procedure (blue/green).
3. Validate HSTS implications before switching domains.
4. Update automation (ACME) renewals and alerting 30/14/7 days.
5. Confirm monitoring checks the full chain.

---

## 26) MFA outage (SMS gateway / push provider)

**Incident:** Users cannot complete MFA enrollment/login.

**Symptoms:** OTP delays, push not received, provider incident.

**Step-by-step fix:**

1. Check MFA provider status; validate SMS provider routes.
2. Offer temporary alternate methods only if policy permits (TOTP/hardware).
3. Adjust fraud lock thresholds if false lockouts spike.
4. Switch to backup MFA provider if architecture supports.
5. Communicate user steps clearly to reduce helpdesk load.
