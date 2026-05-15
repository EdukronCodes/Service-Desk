# P4 — Low incidents (12)

Typical **P4** traits: single user or small cosmetic issue; minor inconvenience; fix when convenient within SLA.

---

## 39) New hire monitor resolution “looks blurry”

**Incident:** Laptop scaled to non-native resolution.

**Symptoms:** Fuzzy text, wrong scaling %.

**Step-by-step fix:**

1. Set recommended resolution; set scaling to 100/125/150 as appropriate.
2. Update GPU driver; verify docking firmware.
3. Check cable quality (cheap adapters).
4. Confirm dual-monitor arrangement (extend vs mirror).
5. Document standard dock + cable kit.

---

## 40) Keyboard language keeps switching to wrong layout

**Incident:** User gets unexpected characters.

**Symptoms:** ENG/FR toggle hotkey conflicts.

**Step-by-step fix:**

1. Remove unused input methods; set default language.
2. Disable Alt+Shift hotkeys if accidental.
3. Check remote desktop language bar settings.
4. Reset IME settings if applicable.
5. Provide short user guide.

---

## 41) Distribution list moderation messages stuck

**Incident:** Moderator not receiving approval emails.

**Symptoms:** Messages pending moderation.

**Step-by-step fix:**

1. Verify moderator addresses in Exchange group settings.
2. Check junk/quarantine for moderator.
3. Review transport rules accidentally blocking.
4. Release messages after fix.
5. Add secondary moderator.

---

## 42) Desktop shortcut missing after profile reset

**Incident:** User claims “icons disappeared.”

**Symptoms:** New profile created, redirected folders OK.

**Step-by-step fix:**

1. Confirm correct username profile loaded.
2. Restore shortcuts via baseline GPO or self-service portal.
3. Re-pin taskbar items per SOE.
4. Educate on OneDrive/Desktop redirection if enabled.
5. Close as user education + quick restore.

---

## 43) Headset mic low in Teams only

**Incident:** Mic works in Windows test but low in Teams.

**Symptoms:** Wrong input device selected, firmware bug.

**Step-by-step fix:**

1. Teams device settings choose correct mic; disable “automatic”.
2. Update headset firmware; try USB vs Bluetooth mode.
3. Disable exclusive mode in Windows sound settings.
4. Reinstall Teams audio device drivers.
5. Provide known-good headset model guidance.

---

## 44) Calendar invites show wrong time zone for traveler

**Incident:** Meetings appear shifted.

**Symptoms:** Outlook TZ not updated after travel.

**Step-by-step fix:**

1. Set Windows time zone correctly; enable automatic TZ.
2. Recreate Outlook appointment viewing settings; verify OWA matches.
3. Check “show second time zone” feature for clarity.
4. Validate Exchange mailbox regional settings.
5. Short KB on travel best practices.

---

## 45) Slow laptop after storage nearly full

**Incident:** Performance degraded.

**Symptoms:** Less than ~10 GB free, paging heavy.

**Step-by-step fix:**

1. Run cleanup; remove large downloads; empty recycle bin.
2. Move data to OneDrive/Share with files-on-demand.
3. Uninstall unused apps; clear Teams/Outlook caches if safe.
4. Consider SSD health check if old hardware.
5. Policy reminder for minimum free space.

---

## 46) External guest cannot access SharePoint link

**Incident:** Guest access blocked.

**Symptoms:** “Need admin approval,” expired link, wrong account.

**Step-by-step fix:**

1. Validate sharing link type (org-only vs anyone).
2. Ensure guest is in correct Entra ID tenant context (home vs guest).
3. Resend invitation; check conditional access for guests.
4. Verify site external sharing settings.
5. Document guest onboarding steps for requestors.

---

## 47) PDF default app changed after update

**Incident:** PDFs open in wrong browser/app.

**Step-by-step fix:**

1. Settings → default apps → set preferred PDF handler.
2. Use “open with” reset for file type.
3. If GPO enforced, route to desktop team for policy alignment.
4. Confirm Adobe/Edge versions compatible.
5. Close as cosmetic/low impact.

---

## 48) Screen saver locks too quickly

**Incident:** User annoyed by frequent lock.

**Symptoms:** Compliance policy enforced.

**Step-by-step fix:**

1. Confirm if security policy mandates timeout.
2. If adjustable within policy, set to max allowed.
3. Educate on privacy/security rationale.
4. If exception needed, follow risk acceptance process (not typical incident).
5. Close or convert to request depending on governance.

---

## 49) Desk phone label wrong / display name outdated

**Incident:** Phone shows old name after legal name change.

**Step-by-step fix:**

1. Update HR source of truth; sync to AD attributes.
2. Re-provision phone/CUCM display if applicable.
3. Validate Teams phone if dual mode.
4. Confirm directory sync completed.
5. Low priority closure.

---

## 50) Non-critical internal wiki slow page loads

**Incident:** Confluence/SharePoint wiki page slow for some pages only.

**Symptoms:** Heavy embedded images/macros, plugin issue.

**Step-by-step fix:**

1. Reproduce in browser devtools (network waterfall).
2. Clear cache; try incognito to rule out extensions.
3. Optimize page content; archive huge attachments.
4. Check app server CPU/db pool if widespread.
5. Route to owner team if platform tuning needed.
