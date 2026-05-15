# P3 — Medium incidents (12)

Typical **P3** traits: limited group, partial impact, or workaround exists; moderate business disruption.

---

## 27) Single department VLAN mis-DHCP scope

**Incident:** One floor gets wrong subnet; can’t reach printers/internal apps.

**Symptoms:** Wrong default gateway, DNS suffix missing.

**Step-by-step fix:**

1. Identify DHCP scope option changes; compare to standard.
2. Fix relay/helper addresses on router/L3 switch if mispointed.
3. Renew leases (`ipconfig /renew`) or bounce port.
4. Validate printer reservations and static routes.
5. Document VLAN-to-scope mapping update.

---

## 28) Laptop BitLocker recovery after firmware update

**Incident:** User prompted for recovery key after update.

**Symptoms:** BitLocker recovery screen, TPM PCR changes.

**Step-by-step fix:**

1. Retrieve key from MBAM/Intune/AD where escrowed.
2. Boot; suspend BitLocker temporarily before future firmware updates per policy.
3. Update TPM firmware if vendor advisory.
4. Re-enable protection; confirm auto-unlock.
5. Educate user on docking/encryption policies.

---

## 29) Outlook stuck “Processing” / search broken

**Incident:** Outlook hangs for a subset of users.

**Symptoms:** Corrupted OST, broken index.

**Step-by-step fix:**

1. Repair Office / reset search index.
2. Create new mail profile; rebuild OST if allowed.
3. Disable problematic add-ins.
4. Verify Windows Search service health.
5. If cloud: check focused inbox/rules not hiding mail.

---

## 30) Mobile device not receiving email (Intune compliance)

**Incident:** Phone quarantined; mail stops.

**Symptoms:** Noncompliant device state, missing patch.

**Step-by-step fix:**

1. In Intune/MDM, read compliance failure reason.
2. Remediate: OS update, encryption, PIN, jailbreak indicators.
3. Retire/re-enroll if profile corrupt.
4. Validate conditional access policies didn’t change.
5. Confirm user understands privacy/scope of MDM.

---

## 31) Shared mailbox access removed after AD cleanup

**Incident:** Team can’t access shared mailbox.

**Symptoms:** Auto-mapping fails, permissions missing.

**Step-by-step fix:**

1. Verify mailbox permissions vs security groups.
2. Re-add **FullAccess** with automapping as needed.
3. Remove stale delegates; fix corrupted OST by removing/re-adding account.
4. Audit group membership changes in AD.
5. Update access request process documentation.

---

## 32) Software package fails via SCCM/Intune for one app

**Incident:** App deployment error code on many machines but not all.

**Symptoms:** Dependency missing, architecture mismatch.

**Step-by-step fix:**

1. Collect logs (`IntuneManagementExtension.log`, `AppEnforce.log`).
2. Validate detection method and install command.
3. Test on clean VM; adjust prerequisites (.NET, VC++).
4. Redeploy in rings; monitor failure rate.
5. Create KB article for common error codes.

---

## 33) VPN works but split DNS fails for internal hostnames

**Incident:** Users can tunnel but internal URLs don’t resolve.

**Symptoms:** Split tunnel DNS suffix not applied.

**Step-by-step fix:**

1. Verify VPN client DNS settings and domain suffix search list.
2. Check internal DNS conditional forwarders for split zones.
3. Flush DNS cache; reset VPN adapter.
4. Update VPN profile package.
5. Validate with `nslookup` against internal resolver.

---

## 34) Teams “presence unknown” for everyone in tenant subset

**Incident:** Presence stuck; chat works.

**Symptoms:** Skype for Business coexistence remnants, policy issues.

**Step-by-step fix:**

1. Confirm Teams upgrade mode settings.
2. Clear Teams cache; sign out/in.
3. Check Exchange EWS/autodiscover impact on presence if hybrid.
4. Review firewall exclusions for presence endpoints.
5. Escalate to Microsoft if service incident correlates.

---

## 35) Local admin rights request misclassified as incident

**Incident:** User needs software install urgently (policy normally change).

**Symptoms:** Installer blocked by AppLocker/UAC.

**Step-by-step fix:**

1. Convert to **service request** if not a failure; follow least privilege.
2. Use approved elevation tool (LAPS/PME) or repackage app.
3. If true break-fix: deploy vendor MSI via MDM.
4. Document exception approval.
5. Close with correct category for metrics accuracy.

---

## 36) Printer stuck “Offline” for a team (spooler client-side)

**Incident:** Printer shows offline despite server OK.

**Symptoms:** SNMP status wrong, WSD port issues.

**Step-by-step fix:**

1. Remove/re-add printer; use TCP/IP port not WSD if unstable.
2. Update driver; clear local print jobs.
3. Verify subnet/VLAN access to printer.
4. Replace failing printer NIC if hardware.
5. Add monitoring for device uptime.

---

## 37) OneDrive sync conflicts after rename of shared folder

**Incident:** Files duplicated/conflicted for project team.

**Symptoms:** “Conflict” copies, sync errors (e.g. 0x8007016A).

**Step-by-step fix:**

1. Pause sync; inspect conflict copies.
2. Establish “source of truth” folder naming convention.
3. Merge changes carefully; delete duplicates after validation.
4. Resync libraries; reset OneDrive if needed (backup first).
5. Train users on coauthoring vs zip sharing.

---

## 38) LDAPS bind failures after cert rotation on domain controllers

**Incident:** Apps using LDAPS fail authentication.

**Symptoms:** TLS handshake errors, untrusted cert.

**Step-by-step fix:**

1. Validate DC LDAPS cert SAN includes FQDN expected by apps.
2. Distribute intermediate certs to app trust stores if required.
3. Update app config to match new issuer.
4. Test with `ldp.exe` / `openssl s_client` from app subnet.
5. Improve cert lifecycle automation and monitoring.
