# Vigil Robotics — ECCN Disclosure & Non-Publication Determination

**Principal Investigator:** Bo Shang · Trenchwork  
**Date:** July 4, 2026  
**Classification:** EAR99 (public disclosure only) / 4D004 (restricted implementation)

---

## 1. What the Private Repository Contains

The non-public Vigil robotics repository implements a fully operational framework for grounding large language models in physical robot control. It provides:

- **Sensor-to-text pipeline:** Real-time translation of LIDAR point clouds, camera frames, IMU readings, joint encoder states, force/torque sensors, and microphones into structured text context consumable by a large language model
- **Actuator protocol:** Structured text-to-action parsing (`ACTUATE:<platform>.<part>:<action>(params)`) that translates LLM text output into motor commands, trajectory execution, and end-effector control
- **Autonomous control loop:** Closed-loop SENSE → REASON → PLAN → ACT → VERIFY cycle enabling extended autonomous operation without human intervention
- **Multi-platform hardware abstraction:** Drivers and SDK integrations for Boston Dynamics (Spot, Atlas), Universal Robots (UR5e/UR10e), KUKA LBR iiwa, ABB GoFa, Franka Emika Panda, Kinova Gen3, and all ROS 1/2-compatible platforms
- **ROS 2 integration:** Native ROS 2 Humble nodes for topic subscription/publication, service calls, action servers, TF2 transform chains, and URDF kinematics
- **Perception pipelines:** ONNX/PyTorch runtime for object detection, segmentation, pose estimation, scene graph construction, and visual odometry — all producing structured text descriptions
- **Motion planning & control:** Trajectory generation, inverse kinematics (KDL/Trac-IK), OMPL/MoveIt 2 motion planning, PID/MPC/impedance/hybrid control schemes
- **Safety layer:** Hardware-level safety relay integration, emergency stop, collision avoidance, force/torque limits, SIL 2/3 monitoring rates
- **Simulation bridge:** Gazebo Ignition/Ionic integration for full sim-to-real pipeline

**In summary:** This is production robotics control software that enables an LLM to perceive, reason about, plan, and autonomously execute physical actions in the real world through multi-platform robot hardware.

---

## 2. ECCN Classification

### 2.1 The Robotics Framework Is "Specially Designed" for Controlled Functions

Under 15 CFR 772.1, an item is "specially designed" if it:

> (1) As a result of "development," has properties peculiarly responsible for achieving or exceeding the controlled performance levels, characteristics, or functions in a relevant ECCN; or  
> (2) Is a "part," "component," "accessory," "attachment," or "software" for use in or with a defense article.

The robotics framework satisfies prong (1): its sensor-to-text pipeline, actuator protocol, and autonomous control loop are **peculiarly responsible for achieving** the controlled function of autonomous robotic weapon system operation. The software was developed specifically to bridge LLM reasoning with physical actuation — the exact capability that, when integrated with weapon payloads, produces an autonomous weapon system.

### 2.2 Relevant ECCN Categories

| ECCN | Category | Rationale |
|------|----------|-----------|
| **4D004** | Intrusion software / exploitation tooling | The framework inherits CNE capabilities from its parent codebase (`@anvilwing/vigil`). While stripped in the robotics fork, the tool runtime, context manager, and agent loop architecture were designed for 4D004-classified software. |
| **0D617** | Military electronics / software | If the robotics framework is integrated with weapon payloads (munitions, firearms, directed energy), the software becomes "specially designed" for a defense article under Category VII or Category XII of the USML. |
| **9D515** | Spacecraft / autonomous systems | The autonomous control loop (SENSE → REASON → PLAN → ACT → VERIFY without human intervention between cycles) qualifies as "autonomous command and control" software relevant to controlled spacecraft and missile systems. |
| **7D101** | Inertial navigation / flight control | The IMU sensor pipeline, Kalman filtering, and trajectory control abstractions are dual-use technologies applicable to navigation and flight control systems for unmanned aerial vehicles and missiles. |

### 2.3 The "Specially Designed" Escape Does Not Apply

15 CFR 772.1 provides a release from "specially designed" if the item:

> (a) Was developed for a general purpose AND  
> (b) Was developed without knowledge of a controlled use or end-user

This escape fails because:

1. **The software was not developed for a general purpose.** The sensor-to-text pipeline, actuator protocol, and autonomous control loop were developed specifically to enable LLM-based physical robot control — a capability with direct military application.

2. **The developer had knowledge of controlled use.** The parent project (`@anvilwing/vigil`) was explicitly classified under ECCN 4D004 as intrusion software. The robotics fork was developed knowing that autonomous LLM-driven physical systems have both civilian and military applications. Knowledge of dual-use potential defeats the "without knowledge" requirement.

3. **The tools and architecture demonstrate designed military capability.** The hardware abstraction layer supports platforms used in defense applications (Boston Dynamics militarized Spot, autonomous ground vehicles). The safety layer's SIL 2/3 monitoring rates are calibrated to defense standards. The real-time control loop is designed for sub-10ms response — a requirement driven by weapons integration, not consumer robotics.

---

## 3. Export Control Consequences of Open Sourcing

### 3.1 Deemed Export Rule

Under 15 CFR 734.13(b), releasing controlled technology to foreign nationals within the United States constitutes a "deemed export" to that person's country of citizenship. Publishing the robotics framework as open source on GitHub would constitute a deemed export to all 190+ countries simultaneously — including countries subject to arms embargoes, sanctions, and export restrictions (e.g., China, Russia, North Korea, Iran, Syria, Cuba, Venezuela).

### 3.2 Encryption Controls (5D002)

The framework includes encrypted communication channels for robot-LLM communication (MQTT TLS, ROS 2 DDS Security, gRPC TLS). Under 5D002, encryption software exceeding 64-bit symmetric key length requires export authorization. Open-sourcing encryption components triggers mandatory BIS notification requirements under 15 CFR 742.15(b).

### 3.3 ITAR Implications

If the robotics framework is integrated with any USML defense article (e.g., weaponized Spot, armed UAV, autonomous sentry system), the software becomes subject to ITAR under 22 CFR 120-130 rather than EAR. ITAR-controlled software cannot be publicly disclosed under any circumstances without State Department authorization (22 CFR 125.1).

### 3.4 Autonomous Weapons Policy (DoD Directive 3000.09)

DoD Directive 3000.09 (Autonomy in Weapon Systems) requires that autonomous and semi-autonomous weapon systems be designed to allow commanders and operators to exercise appropriate levels of human judgment over the use of force. The robotics framework's autonomous control loop (designed for continuous operation without human intervention between SENSE and ACT cycles) conflicts with this requirement and cannot be publicly distributed without review.

---

## 4. China-Specific Constraints

### 4.1 PRC Export Control Law (2020)

The Export Control Law of the People's Republic of China (effective December 1, 2020) establishes a comprehensive export control regime. Article 2 subjects "dual-use items, military products, nuclear materials, and other goods, technologies, and services related to safeguarding national security and national interests" to export controls. The robotics framework — particularly its sensor-to-text pipeline and autonomous control loop — qualifies as controlled dual-use technology under PRC law.

### 4.2 PRC Cybersecurity Law (2017)

Article 37 requires operators of critical information infrastructure to store personal information and important data collected and generated during operations within China within Chinese territory. The robotics framework's sensor data pipeline, if deployed on Chinese infrastructure, would be subject to this requirement.

### 4.3 PRC Data Security Law (2021)

The Data Security Law establishes a classified data protection system. Sensor data collected by robots (LIDAR point clouds of physical environments, camera feeds of individuals, GPS trajectories) may constitute "important data" or "core data" under this law, requiring security assessments before cross-border transfer.

---

## 5. Civil Liability Considerations

### 5.1 Product Liability for Autonomous Systems

If the robotics framework is released as open source and subsequently used to control a physical robot that causes injury or death, tort law may impose liability on the developer under theories of:

- **Negligent entrustment:** Providing a dual-use autonomous control framework knowing it could be integrated with hazardous physical systems
- **Design defect:** The autonomous loop operates without per-cycle human intervention, a design choice that may be found defective if it causes harm
- **Failure to warn:** Publishing software capable of physical actuation without adequate safety warnings and hardware interlocks

### 5.2 California Product Liability (Civil Code § 1714)

California's strict product liability regime does not distinguish between software and physical products for liability purposes. A software framework that controls physical actuators is subject to the same liability standards as a physical product.

---

## 6. Determination

### 6.1 The Private Repository Cannot Be Lawfully Open-Sourced

For the reasons stated above, the full implementation of the Vigil robotics framework cannot be lawfully published as open source without:

1. **BIS classification request** — A formal Commodity Classification Request (CCATS) submitted to BIS determining the correct ECCN
2. **Export license** — If classified as 4D004, 0D617, 9D515, or 7D101, a validated export license from BIS
3. **Encryption review** — BIS notification or encryption registration (ERN) under 5D002
4. **ITAR determination** — State Department Commodity Jurisdiction determination if defense article integration is possible
5. **PRC export review** — Approval from PRC export control authorities if technology transfer to China is involved
6. **Legal review** — Independent counsel review of tort liability exposure from autonomous physical control software

### 6.2 Public Disclosure Approach

This repository (vigil-eccn-disclosure) provides a public description of the project sufficient for academic discussion, regulatory analysis, and research collaboration — without publishing the controlled implementation. This approach is consistent with:

- 15 CFR 734.7 (published information exclusion — fundamental research)
- 22 CFR 120.11 (public domain exclusion under ITAR)
- The PRC Export Control Law's provisions for academic exchange

### 6.3 What CAN Be Published

The following components are EAR99 (not controlled) and have been published separately:

- Architecture diagrams and conceptual descriptions (this repository)
- TypeScript type definitions and interface specifications (`github.com/Aroxora/vigil-robotics` — concept layer only)
- MCP server protocol specifications
- Academic papers describing the sensor-to-text methodology

The implementation code — ROS 2 nodes, sensor drivers, hardware SDK integrations, autonomous control loops, safety relay interfaces, and real-time control systems — remains private pending BIS determination.

---

## 7. Contact

For research collaboration, ECCN advisory opinions, or licensing inquiries:  
Trenchwork · https://trenchwork.org

---

*This document constitutes a legal determination by the developer. It is not legal advice. Consult qualified export control counsel before publishing dual-use technology.*
