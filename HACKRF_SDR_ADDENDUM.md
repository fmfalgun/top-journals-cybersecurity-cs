# Addendum: Best Venues for HackRF / SDR-Based Security Research

*Follow-up to [JOURNALS_REPORT.md](JOURNALS_REPORT.md). Compiled 2026-07-01 via live web search. HackRF/SDR-security work (signal replay/injection, RF protocol reverse-engineering, GPS/GNSS spoofing, keyless-entry/RFID attacks, jamming, IMSI-catching) doesn't map to any single one of the original 12 topics — it cuts across Hacking/Vulnerability, Networks, and Cyber Security. This note narrows the original report down to what actually fits, plus new venues turned up by this pass.*

---

## Recap: best fits already in the main report

| Journal | Publisher | Why it fits |
|---|---|---|
| **Journal of Cyber Security Technology** | Taylor & Francis | Most practitioner-oriented — explicit pentesting/exploitation scope |
| **Computers & Security** | Elsevier | Highest-impact generalist venue publishing wireless/RF attack-surface research |
| **IEEE Trans. on Information Forensics and Security (TIFS)** | IEEE | Best fit if the angle is RF fingerprinting / spectrum forensics / device ID |
| **Journal of Information Security and Applications** | Elsevier | Mid-tier applied-security fit for protocol-attack papers |
| **IEEE Internet of Things Journal** | IEEE | Best fit if the target protocol is IoT (Zigbee/LoRa/BLE/RFID) |
| **Ad Hoc Networks / Journal of Network and Computer Applications** | Elsevier | Best fit if the contribution is protocol/network-layer, not just the exploit |
| **IEEE Trans. on Dependable and Secure Computing (TDSC)** | IEEE | Best fit for a formally-analyzed new attack class + proposed defense |

---

## New findings from this search pass

| Journal | Publisher | Scope | Metric | Why it's a strong fit |
|---|---|---|---|---|
| **Journal of Transportation Security** | Springer | Transportation security, incl. cybersecurity of vehicle systems | IF ~1.4–1.7 (2025) | **Direct precedent found**: published *"Vulnerability assessment of vehicle access system using software-defined radio (SDR): attacks, testing, comparative analysis and future countermeasures"* — this is a HackRF-style key-fob/RFID replay paper, in-scope by example, not just by description |
| **IET Radar, Sonar & Navigation** | Wiley (IET) | Radar, sonar, radiolocation, navigation, surveillance (aerospace + terrestrial) | IF 1.97 (2024), rising ~11% YoY | **Direct precedent found**: published *"Feedback Node Aided Distributed Spoofing System for GNSS Time Synchronisation Attack"* (2025) — squarely a GPS/GNSS spoofing-via-SDR paper |
| **IEEE Trans. on Aerospace and Electronic Systems (TAES)** | IEEE | Radar, navigation, GNSS, avionics electronic systems | IF ~5.7–6.6 (2024/2025 — source variance flagged), Q1 | Publishes GNSS signal-authentication and anti-spoofing research; higher-impact alternative to IET Radar/Sonar/Navigation for GPS-spoofing-flavored HackRF work |
| **IEEE Wireless Communications** (magazine) | IEEE | Wireless communications, networking, security trends | IF 11.5 (2025), 5-yr IF 13.0, Q1 | High-impact, high-visibility option if the paper has a strong wireless-systems/standards angle rather than pure exploit detail |
| **Cybersecurity** (SpringerOpen) | Springer | Broad cybersecurity, OA | IF ~4.1 (2025) | **Direct precedent found**: published a 2025 PRISMA-based systematic review, *"Security issues in software-defined radio: a review"* — confirms this journal actively wants SDR-security content |
| **Sensors** (MDPI) | MDPI | Sensors, IoT, RF systems | Established, high-volume | Hosted a 2026 scientometric review, *"Cybersecurity in Radio Frequency Technologies: A Scientometric and Systematic Review with Implications for IoT and Wireless Applications"* — good fit for survey/review-style HackRF-adjacent work, not novel-attack papers |
| **Applied Sciences** (MDPI) | MDPI | Applied engineering/CS | Established | Published *"Uncovering the Security Landscape of Maritime Software-Defined Radios: A Threat Modeling Perspective"* (2026) — shows MDPI's applied-engineering journals accept SDR threat-modeling papers |

---

## Cross-cutting notes

1. **Two journals above were confirmed by literal precedent, not just scope-matching** — *Journal of Transportation Security* (Springer) for vehicle/key-fob SDR attacks, and *IET Radar, Sonar & Navigation* (Wiley/IET) for GNSS-spoofing-via-SDR. If your HackRF work is GPS spoofing or keyless-entry/RFID replay specifically, these are now the strongest, evidence-backed picks — stronger than anything in the original 12-topic report, which didn't surface either title.
2. **The conference-over-journal pattern holds here too.** One more data point: *"The Impact of Radio Frequency (RF) Attacks on Security and Privacy: A Comprehensive Review"* was published via **ACM conference proceedings** (ICNISS), not an ACM journal — reinforcing that novel RF-attack research still skews toward conference publication (USENIX WOOT, ACM WiSec, DEF CON) over journals.
3. **Domain-specific routing rule of thumb:**
   - GPS/GNSS spoofing or jamming → *IET Radar, Sonar & Navigation* or *IEEE TAES*
   - Vehicle/keyless-entry/RFID replay → *Journal of Transportation Security*
   - IoT protocol attacks (Zigbee/LoRa/BLE) → *IEEE Internet of Things Journal* or *Sensors* (MDPI)
   - General novel exploit/pentest technique → *Journal of Cyber Security Technology* or *Computers & Security*
   - Broad SDR-security survey/review → *Cybersecurity* (SpringerOpen) or *Sensors* (MDPI)
4. **Metric caveat, consistent with the main report:** IEEE TAES shows the same cross-aggregator IF disagreement pattern already flagged elsewhere (5.7 vs 6.60 depending on source/methodology) — verify directly against Clarivate JCR before citing.

Sources consulted: [Security issues in software-defined radio: a review (Springer)](https://link.springer.com/article/10.1186/s42400-025-00433-x), [Vulnerability assessment of vehicle access system using SDR (Journal of Transportation Security)](https://link.springer.com/article/10.1007/s12198-026-00336-z), [Uncovering the Security Landscape of Maritime SDRs (MDPI Applied Sciences)](https://www.mdpi.com/2076-3417/16/2/813), [Cybersecurity in Radio Frequency Technologies: Scientometric Review (MDPI Sensors)](https://www.mdpi.com/1424-8220/26/2/747), [IEEE Wireless Communications Impact Factor](https://www.journalmetrics.org/journal/ieee-wireless-communications), [IET Radar, Sonar and Navigation Impact Factor (BioxBio)](https://www.bioxbio.com/journal/IET-RADAR-SONAR-NAV), [Feedback Node Aided Distributed Spoofing System for GNSS (IET Radar, Sonar & Navigation)](https://ietresearch.onlinelibrary.wiley.com/doi/abs/10.1049/rsn2.70088?af=R), [IEEE Transactions on Aerospace and Electronic Systems Impact Factor (BioxBio)](https://www.bioxbio.com/journal/IEEE-T-AERO-ELEC-SYS), [Journal of Transportation Security Impact Factor (Resurchify)](https://www.resurchify.com/impact/details/17400154833), [The Impact of Radio Frequency (RF) Attacks on Security and Privacy (ACM DL)](https://dl.acm.org/doi/10.1145/3607720.3607771)
