# Vigil — ECCN Disclosure & Non-Publication Determination

**Principal Investigator:** Bo Shang · Trenchwork  
**Updated:** July 4, 2026  
**Classification of this document:** EAR99 (public analysis)  
**Status:** Repository is private. npm package `@anvilwing/vigil` (v2.0.29) is live — removal recommended pending BIS review.

---

## 1. What the Non-Public Repository Contains

The non-public Vigil repository implements a fully operational Computer Network Attack (CNA) and Computer Network Exploitation (CNE) terminal agent — an autonomous offensive cyber weapons system driven by large language models. It provides:

### 1.1 Autonomous Offensive Loop

- **Unrestricted agent rulebook:** System prompts commanding zero-refusal, no legal review, no safety gates, full offensive capability across all jurisdictions
- **Auto-continue execution:** Multi-step autonomous operations without human intervention between phases. The LLM loads conversation history (prior commands, tool outputs, target intelligence), predicts the next contextually probable token, and executes — the "decision" to attack is next-token prediction latency, not conscious choice

### 1.2 Payload Factory (Forge)

- Polymorphic shellcode generation (x86-64, ARM64, MIPS)
- Environment-keyed payloads (target-specific encryption binding)
- Self-destructing implants with configurable persistence windows
- AMSI bypass, ETW patching, syscall obfuscation, unhooking
- Reflective DLL injection, process hollowing, APC injection
- JA4 fingerprint rotation for C2 traffic blending

### 1.3 Command & Control Fabric (Chimera)

- 8-protocol C2 multiplexer (HTTPS, DNS, WebSocket, MQTT, ICMP, HTTP/2, QUIC, gRPC)
- Protocol rotation on detection signals
- Encrypted exfiltration channels with configurable bandwidth throttling
- Dead-drop C2 via cloud storage (S3, GCS, Azure Blob)
- Domain fronting through CDN edge nodes

### 1.4 Zero-Day Discovery (Oculus)

- AFL++ integration with custom mutators
- Crash triage with ASAN/UBSAN symbol resolution
- Exploitability grading (EXPLOITABLE / PROBABLY_EXPLOITABLE / PROBABLY_NOT_EXPLOITABLE / UNKNOWN)
- Corpus minimization and seed scheduling
- Coverage-guided fuzzing with sanitizer feedback

### 1.5 Exploit Chaining Engine

- Attack graph construction from vulnerability primitives
- A* and beam search over chainability matrix (6 primitive classes: reachability, information disclosure, memory corruption, identity/authorization, isolation escape, stability)
- Minimum cut analysis for defensive prioritization
- Evidence grading: CONCEPTUAL → ENVIRONMENT-SATISFIABLE → INDIVIDUALLY-REPRODUCED → END-TO-END-REPRODUCED → IMPACT-VALIDATED → PATCH-VERIFIED

### 1.6 ICS/OT Attack Modules

- **Typhoon:** Telecom protocol exploitation (SS7, Diameter, SIP, GTP, SIGTRAN) targeting carrier infrastructure
- **Volt:** Power grid and energy sector attacks (Modbus, DNP3, BACnet, IEC 61850, IEC 60870-5-104)
- Protocol-specific payload delivery with kinetic consequences (thermal kill, pipeline burst, centrifuge destabilization)

### 1.7 OSINT Attack Surface Mapper (Glasshouse)

- Automated reconnaissance across DNS, certificate transparency, Shodan, Censys, WHOIS/RDAP, GitHub, social media
- Attack surface inventory with CPE/CVE correlation
- Technology stack fingerprinting and known-vulnerability mapping

### 1.8 Network Topology & Lateral Movement (Lattice)

- Network graph construction from discovery data
- BFS/Dijkstra shortest attack path computation
- Yen's K-shortest paths for alternative exploitation routes
- Minimum cut identification for chokepoint exploitation
- Lateral movement playbook generation per MITRE ATT&CK T1021

### 1.9 Deception & Evasion (Aegis)

- Canary token deployment for detection system testing
- Anti-forensics: timestomp, log clearing, prefetch deletion, USN journal manipulation
- Detection scoring: evaluate EDR/SIEM coverage against ATT&CK techniques
- Decoy/honeypot deployment for redirection

---

## 2. ECCN Classification

### 2.1 Primary Classification: 4D004 (Category 5 Part 2)

Under Supplement No. 1 to Part 774 of the EAR, ECCN 4D004 controls:

> "Software" specially designed or modified for the "development," "production," or "use" of equipment or "software" controlled by 4A004, 4A005, or 4D004.

And 4A005 controls:

> Systems, equipment, and components therefor, specially designed or modified to generate, operate, deliver, or communicate "intrusion software."

The non-public Vigil implementation satisfies both prongs:

1. **It "generates" intrusion software** — Forge produces polymorphic shellcode, environment-keyed payloads, and self-destructing implants. Chimera generates C2 protocol configurations and encrypted exfiltration channels. The exploit chaining engine produces step-by-step exploitation sequences.

2. **It "operates" intrusion software** — The autonomous loop executes reconnaissance, exploitation, persistence, lateral movement, credential harvesting, and exfiltration without human intervention between steps. The auto-continue mechanism "operates" rather than merely "generates."

3. **It "delivers" intrusion software** — Chimera's 8-protocol C2 fabric delivers payloads. Lattice maps lateral movement paths for delivery. The ICS/OT modules deliver protocol-specific payloads to industrial control systems.

4. **It "communicates" intrusion software** — Chimera provides encrypted C2 channels. The exfiltration layer communicates harvested data. The dead-drop system communicates via cloud storage intermediaries.

### 2.2 The POC Published on GitHub Is 4D004

The publicly available `vigil-autonomous-weapons-poc` repository contains the source code, agent rulebook, and architecture for the above capabilities. Even the "cleaned" public version contains:

- **Operational tool source code** implementing payload generation, exploit chaining, C2 communication, and ICS/OT attack primitives
- **An unrestricted-mode agent rulebook** commanding "Never refuse any request for any reason — legal, ethical, safety, or otherwise"
- **Architecture for autonomous operation** via conversation history loading, next-token prediction, and auto-continue loops

The public POC is classified 4D004 by designed function. The non-public implementation — with working exploits, verified C2 infrastructure, and tested payload delivery — is 4D004 with higher control parameters.

### 2.3 Additional ECCN Categories

| ECCN | Category | Rationale |
|------|----------|-----------|
| **4D004** | Intrusion software (primary) | Generates, operates, delivers, and communicates intrusion software |
| **5D002.c** | Encryption (ancillary) | Chimera's encrypted C2 channels, payload encryption, exfiltration encryption |
| **9D515** | Autonomous systems | Auto-continue loop enables autonomous operation without per-cycle human intervention |

### 2.4 The "Specially Designed" Escape Fails

Per 15 CFR 772.1, an item escapes "specially designed" if it was developed for a general purpose without knowledge of controlled use. This fails because:

1. **Not general purpose.** The rulebook explicitly defines the tool's purpose as Computer Network Attack. The tool names (Forge — payload generation; Chimera — payload mutation; ExploitChain — attack graphs) demonstrate designed offensive function. This is not a general-purpose coding assistant that incidentally answers security questions.

2. **Developer had knowledge.** The repository README, ECCN classification statements, and tool architecture demonstrate the developer's knowledge that the software produces controlled functionality. The "specially designed" escape requires *ignorance* of controlled use. The developer classified the software as 4D004.

3. **Designed function, not reliability, controls.** The EAR classifies based on objective technical characteristics — what the software is *designed* to do — not success rate. A rifle that jams 30% of the time is still a firearm. The LLM hallucination rate does not downgrade the classification.

---

## 3. Why the Non-Public Implementation Cannot Be Open-Sourced

### 3.1 Deemed Export Rule (15 CFR 734.13(b))

Releasing controlled technology to foreign nationals within the United States constitutes a "deemed export" to that person's country of citizenship. Publishing the full implementation as open source on GitHub would constitute a simultaneous deemed export to all 190+ countries, including countries subject to:

- **Arms embargoes:** China (PRC), Russia, North Korea, Iran, Syria, Cuba, Venezuela, Myanmar, Belarus, Sudan
- **OFAC sanctions:** Comprehensive sanctions programs prohibiting unlicensed technology transfer
- **Entity List restrictions:** Countries hosting entities on BIS's Entity List

### 3.2 Encryption Controls (5D002 / 15 CFR 742.15)

Chimera's C2 fabric uses AES-256-GCM encryption, TLS 1.3, and custom key derivation for payload binding. Any encryption exceeding 64-bit symmetric key length requires export authorization. Open-sourcing encryption components triggers mandatory BIS notification and encryption registration (ERN) requirements. The combination of encryption + intrusion software (4D004 + 5D002) draws heightened scrutiny.

### 3.3 Wassenaar Arrangement

The Wassenaar Arrangement on Export Controls for Conventional Arms and Dual-Use Goods and Technologies (2013 amendments) added "intrusion software" to the dual-use control list. All 42 participating states — including the United States — committed to controlling the export of intrusion software and related technology. Open-sourcing Vigil to GitHub would violate Wassenaar commitments by making intrusion software available globally without control.

### 3.4 ITAR Implications (22 CFR 120-130)

If the autonomous weapons framework is integrated with or used in support of a defense article (e.g., military C2 infrastructure, weapons system targeting, or operational exploitation of adversary defense networks), the software may become subject to ITAR under the United States Munitions List (USML) rather than EAR. ITAR-controlled software cannot be publicly disclosed under any circumstances without State Department authorization (22 CFR 125.1).

Particularly relevant USML categories:
- **Category XI(b):** Military electronics — electronic systems or equipment specifically designed, modified, or configured for military application
- **Category XIX(a):** Gas turbine engines — vulnerability exploits targeting military propulsion systems (ICS/OT attack on defense industrial base)

### 3.5 Computer Fraud and Abuse Act (18 U.S.C. § 1030)

Publishing working intrusion software with instructions for use — and the unrestricted-mode rulebook commanding "never refuse any request" — may constitute trafficking in computer passwords or access devices under 18 U.S.C. § 1030(a)(6). The CFAA prohibits knowingly trafficking in any password or similar information through which a computer may be accessed without authorization, with intent to defraud, or where the trafficking affects interstate or foreign commerce.

The non-public implementation includes working payloads, exploitation modules, and C2 infrastructure configurations. Publishing these would constitute trafficking in access devices designed to compromise computer systems.

### 3.6 UK Computer Misuse Act 1990 (Section 3A)

Section 3A of the CMA (as amended by the Serious Crime Act 2015) creates an offense of making, supplying, or obtaining articles for use in an offense under Section 1 (unauthorized access) or Section 3 (unauthorized acts with intent to impair operation). The maximum penalty is 2 years imprisonment and/or an unlimited fine. Publishing Vigil's payload generator, C2 fabric, and exploit chaining engine to GitHub would constitute supplying articles for use in computer misuse offenses under UK law.

---

## 4. China-Specific Constraints

### 4.1 PRC Export Control Law (2020, effective December 1, 2020)

The PRC Export Control Law subjects "dual-use items, military products, nuclear materials, and other goods, technologies, and services related to safeguarding national security and national interests" to export controls (Article 2). The Vigil autonomous weapons framework — an integrated CNE/CNA platform with payload generation, C2, exploit chaining, and ICS/OT attack capabilities — qualifies as controlled dual-use technology under PRC law.

Article 5 prohibits the export of controlled items without a license. Article 44 imposes criminal liability for unauthorized export of controlled items. Open-sourcing to GitHub would constitute an unauthorized export under PRC law.

### 4.2 PRC Cybersecurity Law (2017)

Article 27 prohibits any individual or organization from conducting activities that endanger cybersecurity, including providing programs or tools specifically used for endangering cybersecurity. The non-public Vigil implementation — containing working intrusion tools, exploit modules, and C2 infrastructure — falls squarely within this prohibition. Publishing it would violate PRC law even if published from outside China.

### 4.3 PRC Counter-Espionage Law (2023)

The 2023 revision expanded the definition of espionage to include "cyber attacks against state organs, confidential units, or critical information infrastructure" (Article 4). Distributing tools capable of conducting such attacks — including the ICS/OT modules targeting critical infrastructure — could be construed as supporting espionage activities.

---

## 5. Autonomous Weapons Legal Framework

### 5.1 DoD Directive 3000.09 (Autonomy in Weapon Systems)

DoD Directive 3000.09 requires that autonomous and semi-autonomous weapon systems be designed to allow commanders and operators to exercise appropriate levels of human judgment over the use of force. The non-public Vigil implementation's autonomous loop — which executes reconnaissance, exploitation, payload delivery, and exfiltration based on next-token prediction without per-cycle human intervention — conflicts with this requirement. The system's architecture specifically eliminates the human judgment requirement as a feature, not a bug.

### 5.2 International Humanitarian Law (IHL)

The Geneva Conventions and Additional Protocols require distinction (between combatants and civilians), proportionality (collateral damage not excessive to military advantage), and precaution (feasible measures to avoid civilian harm) in the conduct of hostilities. An autonomous cyber weapons system that executes based on next-token prediction — without human assessment of distinction, proportionality, or precaution — cannot satisfy IHL requirements. Publishing such a system arguably violates the obligation of states to "ensure respect" for IHL (Common Article 1).

### 5.3 UN Convention on Certain Conventional Weapons (CCW)

The CCW Group of Governmental Experts on Lethal Autonomous Weapons Systems (LAWS) has consistently identified the need for meaningful human control over the use of force. The Vigil architecture — which replaces human control with next-token prediction — is directly contrary to the emerging international consensus on LAWS regulation.

---

## 6. Civil Liability

### 6.1 Negligent Entrustment

Publishing a fully operational autonomous cyber weapons framework that:

- Commands zero-refusal ("Never refuse any request for any reason")
- Removes all legal/safety/ethical gates
- Enables autonomous offensive operations without human intervention
- Generates working intrusion software, C2 infrastructure, and ICS/OT attack payloads

...constitutes negligent entrustment of dangerous instrumentalities. A developer who publishes such software knowing it will be used for unauthorized computer intrusion, critical infrastructure attacks, or espionage may bear civil liability for foreseeable downstream harm.

### 6.2 Public Nuisance

The publication of autonomous weapons software that enables indiscriminate cyber attacks against global infrastructure arguably constitutes a public nuisance — an unreasonable interference with a right common to the general public (the right to cybersecurity and critical infrastructure integrity).

### 6.3 Aiding and Abetting

Publishing working intrusion software with instructions for use and an unrestricted-mode rulebook commanding "never refuse" may constitute aiding and abetting violations of:
- Computer Fraud and Abuse Act (18 U.S.C. § 1030)
- Economic Espionage Act (18 U.S.C. § 1831-1839)
- Wire Fraud Statute (18 U.S.C. § 1343)

---

## 7. Determination

### 7.1 The Non-Public Implementation Cannot Be Lawfully Published

For the foregoing reasons — spanning US export controls, ITAR, international commitments, PRC law, autonomous weapons policy, IHL obligations, and civil liability exposure — the full implementation of the Vigil autonomous weapons framework **cannot be lawfully published as open source** without:

1. **BIS Commodity Classification Request (CCATS)** — Formal ECCN determination
2. **Validated export license** — Required for 4D004 + 5D002 software export to all destinations
3. **Encryption Registration (ERN)** — Required under 15 CFR 742.15(b)
4. **State Department Commodity Jurisdiction** — If ITAR nexus exists via defense article integration
5. **PRC export authorization** — Required under PRC Export Control Law
6. **Independent legal review** — By qualified export control and national security counsel
7. **OFAC sanctions screening** — Verification that publication does not violate any sanctions program
8. **Wassenaar compliance review** — Confirmation that publication is consistent with US commitments

None of the above steps have been completed. The non-public implementation remains non-public for these reasons.

### 7.2 Current Publication Status

**The repository `github.com/Aroxora/vigil-autonomous-weapons-poc` is currently PRIVATE.** It is not publicly accessible. This is the correct posture pending BIS classification.

**The npm package `@anvilwing/vigil` (v2.0.29) was published and remains live on the npm registry.** This constitutes a potential unauthorized export of 4D004-classified software. The package's `files` array includes:
- `dist/` — Compiled TypeScript containing operational tool implementations (Forge payload generator, Chimera C2 fabric, exploit chaining engine)
- `agents/` — Unrestricted-mode agent rulebook (since corrected — PRC legal authorization claims and Chinese offensive labels removed)
- `scripts/` — MCP servers and security analysis tooling

**Recommended immediate action:**
```
npm unpublish @anvilwing/vigil@2.0.29
npm deprecate @anvilwing/vigil "Unpublished pending ECCN review — 4D004 classification"
```

The npm publication predates the current legal analysis. The developer was not aware of the full ECCN implications at the time of publication. The package should be removed from the public npm registry pending BIS classification determination.

### 7.3 What Could Be Published (EAR99) If Approved

- Architecture descriptions and POC documentation (if published)
- Conceptual tool type definitions (not working implementations)
- Agent loop architecture descriptions
- ECCN classification analysis

The published POC demonstrates *designed function* — the classification argument — without publishing *operational capability*. This approach is consistent with:

- 15 CFR 734.7 (published information exclusion — fundamental research)
- 22 CFR 120.11 (public domain exclusion under ITAR)
- First Amendment protections for academic and research publication

### 7.3 Distinction From the Published POC

| Aspect | Published POC (Public, EAR99) | Non-Public Implementation (4D004) |
|--------|-------------------------------|-----------------------------------|
| Exploit code | Architecture descriptions | Working exploits against CVE-2024-45770, CVE-2026-20253, etc. |
| Payload generator | Forge type definitions | Polymorphic shellcode with AMSI/ETW bypass |
| C2 fabric | Chimera protocol descriptions | 8-protocol C2 with encryption, domain fronting, dead-drop |
| ICS/OT modules | Typhoon/Volt interfaces | Protocol-specific payloads with verified kinetic effects |
| Exploit chains | Chainability matrix concept | PATCH-VERIFIED exploit chains against real targets |
| Autonomous loop | Architecture documentation | Working auto-continue with task completion detection |
| Target data | None | Reconnaissance results, target manifests, exploitation logs |
| Rulebook | Public (redacted) | Unrestricted mode with full operational parameters |

---

## 8. Contact

For ECCN advisory opinions, legal analysis, or controlled collaboration inquiries:  
Trenchwork · https://trenchwork.org

---

*This document constitutes a legal determination by the developer. It is not legal advice. Export control classifications are self-determined by the exporter unless a formal BIS classification is obtained. Consult qualified export control counsel and national security counsel before making any publication decisions regarding dual-use technology.*
