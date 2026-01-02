2nd Draft:

Presentation Structure
Total Slides: 16 Date: January 2, 2026 Analyst: Cyber Risk Intelligence (G-SIB Focus)

Part 1: Strategic Horizon (2025 Retrospective & 2026 Outlook)
Slide 1: 2025 Year in Review – The "Extortion Economy"
Global Threat Volume: Global ransomware incidents surged by 50% year-over-year in 2025.

The Strategic Shift:

Encryption vs. Extortion: As backups improved, attackers pivoted. "Extortion-only" attacks (data theft without encryption) tripled to 12% of all incidents.

Payment Rates: Victim payment rates dropped to historic lows (~30-36%), forcing attackers to increase volume to maintain revenue.

Financial Sector Impact:

65% of financial organizations reported being hit by ransomware in 2025 (up from 64% in 2023).

Root Cause: 44% of financial sector breaches were attributed to "unknown security gaps" or unpatched vulnerabilities.

Slide 2: 2025 Top Tier Incidents (Retrospective)
The "Mega Leak": In mid-2025, researchers discovered a dataset of 16 billion stolen credentials, fueling a massive wave of credential stuffing attacks against banking portals throughout Q3 and Q4.

The Record Heist: North Korea’s Lazarus Group stole $1.5 billion from the Bybit exchange (Feb 2025), utilizing the "TraderTraitor" malware campaign. This set a record for a single crypto-heist.

Supply Chain Shock: The Marquis Software Solutions breach (impact confirmed Dec 2025) affected over 700 financial institutions, highlighting the critical fragility of fintech vendors.

Slide 3: 2026 Strategic Horizon – Regulatory Tsunami
DORA Enforcement (Jan 17, 2026):

Oversight Launch: As of this month, the EU oversight framework for Critical Third-Party Providers (CTPPs) officially begins.

Penalty Risk: Non-compliance now carries fines of up to 2% of global turnover for banks and €1 million personal liability for senior managers.

SWIFT CSP v2026:

Mandatory Control 2.4: "Back Office Data Flow Security" moves from advisory to mandatory. Banks must secure the bridge between the secure SWIFT zone and back-office ledgers to prevent fraud.

NIS2: Full transposition across all EU member states is expected to drive higher compliance demands on our corporate clients in energy and transport sectors.

Slide 4: 2026 Strategic Horizon – The "Agentic" Threat
Agentic AI Emergence:

Shift: Attackers are moving from "generative" AI (writing phishing emails) to "Agentic" AI—autonomous agents capable of planning and executing multi-stage attacks without human intervention.[]

Banking Adoption Risk: With 70% of banks experimenting with Agentic AI, the risk of "Shadow AI Agents" (unmanaged autonomous bots) executing unauthorized transactions is a top 2026 concern.

Wero Payment System:

H1 2026 Launch: The full e-commerce rollout of the Wero wallet in France and Germany will create a new, high-volume attack surface for real-time payment fraud.

Slide 5: 2026 Strategic Horizon – Infrastructure & Cryptography
Space & GNSS Dependence:

Risk: Financial transaction timestamping relies heavily on GNSS (Satellite) timing. ENISA’s 2025 Space Threat Landscape warns that jamming or spoofing could halt trading and ATM synchronization.[

Post-Quantum Cryptography (PQC):

Deadline: By end of 2026, all EU Member States must define PQC migration roadmaps.

Threat: "Harvest Now, Decrypt Later" remains the primary driver. We must begin inventorying cryptographic assets this year to meet the 5-10 year migration timeline.

Part 2: Monthly Trends New (December 2025)
Slide 6: Notable Incidents Observed (Dec 2025)
La Poste / La Banque Postale (France) – Dec 22:

Event: Massive DDoS attack disrupted online banking, mobile apps, and parcel services days before Christmas.[]

Impact: Online payments required SMS fallback; digital identity services offline. No data exfiltration confirmed, but significant service denial.

Ukraine Power Grid – Dec 26-30:

Event: Coordinated Russian missile and cyber strikes on electrical substations in Kyiv and Novgorod regions.

Significance: Marks the 10-year anniversary of the 2015 "Sandworm" grid hack, demonstrating persistent capability.

Slide 7: Highlighted Incident – Marquis Software Solutions
Date: Breach confirmed late 2025; massive filings/notifications in December 2025.

Target: Marquis Software Solutions (Marketing/Compliance provider for 700+ banks).

Impact: Data of 788,000+ customers exposed, including Social Security Numbers and financial account details.

Relevance: This is a classic "Island Hopping" supply chain attack. The attackers exploited a SonicWall vulnerability to bypass the perimeter.

Attribution: Suspected link to Akira ransomware group.

Slide 8: Financial Incidents & Fraud
Lazarus Group (Bybit Update):

In December, the FBI released a comprehensive PSA confirming Lazarus Group's responsibility for the $1.5B Bybit theft earlier in the year.

New Tactic: Use of "TraderTraitor" malware to target DeFi employees.

Wero "Refund" Scams:

Following the Wero PoC in Germany (Dec 2025), phishing campaigns have spiked targeting early adopters.

Modus Operandi: Fraudsters pose as Wero support claiming a "duplicate payment" needs to be refunded, abusing the instant settlement feature.

Slide 9: Threat Actor-Related Trends
Akira (Ransomware):

Most active group in Dec 2025 targeting the financial sector.

Tactic: Weaponizing unpatched VPNs (Cisco/Ivanti) for initial access.

GhostFrame & Spiderman (Phishing Kits):

New sophisticated kits detected in December specifically targeting European banks (including French G-SIBs).

Capabilities: Real-time MFA bypass and "pixel-perfect" replication of banking portals.

NoName057(16) & CARR (Hacktivists):

Claimed responsibility for the La Poste DDoS, citing French geopolitical alignment as justification.

Slide 10: External Threat Landscape – Key Trends
Zero-Day Chaining:

Cisco & SonicWall: December saw active exploitation of CVE-2025-20393 (Cisco Secure Email) and CVE-2025-40602 (SonicWall SMA).

Trend: Attackers are "chaining" medium-severity flaws to achieve root access on edge devices, bypassing EDR solutions.

Credential Stuffing:

Continued fallout from the mid-year "16 Billion" leak. Automated login attempts against banking APIs rose by 20% in December.[]

Slide 11: Overview of Geopolitical Events with Cyber Impact
France (Interior Ministry Breach):

Event: On Dec 11-12, hackers breached email servers of the French Interior Ministry, accessing "sensitive files."[

Connection: This occurred one week prior to the La Poste attack, suggesting a coordinated campaign against French state and quasi-state infrastructure.

Russia/Ukraine:

Winter offensive combines kinetic strikes on energy infrastructure with wiper malware attacks (re-emergence of "Sandworm" tactics).

Slide 12: Insights on Ransomware
Sector Focus:

Manufacturing remains the #1 target globally, but Financial Services is a close second (65% hit rate).

Payment Dynamics:

Refusal to Pay: 64% of victims now refuse to pay ransoms (up from 50% in 2023).

Attacker Pivot: This is driving the shift to data extortion (leaking data) rather than encryption, as seen in the Marquis incident.

Slide 13: Fraud and Dark Web Insights
Insider Recruitment:

Dark web forums in December showed a spike in ads recruiting "bank insiders."

Offer: $3,000 - $15,000 for valid VPN credentials or RDP access.

Target: Telecom and Banking employees with privileged access.

Deepfake Fraud:

Stat: Fraud attempts using deepfakes grew by 21% YoY.

Trend: "CEO Fraud 2.0" (audio deepfakes) is now being sold as-a-service on underground forums.

Slide 14: Threat Landscape – Emerging Threats
"Shadow" Agentic AI:

Employees using unapproved AI agents for coding/productivity is creating a new shadow IT vector. Data leaks via these agents were detected in late Dec.

Satellite Jamming:

Increased reports of GNSS interference in Eastern Europe are bleeding into commercial aviation and financial timing systems in the EU.[

Slide 15: Digital Currency Outlook
ECB Digital Euro:

Update: Dec 2025 speeches emphasized the Digital Euro as a sovereignty requirement to counter non-EU payment rails (Visa/Mastercard).[]

Crypto Regulation:

Bybit Fallout: The $1.5B theft is pushing regulators to enforce stricter KYC on "DeFi Bridges" and mixers, which Lazarus uses to launder funds.

Slide 16: Summary of Actionable Intelligence
Immediate: Patch Cisco Secure Email and SonicWall SMA immediately (Zero-Day active).

Short Term: Initiate threat hunting for Akira TTPs (VPN exploitation) and review Marquis Software exposure.

Strategic: Prepare Wero fraud detection models for H1 2026 launch and mobilize the DORA CTPP compliance team for the Jan 2026 deadline.