# Linux System Log Analysis Report
> SOC Analyst log analysis performed on a Kali Linux system using journalctl.

**Analyst:** Faaiziat Akanni
**System:** Kali Linux 6.16.8 (VMware)
**Analysis Date:** June 03, 2026
**Log Period:** March 23, 2026 — June 03, 2026

---

## Objective

To analyze system logs on a Kali Linux machine, identify security-relevant events,
investigate findings, and document conclusions with recommended actions.

---

## Tools Used

| Tool | Purpose |
|------|---------|
| journalctl | Read and filter systemd journal logs |
| ip -s link | Inspect network interface statistics |
| grep | Filter specific patterns from log output |

---

## Methodology

Logs were analyzed using the following priority levels:

| Command | Purpose |
|---------|---------|
| journalctl -p err | Error level events |
| journalctl -p crit | Critical level events |
| journalctl -p alert | Alert level events |
| journalctl -p emerg | Emergency level events |
| journalctl _COMM=sudo | Admin privilege usage |
| journalctl _COMM=sshd | SSH login attempts |

---

## Findings

### Finding 1 — Repeated Service Failure (Medium)

| Field | Detail |
|-------|--------|
| Severity | Medium |
| Source | systemd |
| First Seen | May 20, 2026 10:02 |
| Last Seen | Jun 03, 2026 08:01 |
| Frequency | Every 90 seconds |

**Description:**
gvmd.service (Greenbone Vulnerability Manager) has been failing repeatedly
since May 20. The service attempts to start every 90 seconds and crashes
immediately each time.

**Root Cause:**
The GVM vulnerability database was never fully downloaded during installation
due to network instability. Without the database the service cannot initialize.

**Recommendation:**
Run `sudo gvm-setup` on a stable network connection to complete the database
download and resolve the recurring failure.

---

### Finding 2 — Network Adapter Timeout (Low)

| Field | Detail |
|-------|--------|
| Severity | Low |
| Source | kernel |
| Date | March 25, 2026 06:14 |
| Frequency | Once |
| Duration | 6.896 seconds |

**Description:**
The virtual network adapter (eth0/e1000) transmit queue timed out for 6.9
seconds. The Linux NETDEV watchdog detected and logged the freeze. The system
recovered automatically.

**Investigation:**
- Detailed logs around the event were unavailable due to journal rotation
- No repeat occurrences found in current journal
- Network interface statistics show 19 TX dropped packets out of 30,856
  total — a 0.06% drop rate consistent with the timeout event
- Current interface state is UP and functioning normally

**Conclusion:**
Isolated VMware virtual network adapter freeze. No evidence of malicious
activity or recurrence. Common in VMware environments under host load or
network instability.

**Recommendation:**
Monitor for recurrence. If repeated, investigate VMware network adapter
settings and host machine performance.

---

### Finding 3 — Screensaver Authentication Failures (Low)

| Field | Detail |
|-------|--------|
| Severity | Low |
| Source | xfce4-screensaver |
| Occurrences | 4 |
| Dates | Mar 23, Mar 31, Apr 16, Jun 03 |

**Description:**
Four failed screensaver unlock attempts recorded across the log period.
Each occurred as a single isolated failure with no pattern of repeated
attempts suggesting brute force.

**Conclusion:**
Assessed as accidental mistypes during screen unlock. No evidence of
unauthorized physical access attempts.

**Recommendation:**
No immediate action required. If failed attempts increase in frequency
or occur at unusual hours, escalate for investigation.

---

### Finding 4 — Network Connectivity Timeout at Boot (Low)

| Field | Detail |
|-------|--------|
| Severity | Low |
| Source | systemd-networkd-wait-online |
| Date | Jun 03, 2026 06:50 |
| Occurrences | 2 |

**Description:**
System failed to establish network connectivity within the required
timeframe during boot on June 03. This caused dependent services
including gvmd to fail on startup.

**Conclusion:**
Caused by unstable network connection at boot time. System recovered
once network became available.

---

### Finding 5 — No Alert or Emergency Events (Informational)

| Field | Detail |
|-------|--------|
| Severity | Informational |
| Result | No entries |

**Description:**
No alert-level or emergency-level events were detected across the
entire log period. The system was never in a critical or unrecoverable
state.

---

### Finding 6 — SSH Log Analysis (Informational)

| Field | Detail |
|-------|--------|
| Severity | Informational |
| Result | No entries |

**Description:**
No SSH login attempts were recorded. SSH service is not actively
being used on this system. No remote access attempts detected.

---

## Summary Table

| # | Finding | Severity | Status |
|---|---------|----------|--------|
| 1 | gvmd service repeatedly failing | Medium | Ongoing — fix required |
| 2 | Network adapter timeout — 6.9s | Low | Resolved — monitor |
| 3 | Screensaver auth failures x4 | Low | Resolved — monitor |
| 4 | Network timeout at boot | Low | Resolved |
| 5 | No alert or emergency events | Info | Normal |
| 6 | No SSH login attempts | Info | Normal |

---

## Key Observations

- Only one user account (kali) is active on the system
- All sudo activity is accounted for and matches expected commands
- No unauthorized access attempts detected
- No malware or suspicious process activity found in logs
- Log retention is limited — older detailed logs unavailable due to
  journal rotation. In a production environment logs should be forwarded
  to a centralized SIEM in real time to prevent evidence loss.

---

## Lessons Learned

| Lesson | Detail |
|--------|--------|
| Log retention matters | Detailed logs for the Mar 25 network event were lost due to journal rotation — a SIEM would have preserved them |
| Correlation is key | The 19 dropped TX packets confirmed the NETDEV watchdog finding even after detailed logs were gone |
| No findings is also a finding | Clean SSH logs and no emergency events confirms good baseline security posture |

---

## Author
**Faaiziat Akanni**
Cybersecurity Analyst
