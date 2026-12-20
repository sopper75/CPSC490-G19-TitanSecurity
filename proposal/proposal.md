# Project Proposal — Radar over WiFi

**Department of Computer Science**

**CPSC 490 Undergraduate Seminar in Computer Science — Proposal for Capstone Project**

**Group G19 — Titan Security** · Sponsor: RTX-2  
Authors: Do, Jonathan (23jdo5), Cao, Delvin (sopper75), Headley, Zachary (Zwach), Le, Alex (dappurs), Sisavath, Chase (Badtzi)  
Repository: https://github.com/sopper75/CPSC490-G19-TitanSecurity  
Semester: Fall 2026  
Original proposal date: October 4, 2026  
Draft revision date: Nov 29, 2026

**Draft status:** Sections 0–2 combine the team's supplied project description with revised wording and proposed objectives. Section 4 now includes the planned Wi-Fi CSI data-flow diagrams and associated design-document references. Sections 3 and 5–7, along with the remaining environment and architecture details in Section 4, still require team completion. The team must review the draft, resolve **TO CONFIRM** fields, add actual issue links, and verify references before submission.

## 0. Abstract

The detection of small drones presents a technical challenge that extends beyond identifying movement within an environment. A reliable sensing system must distinguish drone activity from human movement, environmental changes, and wireless interference while providing measurable and reproducible results. As an alternative approach to specialized sensing equipment, Titan Security proposes Radar over WiFi, an experimental system that investigates the feasibility of using accessible Wi-Fi hardware for small-drone detection, localization, and movement estimation.

The proposed system utilizes Channel State Information (CSI), which describes characteristics of a wireless communication channel between a transmitter and receiver. Physical objects and movement within an environment can influence the propagation of wireless signals, producing measurable variations that may contain information about surrounding activity. By collecting and analyzing these measurements, the project seeks to determine whether distinguishable patterns associated with drone activity can be identified.

The proposed architecture integrates wireless measurement acquisition, data recording, validation, feature extraction, classification, and performance evaluation. Multiple compatible Wi-Fi receivers will collect CSI measurements, which will be processed and analyzed using labeled experimental datasets. The system will be evaluated using independent recordings to assess detection accuracy, false positives, missed detections, effective detection range, and the feasibility of position and movement estimation.

During CPSC 490, Titan Security establishes the research, design, and preliminary experimental foundation for implementation in CPSC 491. Preliminary indoor experiments conducted in November utilized four receivers and a movable metal reflector to investigate wireless measurement behavior under controlled conditions. These experiments provide an initial foundation for developing the acquisition and analysis pipeline before conducting dedicated drone trials.

The expected outcome is a reproducible experimental prototype and a quantitative assessment of its sensing capabilities and limitations. The project will additionally examine equipment cost, portability, and setup complexity relative to selected conventional radar systems. Through this investigation, Titan Security aims to establish whether accessible Wi-Fi infrastructure represents a technically viable and practically useful approach to small-drone sensing under defined experimental conditions.

## 1. Introduction

Small-drone detection is a sensing problem that requires the identification and interpretation of physical activity within a monitored environment. A detection system must determine whether an observed change corresponds to an actual target rather than unrelated movement, environmental variation, or interference. Beyond detecting the presence of a drone, more advanced sensing capabilities may provide information about its position and movement.

Although conventional radar represents an established approach to object detection, the practical suitability of a sensing system depends on more than its detection capabilities. Equipment requirements, deployment complexity, portability, operating conditions, and overall cost are also important considerations when evaluating a system for a particular application.

Titan Security proposes Radar over WiFi to investigate whether accessible wireless communication hardware can serve as the foundation of an alternative experimental sensing platform. Rather than assuming that Wi-Fi can replace conventional radar, the project examines whether wireless-channel measurements contain sufficient information to support meaningful drone detection and whether such an approach offers practical advantages within a controlled environment.

The central research question is:

**Can Channel State Information obtained from accessible Wi-Fi hardware be used to reliably distinguish small-drone activity from other environmental conditions while supporting a practical and reproducible sensing system?**

Addressing this question requires an understanding of wireless signal behavior, measurement acquisition, data interpretation, experimental design, and system evaluation.

**Wireless Communication as a Sensing Mechanism**

Wi-Fi is primarily designed to facilitate wireless communication between electronic devices. During communication, a transmitter sends electromagnetic signals that propagate through the surrounding environment before reaching a receiver. These signals may travel directly between devices or follow additional propagation paths created by reflections from walls, objects, and other surfaces.

This phenomenon is known as multipath propagation. Because the characteristics of these propagation paths depend on the surrounding environment, changes in the environment can influence the signal received by a wireless device.

For example, a person walking through a room or an object moving between wireless devices may alter the combination of signals reaching a receiver. Although the primary purpose of these signals is communication, their measurable characteristics may also provide information about physical changes within the environment.

A useful analogy is the propagation of sound within a room. A listener receives both direct sound and reflections from surrounding surfaces. Moving an object within the room may change the resulting sound observed by the listener. Similarly, changes within a wireless environment can influence the characteristics of received radio signals.

Radar over WiFi investigates whether these variations can be systematically measured and interpreted for drone-related sensing applications.

**Channel State Information**

Channel State Information, commonly referred to as CSI, describes characteristics of the wireless communication channel between a transmitter and receiver. Depending on the hardware and measurement platform, CSI can provide information associated with different frequency components and transmitter–receiver antenna combinations.

These measurements may include magnitude and phase information, allowing researchers to examine wireless-channel behavior at a more detailed level than basic network connectivity or overall signal-strength measurements.

The Linux 802.11n CSI Tool developed by Halperin and colleagues demonstrates how compatible wireless hardware can expose channel measurements for research and experimental analysis [1].

However, ordinary Wi-Fi connectivity does not guarantee access to CSI. Measurement availability depends on the hardware, firmware, drivers, and software configuration of the receiving device. Establishing a compatible and reproducible acquisition platform is therefore a fundamental requirement of the proposed system.

For Radar over WiFi, CSI serves as the primary source of experimental data. Multiple receivers will collect wireless-channel measurements that can be recorded, processed, and compared across different environmental conditions.

**Transforming Wireless Measurements into Meaningful Information**

Although CSI provides information about the wireless channel, it does not directly identify the objects responsible for observed changes. A recording contains numerical measurements rather than explicit descriptions of physical activity.

Consequently, the proposed system must establish a relationship between observed wireless behavior and independently documented experimental conditions.

The initial analysis process will organize recorded measurements into suitable time intervals and extract numerical features describing their behavior. Potential features include summaries of amplitude variation and changes in measurement characteristics over time.

Feature extraction provides a structured representation of the recorded data, allowing experimental conditions to be compared without requiring every individual measurement to be examined manually.

Following the acquisition of sufficient labeled recordings, the project will investigate classification methods capable of identifying patterns associated with drone presence and non-drone activity.

Experimental labels will describe the actual conditions under which measurements were collected. These conditions may include:

- An empty or stationary environment.
- Human movement within the test area.
- Drone activity within the test area.
- Wireless interference.
- Other documented environmental changes.

The classifier will use labeled recordings during development to investigate whether meaningful differences exist between these conditions. Its performance will subsequently be evaluated using independent recordings excluded from model development.

Maintaining this separation is essential for determining whether the classifier learns characteristics associated with the intended target rather than characteristics unique to a particular recording session or equipment arrangement.

**Challenges Associated with Drone Detection**

The primary technical challenge of Radar over WiFi is target discrimination.

Wireless measurements may respond to numerous environmental changes, including human movement, object displacement, interference, and changes in equipment configuration. An observed variation in CSI is therefore insufficient, by itself, to establish the presence of a drone.

The proposed system must determine whether drone-related measurements exhibit characteristics that can be distinguished from relevant non-drone conditions.

To investigate this problem, the experimental methodology will incorporate controlled comparisons between target activity, background conditions, human movement, and interference. These comparisons will provide a basis for evaluating the reliability of the proposed detection methods and identifying conditions that contribute to incorrect predictions.

The project also distinguishes between three related sensing capabilities:

| Capability          | Research Question                                                        |
| ------------------- | ------------------------------------------------------------------------ |
| Detection           | Is a drone present within the monitored environment?                     |
| Localization        | Where is the drone relative to a defined reference or coordinate system? |
| Movement estimation | How does the drone's position or movement change over time?              |

Drone detection represents the initial classification task. Localization and movement estimation extend the investigation by examining whether measurements collected from multiple receivers can support additional spatial information.

Each capability requires an appropriate evaluation methodology. Detection predictions can be compared with documented target presence, while localization and movement estimates require suitable reference positions or trajectories.

The effectiveness of each capability will therefore be assessed independently rather than assuming that successful drone detection automatically establishes accurate localization.

**Motivation and Practical Significance**

Small-drone detection matters when an operator needs to recognize an aircraft approaching an area where its presence could disrupt normal activities. The difficulty includes separating a small target from surrounding activity. A UK government research challenge identifies small size, low operating altitude, and background clutter as obstacles to detecting and identifying small unmanned aircraft. These characteristics motivate investigation of sensing methods that can provide useful evidence under clearly defined conditions. [6]

Existing approaches use different sources of information. A camera observes appearance, a microphone records sound, and radar examines radio reflections. Another approach monitors radio transmissions associated with the drone. A detector's usefulness depends partly on whether the information it needs is available. Titan Security focuses on whether a drone's effect on a separate Wi-Fi measurement link can provide useful evidence of its presence.

This research direction has a direct precedent. The study _WiFi CSI Based Energy-Efficient Drone Detection_ investigates CSI variations associated with drone motion and considers interference, sampling rate, and energy consumption together. It establishes that CSI-based drone detection is an existing research area and that acquisition settings are part of the detection problem. [9]

Titan Security's motivation is to investigate this direction using the team's accessible receiver platform and a documented experimental workflow. The proposed configuration allows the team to study acquisition, processing, and classification together. Preserving recordings and experimental context will allow the team to investigate how changes in equipment arrangement or processing affect its conclusions.

Practical value will be assessed across the complete system. Equipment cost includes the router, receivers, antennas, computers, tripods, and cables. Portability includes what must be transported and arranged, while setup effort includes configuration and checks before recording. These measurements will help establish whether the configuration is practical for repeated experiments.

The proposed contribution is a reproducible implementation and evaluation of the selected arrangement. The study will identify which conditions produce useful predictions, which conditions cause errors, and what resources are needed to operate the system. This creates an engineering basis for deciding whether further development is justified, while keeping operational deployment outside the scope of the initial prototype.

**Overview of the Proposed System**

Radar over WiFi is organized as an experimental sensing pipeline that connects wireless measurement acquisition with data interpretation and performance evaluation.

The proposed workflow consists of the following stages:

1. **Measurement acquisition:** Compatible Wi-Fi receivers collect CSI measurements generated through wireless communication.

2. **Data recording:** Recording computers preserve raw measurements alongside information identifying the equipment, experimental conditions, and recording sessions.

3. **Data validation:** Recorded measurements are examined for structural consistency, completeness, and suitability for subsequent analysis.

4. **Feature extraction:** Raw measurements are processed into numerical representations that describe relevant wireless-channel behavior.

5. **Classification and estimation:** Analytical and machine-learning methods investigate drone presence, localization, and movement estimation.

6. **Performance evaluation:** Independent experimental recordings are used to assess prediction performance, detection errors, effective range, and system limitations.

This modular structure separates measurement collection from interpretation, allowing individual components to be developed, tested, and improved independently.

It also supports reproducibility by ensuring that experimental results can be associated with documented configurations, recording conditions, and processing procedures.

**Preliminary Investigation and Project Scope**

The development of Radar over WiFi is divided between CPSC 490 and CPSC 491.

CPSC 490 focuses on research, system design, experimental preparation, and preliminary investigations. These activities establish the technical and methodological foundation required for subsequent prototype development.

During November, Titan Security conducted preliminary indoor experiments using four Seeed Studio XIAO ESP32-S3 receivers, a Wi-Fi router, recording computers, and a movable metal reflector.

The experiments investigated wireless measurement behavior under several conditions, including environmental stillness, human movement, reflector movement, and simultaneous human and reflector movement. Live monitoring and preliminary offline analysis were used to examine variations in the recorded measurements.

The reflector served as a surrogate target for investigating the measurement acquisition and analysis process. These experiments provided practical experience with the equipment and initial opportunities to examine wireless-channel behavior under controlled conditions.

Dedicated drone recordings will be required to investigate the intended detection, localization, and range objectives.

CPSC 491 will build upon this foundation through further implementation, labeled data collection, classifier development, and experimental evaluation.

The project is initially limited to controlled experimental environments. Its conclusions will describe the performance of the selected hardware, software, and sensing configuration under the conditions evaluated. Operational deployment and performance in untested environments remain outside the established scope of the initial prototype.

### 1.1 Related Work

Radar over WiFi builds upon existing research in wireless-channel measurement, wireless sensing, machine learning, and CSI-based application development.

Previous research demonstrates that wireless communication signals can contain information beyond their intended communication purpose. However, obtaining wireless measurements, interpreting environmental activity, and establishing reliable target-specific detection represent separate technical challenges.

The following research and development platforms provide foundations for the proposed system while informing its acquisition methods, analytical approach, and experimental requirements.

**Drone Detection Through Physical Radio Signatures**

Nguyen and colleagues developed Matthan, a system that examines physical motion signatures in a drone's own radio communication. Their implementation used a USRP B200 mini software-defined radio and a directional antenna. Experiments covered seven drone models and included comparisons with wireless devices carried by a person or moving vehicle. [7]

Matthan combined evidence associated with body shifting and vibration. In one evaluation using 600 ten-second segments at 50 meters, the authors reported 93.9% accuracy, 92.2% precision, and 95.6% recall when all six forms of evidence were included. These results describe that experimental configuration. [7]

The lesson for Titan Security is to test target-related features against realistic alternatives. However, Matthan receives the drone's transmissions, whereas the proposed system measures a separate Wi-Fi link. Its hardware and reported distances cannot be adopted as expected results for the ESP32-S3 arrangement.

Source: [Matthan](https://people.cs.umass.edu/~phuc/papers/Drone_MobiSys_2017.pdf)

**Drone Detection Through Wi-Fi Traffic Analysis**

Bi, Xu, and Yang proposed a three-stage UAV-detection framework based on Wi-Fi traffic analysis and machine learning. Their method uses information from captured traffic, including packet-header fields, lengths, and timing, rather than interpreting environmental CSI disturbances. [8]

The reported results illustrate why evaluation conditions matter. Table 2 gives a detection probability of 0.9993 and a false-alarm ratio of zero in Scenario 1. In Scenario 4, detection probability remains 0.9941, but the false-alarm ratio rises to 0.1792 and the F-score falls to 0.8992. High detection probability therefore does not fully describe the detector's behavior. [8]

For Titan Security, this supports reporting missed detections and false detections separately. It also clarifies the proposed scope: packet behavior and channel sensing are different sources of evidence. A traffic-analysis result does not establish recognition of a drone from its effect on the team's sensing link.

Source: [Low-cost UAV detection via WiFi traffic analysis and machine learning](https://doi.org/10.1038/s41598-023-47453-6)

**Drone Detection Using Wi-Fi CSI**

_WiFi CSI Based Energy-Efficient Drone Detection_, published in GLOBECOM 2025, directly investigates CSI-based drone detection. The authors propose reinforcement learning to select transmission channel, CSI sampling rate, and detection threshold while balancing detection performance and energy consumption. The publisher's abstract describes outdoor experiments involving two network interface cards, a Raspberry Pi, a laptop, a DJI Mavic 3, and interference, and reports improvement over a benchmark. [9]

This work motivates documenting sampling settings and testing interference rather than treating acquisition as a fixed preliminary step. Titan Security uses different receivers and has not adopted the study's reinforcement-learning method. Its performance must therefore be measured independently. No numerical result from this paper is used here because the inspected publisher abstract does not supply one.

Source: [WiFi CSI Based Energy-Efficient Drone Detection](https://doi.org/10.1109/GLOBECOM59602.2025.11432735)

**Wireless Channel Measurement and CSI Acquisition**

Halperin and colleagues developed the Linux 802.11n CSI Tool, which provides access to detailed wireless-channel measurements through compatible Intel 5300 wireless hardware, modified firmware, and Linux drivers [1].

The tool enables researchers to examine channel information associated with wireless communication, including magnitude and phase measurements. This provides a foundation for investigating how wireless-channel characteristics respond to different environmental conditions.

A particularly relevant contribution of this work is the establishment of a documented measurement acquisition platform. Wireless sensing depends on access to suitable measurements, and the ability to reproduce an acquisition configuration is essential for meaningful experimental comparisons.

However, the tool is designed around specific hardware and software requirements. Its acquisition procedures cannot automatically be transferred to every wireless device.

For Radar over WiFi, this research establishes several design considerations:

- The selected receiving hardware must expose suitable CSI measurements.
- Measurement formats and acquisition configurations must be documented.
- The processing pipeline must remain compatible with the characteristics of the collected data.
- Experimental results must be associated with identifiable hardware and software configurations.

While the Linux 802.11n CSI Tool provides a foundation for channel measurement, Radar over WiFi extends the investigation toward a project-specific sensing pipeline using its selected receiver platform and drone-related experimental conditions.

Source: [Linux 802.11n CSI Tool](https://dhalperi.github.io/linux-80211n-csitool/)

**Human Sensing and Pose Estimation Using Wi-Fi**

Geng's thesis [2] and the related research paper, _DensePose From WiFi_ [3], investigate the use of wireless signals to obtain information about human physical activity and body representation.

The research describes a neural-network-based approach that maps wireless phase and amplitude information to representations of human body surfaces.

This approach demonstrates an important distinction between conventional environmental-change detection and more advanced wireless sensing. Rather than simply determining whether a wireless signal has changed, the research investigates whether measurable wireless characteristics can be associated with structured physical information.

This concept is particularly relevant to Radar over WiFi because the proposed system similarly seeks to interpret wireless measurements using known experimental conditions.

The research supports the investigation of several methodological principles, including:

- Processing wireless measurements into representations suitable for analysis.
- Associating wireless measurements with known physical conditions.
- Developing models that learn relationships between measurements and intended outputs.
- Evaluating predictions against independently established reference information.

However, human-pose estimation and drone detection involve different physical targets, experimental conditions, and prediction objectives.

Radar over WiFi adopts a narrower initial classification problem by investigating whether drone presence can be distinguished from specified non-drone conditions. Additional spatial capabilities will be investigated through separate localization and movement-estimation objectives.

The relevance of DensePose From WiFi lies primarily in its demonstration of learned interpretation of wireless measurements rather than direct validation of drone sensing.

Source: [DensePose From WiFi](https://arxiv.org/abs/2301.00250)

**Beamforming Feedback and Identity Inference**

BFId investigates whether information contained within wireless beamforming feedback can support identity inference [4].

Beamforming feedback provides wireless devices with information associated with channel characteristics. The research examines whether such information can reveal characteristics related to individuals within a wireless environment.

This work contributes to the broader understanding that wireless communication information may contain patterns associated with physical entities and environmental conditions.

Its relevance to Radar over WiFi is the investigation of target-specific inference. Both research directions examine whether wireless measurements contain distinguishable information that can be associated with an intended target or condition.

However, BFId utilizes a different source of wireless information and addresses a different prediction task. Its methods and reported performance therefore cannot be directly applied to CSI-based drone detection.

The research also highlights an important consideration for wireless sensing: measurements collected for environmental analysis may contain information associated with human activity.

Radar over WiFi will address this consideration by documenting the purpose of human-movement experiments and limiting collection to information necessary for evaluating the proposed sensing capabilities.

Source: [BFId Publication Record](https://publikationen.bibliothek.kit.edu/1000185756)

**Embedded CSI Acquisition Using ESP-CSI**

Espressif's ESP-CSI project provides software, examples, and development resources for implementing CSI-based applications on supported ESP hardware [10].

The project is particularly relevant to Radar over WiFi because its preliminary experimental configuration utilizes ESP32-S3-based receiving devices.

ESP-CSI provides a practical development foundation for investigating measurement acquisition using compatible embedded wireless hardware. It also supports the project's broader objective of constructing a configurable experimental platform from accessible components.

Unlike research primarily concerned with demonstrating sensing or classification performance, ESP-CSI contributes to the implementation infrastructure required to obtain and process wireless measurements.

Radar over WiFi builds upon this type of development foundation by incorporating project-specific requirements for:

- Receiver identification and configuration.
- Raw measurement preservation.
- Experimental session documentation.
- Data validation and preprocessing.
- Labeled dataset development.
- Drone-related classification and evaluation.

The resulting acquisition implementation must be documented with sufficient detail to reproduce the selected hardware configuration, software version, measurement format, and recording procedure.

Source: [Espressif ESP-CSI](https://github.com/espressif/esp-csi)

**Comparative Analysis of Existing Approaches**

The reviewed work contributes different forms of evidence. An acquisition tool makes measurements available, a sensing model interprets them, and a drone-detection experiment tests a particular target and configuration. The source of the signal is especially important: observing a drone's transmissions differs from observing its effect on a separate sensing link.

The comparison below separates these contributions so that reported results are not treated as interchangeable.

| Existing Approach                  | Evidence or Contribution                        | Strength                                     | Limitation for Titan Security             | Design Implication                              |
| ---------------------------------- | ----------------------------------------------- | -------------------------------------------- | ----------------------------------------- | ----------------------------------------------- |
| Matthan [7]                        | Physical signatures in drone transmissions      | Tests other moving wireless devices          | Different signal source and SDR hardware  | Include realistic non-drone comparisons         |
| Wi-Fi traffic analysis [8]         | Packet and traffic information                  | Evaluates multiple operating scenarios       | Different evidence from environmental CSI | Report errors by experimental condition         |
| Energy-efficient CSI detection [9] | Adaptive CSI acquisition and detection          | Directly considers drones and interference   | Different receivers and processing method | Document acquisition settings                   |
| Linux 802.11n CSI Tool [1]         | Access to channel measurements                  | Documented acquisition platform              | Hardware-specific                         | Verify compatibility and data format            |
| Human-pose research [2], [3]       | Learned interpretation of wireless measurements | Investigates structured physical information | Human targets and outputs differ          | Establish reference information for each output |
| BFId [4]                           | Identity inference from wireless feedback       | Examines information beyond communication    | Different measurement source and task     | Document human-recording purposes               |
| Espressif ESP-CSI [10]             | Embedded acquisition resources                  | Practical implementation foundation          | Does not validate this team's detector    | Record exact firmware and configuration         |

**Research Position and Proposed Contribution**

The reviewed literature establishes that radio-based drone detection, including CSI-based detection, already exists. Titan Security therefore positions the project as an experimental implementation and evaluation of its selected configuration. The contribution will be evidence about the complete arrangement, including its measurements, processing, errors, and practical demands.

The planned primary classifier has two outputs: drone and non-drone, consistent with Objective 2.2. Empty background and human movement are experimental conditions used to evaluate those outputs. Interference can occur with either target state and should be recorded as an additional experimental factor when applicable. This distinction allows the team to investigate performance when several influences occur together.

Three questions organize the investigation. First, can the receiver arrangement produce sufficiently consistent and documented measurements for repeatable analysis? Second, can the selected features distinguish drone activity in recordings excluded from model development? Third, how do errors and practical demands change across the tested conditions?

The team will preserve raw recordings, labels, session identifiers, and processing settings so that results can be traced to their inputs. Evaluation will separate recordings used for development from those reserved for assessment. Position and movement estimates will be assessed using their own reference information.

This approach connects the literature to concrete experimental responsibilities. The project will establish which methods work for its arrangement, identify conditions that cause failures, and document the resources needed to reproduce the results. Those findings will provide an engineering basis for further development.

### 1.2 Problem Statements

The development of Radar over WiFi requires the investigation of three interconnected problems: reproducible wireless measurement acquisition, target discrimination and estimation, and system performance and practicality.

These problems establish the foundation for the project's goals, objectives, implementation approach, and evaluation methodology.

**P1. Reproducible Wireless Measurement Acquisition**

The reliability of a wireless sensing system depends on its ability to obtain consistent, identifiable, and usable measurements.

CSI acquisition is influenced by hardware compatibility, software configuration, receiver placement, environmental conditions, and recording procedures. Without a documented and reproducible acquisition process, observed differences between experimental recordings may result from inconsistencies in the measurement environment rather than the intended target activity.

Radar over WiFi requires an acquisition and validation pipeline capable of preserving raw wireless measurements alongside sufficient information about their experimental context.

The problem includes receiver configuration, measurement formats, timestamps, recording integrity, session documentation, and data-quality assessment.

Addressing this problem requires establishing repeatable acquisition procedures that allow team members to reproduce experimental configurations, identify unsuitable recordings, and provide reliable inputs for subsequent analysis.

**Central problem:** How can accessible Wi-Fi hardware be configured to consistently acquire and preserve usable CSI measurements for controlled drone-sensing experiments?

**P2. Drone Discrimination, Localization, and Movement Estimation**

Wireless-channel measurements may be influenced by numerous physical and environmental conditions. Human movement, interference, object displacement, and drone activity can all contribute to changes in the recorded wireless signal.

The central analytical challenge is determining whether these measurements contain sufficiently distinguishable patterns to identify drone activity accurately.

Radar over WiFi must investigate methods for transforming recorded CSI measurements into meaningful features and developing classification approaches capable of distinguishing drone-related activity from specified non-drone conditions.

Beyond detection, the project will investigate whether measurements obtained from multiple receivers can support estimates of drone position and movement.

These additional capabilities require appropriate reference information, experimental labels, and independent evaluation procedures.

Addressing this problem requires developing and assessing analytical methods using controlled experimental recordings while identifying conditions that contribute to incorrect or unreliable predictions.

**Central problem:** Can recorded CSI measurements support reliable drone discrimination and provide meaningful information about drone position and movement?

**P3. System Performance and Practicality**

The successful implementation of a sensing prototype does not, by itself, establish that the resulting system is effective or practically useful.

The detection accuracy, false-positive rate, missed-detection rate, effective range, equipment cost, portability, and setup complexity of the proposed Wi-Fi sensing configuration must be systematically evaluated.

Radar over WiFi requires an evaluation methodology that measures performance under documented experimental conditions and identifies limitations affecting its operation.

The project will additionally investigate the practical characteristics of the complete system relative to selected conventional radar systems. These comparisons must consider differences in equipment requirements, intended applications, operating environments, and documented capabilities.

Addressing this problem requires quantitative performance measurements, controlled distance experiments, equipment documentation, setup assessments, and appropriately sourced comparisons.

**Central problem:** Under what experimental conditions does the proposed Wi-Fi sensing system provide useful performance, and what technical or practical limitations affect its viability?

**Relationship Between Problems, Goals, and Objectives**

The identified problems directly inform the project's goals and objectives. Each problem establishes a research requirement that must be addressed through implementation activities and measurable evidence.

| Problem Statement                                               | Associated Goals and Objectives | Required Evidence                                                                                                                             |
| --------------------------------------------------------------- | ------------------------------- | --------------------------------------------------------------------------------------------------------------------------------------------- |
| P1. Reproducible Wireless Measurement Acquisition               | Goal 1; Objectives 1.1–1.2      | Documented acquisition procedures, identifiable recordings, repeatable configurations, and data-quality reports                               |
| P2. Drone Discrimination, Localization, and Movement Estimation | Goal 2; Objectives 2.1–2.3      | Labeled experimental datasets, independent classification results, reference position and movement information, and prediction-error analysis |
| P3. System Performance and Practicality                         | Goal 3; Objectives 3.1–3.3      | Detection performance measurements, distance-based experiments, equipment inventory, setup assessments, and documented radar comparisons      |

The three problems establish a progressive research framework. Reproducible measurements provide the foundation for reliable data interpretation, while successful implementation enables systematic evaluation of system capabilities and limitations.

Together, these problem statements define the technical direction of Radar over WiFi and establish the basis for the goals, objectives, system architecture, and experimental methodology presented in the following sections.

## 2. Goals and Objectives

### Goal 1: Build a Wi-Fi CSI sensing platform

**[[epic:#2]](https://github.com/sopper75/CPSC490-G19-TitanSecurity/issues/2).**

**Objective 1.1: Set up a Wi-Fi transmitter and receiver pair and demonstrate CSI frame capture.**  
Document the equipment and configuration needed to reproduce the setup, and verify that the receiver captures CSI frames during a test recording. **[[story:#8]](https://github.com/sopper75/CPSC490-G19-TitanSecurity/issues/8).**

**Objective 1.2: Save CSI measurements to timestamped files and verify their data quality.**  
Implement a recording process and check the saved measurements for missing or malformed records and timestamp consistency. Document the checks and their results. **[[story:#13]](https://github.com/sopper75/CPSC490-G19-TitanSecurity/issues/13).**

### Goal 2: Detect drones and estimate their position and movement using Wi-Fi CSI

**[[epic:#3]](https://github.com/sopper75/CPSC490-G19-TitanSecurity/issues/3).**

**Objective 2.1: Collect labeled CSI datasets for drone activity, empty background, human movement, and interference conditions.**  
Record the condition and equipment arrangement for each recording. Document the amount of data collected for each condition and separate training and evaluation recordings. **[[story:#14]](https://github.com/sopper75/CPSC490-G19-TitanSecurity/issues/14).**

**Objective 2.2: Train and evaluate a classifier that distinguishes drone presence from non-drone conditions.**  
Use the labeled datasets to develop the classifier and evaluate it on recordings excluded from training. Report its predictions for drone activity, empty background, human movement, and interference conditions. **[[story:#15]](https://github.com/sopper75/CPSC490-G19-TitanSecurity/issues/15).**

**Objective 2.3: Implement and evaluate estimates of drone position and movement in a controlled test area.**  
Compare the estimates with recorded reference positions and movements. Report position error and how consistently the system identifies movement, including conditions where estimation fails. **[[story:#7]](https://github.com/sopper75/CPSC490-G19-TitanSecurity/issues/7).**

### Goal 3: Evaluate detection performance and practical trade-offs against conventional radar

**[[epic:#4]](https://github.com/sopper75/CPSC490-G19-TitanSecurity/issues/4).**

**Objective 3.1: Measure drone-detection accuracy, missed detections, and false detections on held-out test recordings.**  
Report the evaluation results and define how each metric is calculated. Present results separately for the tested conditions so that the effects of human movement and interference are visible. **[[story:#6]](https://github.com/sopper75/CPSC490-G19-TitanSecurity/issues/6).**

**Objective 3.2: Measure drone-detection performance at multiple distances to determine the effective detection range.**  
Define the distance reference, test arrangement, and criterion for successful detection before conducting the evaluation. Repeat trials at each tested distance and report the farthest tested distance that meets the criterion under those conditions. **[[story:#16]](https://github.com/sopper75/CPSC490-G19-TitanSecurity/issues/16).**

**Objective 3.3: Compare prototype cost, portability, and setup effort with selected conventional radar systems using documented evidence.**  
Record the prototype's equipment cost, physical size, weight, and setup time. Compare these measurements with available published information for the selected radar systems, identifying unavailable data and differences in capabilities or testing conditions. **[[story:#17]](https://github.com/sopper75/CPSC490-G19-TitanSecurity/issues/17).**

The proposed radar comparison is literature-based rather than a commitment to obtain radar equipment. The team must confirm this scope. Performance thresholds, trial counts, and test distances will be specified before final evaluation. Surrogate targets, if used during development, will be identified separately and will not be presented as evidence of actual drone detection.

### Goal 4: Maintain clear team organization and documentation [[epic: #55]](https://github.com/sopper75/CPSC490-G19-TitanSecurity/issues/55)

**Objective 4.1: Define and document team roles and leadership designation.**  
Record each team member's role and the designated team leader in the project README. **[[story:#56]](https://github.com/sopper75/CPSC490-G19-TitanSecurity/issues/56).**

**Objective 4.2: Define different approaches considered and choosen approach.**
Define the approaches considered for achieving the stated goals, listing possible strategies and reasoning that decided between them. **[[story:#67]](https://github.com/sopper75/CPSC490-G19-TitanSecurity/issues/67).**

**Objective 4.3: Complete Sprint 2 Review.**  
Complete the Sprint 2 review in `docs/sprint-reviews/sprint-2.md`, recording progress, velocity, carry-overs, and member contributions for Sprint 2. **[[story:#69]](https://github.com/sopper75/CPSC490-G19-TitanSecurity/issues/69).**

**Objective 4.4: Release the end-of-Sprint-2 build to main.**
Merge the reviewed Sprint 2 work from develop into main through a release branch and tag it v0.2, so main holds the work submitted for the sprint. **[[story:#73]](https://github.com/sopper75/CPSC490-G19-TitanSecurity/issues/73).**

**Objective 4.5: Add documentation for project proposal for enviornment**  
Write §4 environment of the Titan Security project proposal, describing the operating and testing environment, three per-epic specification summaries and a design narrative. **[[story:#97]](https://github.com/sopper75/CPSC490-G19-TitanSecurity/issues/97).**

**Objective 4.6: Fix skeleton structures within proposal.md, replacement with content**  
Revised section 4 content, and fill out §5-§7 with content according to skeleton guidelines. **[[story:#105]](https://github.com/sopper75/CPSC490-G19-TitanSecurity/issues/105).**

**Objective 4.7: Prepare §0-§4 of proposal with revisions and updates**
Update sections 0-4 to match new guidelines. Should be able to read when converted into a docx file without the need for the diagrams, with prose explicitly describing. **[[story:#112]](https://github.com/sopper75/CPSC490-G19-TitanSecurity/issues/112).**

## 3. Proposed Approaches

Our approach consists of mounting Wifi antennas to tripods, connected to a mini microcontroller detecting CSI packets, and sending the packets received to two computers. These two computers jobs are to filter the packets for any traffic that is not needed. The computers will then send the filtered packets to a main processing computer, which then processes the CSI packets to detect for drone movement & detection.

We considered two alternatives. One was to have only computer filter the CSI packets to be sent for processing. This streamlines the process, and makes the test setup easier to configure. But this creates a single bottleneck, meaning if the packet rate increases, or all the antennas start sending traffic, could slow down the filtering or worse, shut down the pipeline if the computer is overwhelmed. Another was to use standard Wifi adapters to intercept traffic instead of the microcontrollers. These are more familar and more widely available, but usually it's signifcantly harder to capture CSI packets without specailized hardware, making it harder to configure the setup.

We chose two filtering computers feeding one processing computer, using the microcontroller modules, because this keeps each stage's workload manageable and gives us direct access to CSI. Exact implementation is described in §4.

## 4. Required Environment, Resources, and Planned Activities

### 4.1 Environment and resources

For the November indoor trial, we placed four Seeed Studio XIAO ESP32-S3 receivers with external antennas on tripods around the test area. The receivers collected Channel State Information (CSI) from Wi-Fi frames exchanged with a GL.iNet GL-MT3000 router over the 2.4 GHz band. The router provided the wireless connection, while the ESP32-S3 boards collected measurements from different positions around the testing area. Using multiple receivers allowed the team to observe changes in the wireless channel from several locations rather than relying on a single receiver.

During the November trial, we used a movable metal reflector as a substitute target to compare measurements under four conditions: stillness, a person walking, reflector movement, and a person walking while the reflector moved. Stillness provided a baseline, while the other conditions introduced different types of movement into the testing area. Comparing these conditions allowed the team to observe how individual and combined movement affected the wireless measurements. The reflector was used for initial experimentation and was not treated as evidence of actual drone detection.

Two MacBooks each recorded data from two receivers through a USB hub. Each computer saved the raw readings locally so the team could review and reanalyze the data after the trial. Keeping the original measurements allows the team to apply different processing or analysis methods later without having to repeat the experiment.

The recording computers also sent summaries over an Ethernet switch to a third MacBook, which displayed one live graph per receiver. This computer served as the monitoring station and allowed the operator to observe incoming measurements during a trial. The wired connection between the three computers was separate from the router's wireless connection. This kept monitoring traffic off the 2.4 GHz channel being measured.

We built the receiver firmware in C using ESP-IDF 6.0.3 and Espressif's ESP-CSI router example. This provided a starting point for configuring the ESP32-S3 boards and collecting CSI measurements. We first tested a single receiver on Windows 11 before moving to the four-receiver setup on macOS.

On the recording computers, Python and pyserial handled communication with the ESP32-S3 boards through their USB connections. For offline analysis, we used NumPy to calculate signal amplitude variations and Matplotlib to plot those changes over time. These tools provided an initial way to examine the collected measurements and compare the results from different testing conditions. The November graphs used these calculations directly; machine learning remains a later stage of the project. [task:#86](https://github.com/sopper75/CPSC490-G19-TitanSecurity/issues/86)

#### Testing environment

The November trial was conducted indoors under controlled conditions. The team used the four testing conditions described above to observe how different types of movement affected the collected CSI measurements. These initial tests provided a starting point for examining the wireless channel before moving on to more extensive drone-related testing.

Future testing is intended to include four conditions relevant to the drone detection requirements: drone activity, an empty background, human movement, and wireless interference. These conditions will allow the team to compare measurements collected when a drone is present against measurements from other sources of activity. Actual drone testing will be necessary before the project can make conclusions about its ability to detect drones.

The team also plans to investigate the effective detection range of the system. These tests will examine how distance affects the collected measurements and whether the system can identify activity as the target moves farther away. Receiver height, antenna orientation, spacing, and target distance will be documented so comparable trials use a consistent arrangement. Specific testing distances, trial counts, and evaluation criteria should be established before the range tests begin.

#### Environmental conditions and setup considerations

Because CSI reflects every path the signal takes from transmitter to receiver, anything that changes those paths changes the measurement. Indoors, walls, floors, furniture, and equipment create multipath reflections, so the same target can produce different readings in different rooms or at different positions within one room. These reflections can cause the signal to arrive at a receiver through several paths with different characteristics. When those paths change, the combined signal received by the ESP32-S3 boards can change as well. This makes the physical environment an important factor in collecting and interpreting CSI measurements.

The location and arrangement of objects in the testing area can also affect the measurements. For example, moving a piece of furniture or changing the position of equipment may alter the paths through which the signal travels. Even if the target and router remain in the same positions, changes to the surrounding environment could produce differences in the collected data. This is why the team records the equipment arrangement and attempts to keep the setup consistent within groups of trials that will be compared. Documenting the environment makes it easier to determine whether differences between recordings may have been caused by changes in the setup rather than the target being tested.

Human movement is another important factor. A person is a larger and more reflective target than a small drone, which makes human movement both a likely source of false detections and an explicit test condition. A person walking through the testing area can interrupt or change the signal paths between the transmitter and receivers. These changes may produce variations in CSI that overlap with measurements collected during other types of movement. Human movement must therefore be included in the evaluation rather than treated as unrelated background activity. By collecting separate human-movement recordings, the team can examine whether the system can distinguish this activity from drone-related measurements.

The 2.4 GHz band is shared with campus Wi-Fi networks, Bluetooth devices, and other equipment, whose traffic can add noise to the channel. Wireless activity from nearby devices may affect the measurements even when the target is not moving. This can make it difficult to determine whether a change in CSI came from the target or from unrelated wireless activity. The team therefore records the channel used in each session and filters out frames that did not come from the test devices. Wireless interference will also be included as a separate testing condition so the team can evaluate how outside wireless activity affects the collected data.

Antenna height, orientation, and spacing all affect signal strength, as do the distance between transmitter and receivers and whether the path between them is line-of-sight. The position and direction of each antenna can influence which signal paths reach a receiver and how strongly those paths are represented in the measurements. The spacing between receivers also matters because each receiver observes the environment from a different position. For that reason, the equipment arrangement is recorded with every session and held constant within any set of trials that will be compared. Recording the positions and orientations of the receivers will help the team reproduce the setup and understand differences between experiments.

The distance and position of the transmitter are also important setup considerations. Changing the transmitter's location can change the paths through which the signal reaches the receivers. Similarly, changing the target's starting position or movement path may affect the measurements collected during a trial. Keeping these positions consistent during comparable tests will make it easier to evaluate the effect of a specific testing condition. When a test requires changing the distance or position of a target, the new arrangement will be recorded so that the resulting measurements can be interpreted correctly.

Because two separate computers record the receivers, their clocks need to be aligned before recordings from different receivers can be combined. Each computer records its connected receivers independently, so differences between their clocks could cause measurements from the same event to appear at different times. Without consistent timestamps, it may be difficult to compare the readings from multiple receivers or determine how a signal changed as an object moved through the testing area. This is especially important for later work involving position and movement estimation. Timestamp consistency is therefore an important part of preparing recordings for combined analysis.

Outdoor sessions add wind, temperature changes, and nearby moving vehicles or vegetation as further sources of variation, and these will be noted with each recording. Wind can move vegetation and other objects within the area, while nearby vehicles and people can introduce additional movement. Changes in temperature and other environmental conditions may also cause differences between sessions. These factors may introduce changes in the wireless channel that are unrelated to the drone being tested. Recording these conditions will help the team identify possible environmental influences when comparing indoor and outdoor results.

To control for these effects, the team plans to begin each session with a recording of the empty area as its baseline. This provides a reference for the wireless environment before the other testing conditions are introduced. Comparing later recordings against the baseline may help the team identify changes associated with movement or interference. The team will also store the condition label, session identifier, equipment arrangement, and channel alongside every timestamped recording. This information provides context for the measurements and helps ensure that recordings can be traced back to the conditions under which they were collected.

Consistent documentation is especially important as the project moves from the initial indoor trial to more extensive testing. If the team collects recordings without documenting the equipment arrangement or testing conditions, it may be difficult to explain why two recordings produced different results. By keeping the session information with the raw measurements, the team can compare experiments more reliably, identify possible sources of error, and separate recordings collected under different conditions. This will also support the creation of labeled datasets for later training and evaluation.[task:#99](https://github.com/sopper75/CPSC490-G19-TitanSecurity/issues/99)

#### Why these components were chosen

Each major item in the setup was selected for a concrete reason tied to the sensing goals, not for convenience alone. The GL.iNet GL-MT3000 is used as the transmitter because it is a compact, configurable access point: the team can set network name, channel, and bandwidth and keep those settings fixed across sessions. A fixed transmitter reduces one source of session-to-session variation so changes in the recordings are more likely to reflect the test area than router reconfiguration.

The Seeed Studio XIAO ESP32-S3 boards with external antennas are used as receivers because the team can build and version firmware with ESP-IDF and work from Espressif’s CSI-oriented examples. That path is more controllable than relying on commodity USB adapters, which often expose only packet-level information without full per-subcarrier CSI. External antennas on tripods let the team set height and orientation and record those choices with each session.

Two recording MacBooks, each handling two receivers through a USB hub, spread capture load so four streams do not contend for a single host’s USB and disk bandwidth. Local saves on those machines preserve raw data for reanalysis. The Ethernet switch and third MacBook support live graphs without turning the display machine into a single point of failure for storage. The router stays on the wireless side of the experiment; the switch stays on the wired monitoring side, which keeps the sensing link separate from the operator’s monitoring network.

A movable metal reflector was used in the November trial as a surrogate target. It lets the team exercise placement, labeling, and offline plots before dedicated drone flights.

### 4.2 How data moves through the system

The Titan Security prototype is a pipeline. A signal enters at one end, is turned into stored and checked measurements in the middle, and leaves as datasets and quality reports that the drone-detection stage can consume. Each stage has a separate responsibility, beginning with the transmission of Wi-Fi signals and ending with the preparation of measurements for later analysis. The purpose of separating these stages is to make the system easier to understand, test, and maintain. It also allows the team to identify where a problem occurs if measurements are missing, incomplete, or inconsistent.

The process begins with the router transmitting Wi-Fi signals through the test environment. The ESP32-S3 receivers collect CSI from incoming frames and send the measurements to recording computers. The computers store the raw readings and provide summaries for live monitoring. After recording, the data is intended to pass through processing and validation before being organized into datasets for the later drone-detection stage. Each stage builds on the work of the previous one. The quality of the final dataset depends on the signal being captured correctly, the measurements being recorded with the appropriate information, and the recordings being checked before they are used for further analysis.

**The signal source and the environment.** The process begins with the GL.iNet GL-MT3000 router providing the Wi-Fi connection used during testing. During the November indoor trial, the wireless communication took place over the 2.4 GHz band. As the signals travel through the testing area, they may reach the receivers directly or reflect off surrounding objects. Movement within the area can change these signal paths, which affects the CSI measurements collected by the receivers.

These changes are not necessarily caused by a drone. People walking, objects moving, equipment placement, and wireless interference can also affect the wireless channel. The project must account for these other sources of variation when evaluating whether the collected measurements can distinguish drone activity from non-drone conditions.

The environment is therefore an important part of the sensing process. The measurements do not only contain information related to the target being tested. They can also reflect changes caused by people walking, objects moving, equipment placement, and wireless interference. For example, a person walking through the area may change the signal paths even when no drone is present. Similarly, wireless traffic from another device may affect the channel independently of any physical movement. The system must account for these possible sources of change so that later analysis can distinguish drone activity from other conditions.

**Capturing the measurements.** The setup uses four Seeed Studio XIAO ESP32-S3 boards as recievers, each equipped with an external antenna and mounted on a tripod. Each board pings the router and records channel state information (CSI) from the frames it receives. CSI describes how the signal arrived at the receiver across different frequencies, which provides more detailed information than a single signal-strength number. These measurements give the project information about changes in the wireless channel that may occur when objects move through the test area.

Using four receivers allows the team to collect measurements from multiple positions around the testing area. Each receiver observes the wireless environment from its own location, so the measurements may vary depending on the receiver's position relative to the transmitter and the target. Comparing readings from multiple receivers may help the team understand how a moving object affects the signal at different locations. This multi-receiver arrangement is also important for later work involving position and movement estimation, where measurements from different locations may provide additional information about the target's movement.

The firmware is written in C with ESP-IDF, based on Espressif's ESP-CSI router example. The firmware configures the receiver boards and handles the collection of CSI measurements from incoming Wi-Fi frames. Each board streams its readings over USB to a recording computer. The USB connection provides a direct way to transfer the collected measurements from each receiver to the computer responsible for recording them.

**Recording and tagging.** The incoming measurements are saved locally on the two recording MacBooks, with each computer handling data from its assigned receivers. Keeping the raw readings allows the team to revisit the collected data and apply different processing or analysis methods as the project develops. This is useful when comparing results, testing new approaches, or investigating unexpected measurements without having to repeat the original trial.

Each recording is intended to include information about the testing condition, session identifier, equipment arrangement, and Wi-Fi channel. These details provide context for the measurements and help the team identify what was happening during each trial. For example, recordings from human movement need to be distinguished from recordings collected during drone activity or wireless interference. The labels and session information will also help organize the data into separate groups for later training and evaluation.

Because two computers record data from different receivers, their clocks must be aligned before the measurements are combined. Otherwise, readings from the same event could have different timestamps, making it difficult to compare changes across receivers. Consistent timestamps will be especially important for later position and movement estimation.

**Live monitoring.** While recording, each MacBook also sends a summary of its data over an Ethernet switch to a third MacBook. That machine displays one live graph per receiver, so the operator can see during a trial whether each receiver is working and whether measurements are being received. Having a separate monitoring computer allows the operator to observe the incoming data without having to interrupt the recording process on the other two computers.

The graphs provide a visual representation of changes in signal amplitude over time. During a testing session, the operator can observe whether the measurements are changing as expected when a person or object moves through the area. The graphs can also help identify possible problems, such as a receiver that stops providing measurements or data that appears unusually inconsistent. However, the live graphs are intended for monitoring and initial observation. They do not independently determine whether the movement being observed is caused by a drone.

The wired network is separate from the router's wireless link, so monitoring traffic never competes with the signal being measured. The Ethernet switch connects the three computers and allows the recording computers to send summaries to the monitoring computer. Keeping this communication on a wired network reduces the amount of additional wireless traffic introduced by the monitoring process. This is important because the project is measuring changes in a wireless channel, and unnecessary wireless activity could affect the same measurements being collected.

**Processing and analysis.**
After measurements are collected, the team can examine the recorded data to identify changes in the wireless channel. During the November trial, NumPy was used to calculate signal amplitude variation, and Matplotlib was used to plot those changes over time. These tools provided an initial way to examine the measurements and compare the behavior of the receivers under different testing conditions.

The amplitude calculations helped the team observe how the measurements changed during stillness, walking, reflector movement, and the combined movement condition. The plots provided a visual way to compare the readings and identify periods when the signal changed. This initial analysis was useful for examining the collected measurements, but it was not a completed drone-detection process. Changes in signal amplitude alone do not establish that a drone is present because other objects and environmental conditions can also affect the signal.

Later processing work will build on the recorded measurements and prepare them for the drone-detection stage. This may involve organizing recordings by condition, applying the project's selected processing methods, and preparing separate training and evaluation datasets. Keeping the original readings available will allow the team to compare the results of different processing approaches without losing the measurements collected during the original trials.

**Validation.** After recording, the data is intended to pass through a quality check. The check looks for missing or malformed records and for inconsistent timestamps. These checks are important because incomplete or incorrectly timed measurements could affect later analysis and make it difficult to compare recordings from different receivers. For example, missing records could leave gaps in the measurements, while inconsistent timestamps could make it difficult to determine whether readings from different receivers correspond to the same event.

The validation process is intended to identify these issues before recordings are used in later stages of the project. Data that passes becomes part of the validated dataset. A quality report describes what was found, including any records that failed a check. These reports provide the operator with information about the condition of the collected data and help identify recordings that may need additional attention.

Separating raw recordings, validated datasets, and reports means a problem found late can always be traced back to the original data. The raw recordings preserve what the receivers originally collected, the validated dataset contains measurements that pass the quality checks, and the report documents the results of the validation process. This separation also prevents recordings with known quality issues from being treated as reliable data without further review.

Validation is especially important before the data is used for training or evaluation. If a dataset contains incomplete recordings, incorrect labels, or timing problems, the results of later analysis may not accurately reflect the system's performance. The team therefore intends to keep training recordings and evaluation recordings separate and use recordings that have passed the appropriate checks. The exact validation implementation and its completed functionality should be distinguished from the planned workflow described here.

**Hand-off to detection.** The validated datasets are intended to be the input for the drone-detection stage. Keeping this hand-off separate ensures that the detection process uses recordings that have been checked and labeled rather than relying directly on unprocessed measurements. The sensing system is responsible for collecting the wireless measurements, recording the associated session information, and preparing the data for later use. The drone-detection stage is responsible for analyzing the prepared measurements and determining whether they are consistent with drone activity or non-drone conditions.

The detection stage will use the collected data to identify drone activity and distinguish it from other conditions, including empty background, human movement, and wireless interference. This distinction is important because the project must evaluate whether the system can identify drone-related changes without incorrectly identifying other sources of movement or signal variation as drones. The labeled recordings will provide the information needed to compare the detection results against the actual conditions recorded during each session.

Position and movement estimation will also be evaluated as part of the project. This work will examine whether measurements from the receivers can provide useful information about a target's position and movement within the controlled testing area. The estimated results will need to be compared against recorded reference positions and movements to evaluate their accuracy. Detection and position estimation are later stages of the project and should not be confused with the capture and recording functionality established during the initial trial.

Keeping a clear boundary between sensing and detection allows the team to evaluate the data collection process before depending on it for later analysis. If the sensing system does not collect consistent measurements or preserve the necessary session information, the detection stage may not have reliable data to work with. By treating data capture, recording, validation, and detection as separate stages, the team can identify limitations in the sensing platform and address them before using the measurements to evaluate drone detection.

**Current status.** The November indoor trial included the capture, recording, and live display stages. The trial used four Seeed Studio XIAO ESP32-S3 receivers, a GL.iNet GL-MT3000 router, two recording MacBooks, and a third MacBook for monitoring. The receivers collected CSI measurements from the wireless signals, while the recording computers received and saved the incoming readings. The monitoring computer displayed live graphs so the team could observe the measurements during testing.

Those graphs used NumPy to calculate signal amplitude variation and Matplotlib to plot it over time. The team used these calculations to examine changes in the measurements under the four initial testing conditions. This provided an initial way to study how the environment and moving objects affected the wireless channel. However, the results were limited to the equipment, indoor environment, and substitute-target conditions used during the November trial. They should not be treated as completed evidence of actual drone detection.

Automated validation and full timestamped recording across all four receivers are planned work under Objectives 1.1 and 1.2, not completed functionality. The later stages involving labeled datasets, drone detection, position estimation, and performance evaluation will build on the capture and recording process as those parts of the system are completed. The project will continue to evaluate the sensing approach under additional conditions, including actual drone activity, empty background, human movement, and wireless interference. These later tests will help establish the capabilities and limitations of the system under the conditions included in the project scope.

_Supporting issues: [#8](https://github.com/sopper75/CPSC490-G19-TitanSecurity/issues/8), [#13](https://github.com/sopper75/CPSC490-G19-TitanSecurity/issues/13), [#45](https://github.com/sopper75/CPSC490-G19-TitanSecurity/issues/45), [#47](https://github.com/sopper75/CPSC490-G19-TitanSecurity/issues/47), [#65](https://github.com/sopper75/CPSC490-G19-TitanSecurity/issues/65)._

### 4.3 Diagrams

![Level 0 CSI data flow showing the transmitter, test environment, sensing system, experiment operator, and drone detection pipeline](../docs/design/diagrams/csi-dfd-level0.png)

**Figure 1. Level 0 Wi-Fi CSI data flow.** The sensing system as a single process, with its external inputs and outputs.

![Level 1 CSI data flow showing measurement capture, timestamping, raw storage, validation, and output datasets](../docs/design/diagrams/csi-dfd-level1.png)

**Figure 2. Level 1 Wi-Fi CSI data flow.** The sensing system split into capture, timestamping, raw storage, and validation.

![High-level architecture of the Titan Security system](../docs/design/diagrams/high-level-architecture.png)

**Figure 3. High-level architecture.** The transmitter, receivers, recording computers, and downstream detection and evaluation components.

![System context diagram showing the system boundary and external components](../docs/design/diagrams/system-context.png)

**Figure 4. System context.** The system boundary, with the transmitter, receivers, recording computers, and operator.

![Sequence diagram of the data collection process](../docs/design/diagrams/sequence-diagram.png)

**Figure 5. Data collection sequence.** The order of interactions from transmission to stored recordings.

### 4.4 Design narrative

Figure 1 shows the sensing system as a single process, with everything that crosses its boundary drawn as an arrow. It deliberately says nothing about what happens inside the system. The purpose is to settle what goes in and what comes out before any internal detail is added. Every later figure can then be checked against these same inputs and outputs. Reading the figure from left to right, the Wi-Fi transmitter sends signals through the test environment, and the sensing system receives what arrives. The experiment operator and the drone detection pipeline sit on the right, as the two parties that receive the system's outputs. This keeps the scope of the project easy to state at a glance.

The signal enters first. The GL.iNet GL-MT3000 router acts as the transmitter at a fixed position, so its placement remains consistent from one session to the next. The signal crosses the test environment, where walls, furniture, people, and other objects reflect it along multiple paths. What reaches the receivers is affected by these reflections and changes in the environment. The sensing system uses Channel State Information (CSI) to measure how the wireless signal behaves as it travels between the transmitter and receivers. CSI provides information about the signal across different frequencies, allowing the project to examine changes that may be caused by movement or objects in the environment. The operator also sends capture settings and session information into the system. The session information records the condition being tested and the equipment arrangement. Both are stored with each recording because they cannot be reconstructed reliably afterward.

Two things leave the system and go back to the experiment operator. The recording files hold the measurements with their timestamps and session information. The quality reports indicate whether those recordings are usable and list any records that failed a check. A third arrow, drawn dotted, carries validated recordings to the drone detection pipeline, and it is marked planned because that pipeline does not exist yet. In the November trial, the router supplied the signal, the four receivers measured it, and the operator viewed live graphs and kept raw recordings. The arrow to the detection pipeline was not used in that trial, because classification remains a later stage. The project is responsible for capture, recording, and validation, while the router, the room, and the people in it supply signals and disturbances but are not parts of the system. [issue #47]

Figure 2 opens the single process in Figure 1 into three smaller processes and three data stores, and it reads from top to bottom in the order a measurement is handled. The processes are numbered 1.0, 2.0, and 3.0, and the stores are labeled D1, D2, and D3. Everything starts at the wireless test environment, which supplies the received Wi-Fi signals that enter process 1.0. Those signals are what the router transmitted after the room, the people, and any other object have changed them. Process 1.0 captures the CSI measurements from the signals, using the capture settings that the experiment operator supplies. In the November trial, this step was done by four Seeed Studio XIAO ESP32-S3 receivers, each extracting CSI from the frames it received over 2.4 GHz Wi-Fi. Each receiver streamed its readings over USB to a MacBook, which read them with Python and pyserial. The capture settings come from the operator because the same hardware can be configured in different ways, and a recording is only useful if the settings are known. The output of this process is a stream of CSI measurements that passes to process 2.0.

Process 2.0 adds timestamps and metadata to each CSI measurement. The timestamps come from the recording computer, and the metadata comes from the experiment information that the operator provides. That information includes the session identifier, the condition being tested, the equipment arrangement, and the Wi-Fi channel. Both are attached at this stage because they cannot be reconstructed reliably after a session ends. Timestamps need particular care, because two separate computers recorded the receivers in November, so their clocks must be aligned before recordings from different receivers can be combined. The result is a set of timestamped records, which are written to D1, the raw CSI recordings. D1 is never edited after it is written, which keeps the original data available for any later analysis. This was the idea behind the November trial, where each MacBook saved its raw readings locally so the team could analyze the trial again afterward. NumPy then calculated how much the signal amplitude varied, and Matplotlib plotted those variations over time.

Process 3.0 validates the data quality by reading the recorded measurements from D1. It checks each recording for missing or malformed records and for inconsistent timestamps. The output is split in two. Records that pass go to D2, the validated CSI dataset, as accepted records, and the findings go to D3, the quality reports, as validation results. D3 sends a quality report back to the experiment operator, so the operator can see whether a session produced usable data. A dotted arrow leaves D2 for the future drone detection pipeline, labeled as future classifier input, because no classifier exists yet. Keeping the three stores separate means a problem found late can always be traced back to the original recording. The November trial covered capture and local recording, so process 1.0 and part of 2.0 were used. Automated validation, the validated dataset, the quality reports, and full timestamped recording across all four receivers are planned work under Objectives 1.1 and 1.2. [issue #47]

Figures 3 through 5 together describe how Titan Security's components interact, following the order in which data moves through the system. As Figure 5 shows, a session begins when the experiment operator configures the router's network, channel, and bandwidth, then starts recording on the capture computers and enters the session's condition and equipment arrangement. The router transmits through the test area, and each ESP32-S3 receiver exchanges traffic with it and extracts CSI from the incoming frames. The drone, people, or objects in the area alter those frames before they arrive.

Each receiver streams its measurements over USB to a capture computer, which reads them with Python and pyserial. Two capture computers each serve two receivers through a USB hub. They save the raw readings locally, so every trial can be reanalyzed, and forward a summary over a wired Ethernet switch to a third computer that displays one live graph per receiver. Sending these summaries over the wired network keeps recording traffic off the wireless channel being measured. A traffic filter then removes baseline traffic and frames from devices outside the test, and the remaining frames are written as timestamped recordings tagged with the session identifier. The validator checks each recording and returns counts of accepted and rejected records to the operator, and accepted recordings enter the validated dataset.

Figure 3 shows the main parts of the system and groups them by what they do, which gives four groups: the test environment, acquisition, processing, and analysis. Where Figures 1 and 2 follow the data, this figure follows the equipment. A reader can use it to see which piece of hardware or software does which job. The test environment holds the things the system is meant to sense, which are a drone, people, and other objects. These are drawn as sources of disturbance and not as parts of the system. The acquisition group holds the equipment that sends and receives the signal. The GL.iNet GL-MT3000 router is the transmitter, and in the November trial it ran on 2.4 GHz.

Four Seeed Studio XIAO ESP32-S3 boards with external antennas on tripods are the receivers. Each board pings the router and extracts CSI from the frames it receives. Two MacBooks serve as capture computers, and each is connected to two receivers through a USB hub. A third MacBook displays one live graph per receiver, and it receives its summaries over a wired Ethernet switch that joins all three computers. The switch is separate from the router's wireless link, so monitoring traffic never competes with the signal being measured. The team uses several inexpensive receivers placed around the area rather than one specialized receiver. This gives the system multiple views of the same disturbance while keeping the cost and weight of the kit low.

The processing group holds the traffic filter, the timestamped recordings, and the validator. The filter removes baseline traffic and frames from devices outside the test, and the remaining frames are written as timestamped recordings tagged with the session identifier. The validator then checks each recording and passes only accepted records on to the validated dataset. The analysis group holds the drone detection pipeline from Epic #3 and the evaluation from Epic #4. Both are drawn as planned, because the classifier will consume labeled, validated recordings and the evaluation will score its predictions against the recorded conditions. The November trial built and ran the acquisition group and the local saving of raw readings, and its analysis used NumPy and Matplotlib on amplitude variation. The filter, the validator, and both analysis stages are not built yet, so each group depends on the one before it and the planned work cannot start until the earlier stages produce trustworthy data. [issue #65]

Figure 4 draws the system boundary around this sensing pipeline. The operator, the transmitter, and the test environment lie outside it and supply settings, signals, and disturbances. The drone detection pipeline sits downstream as a consumer of validated recordings. Within Figure 3, the acquisition and processing stages exist in their current form: the November trial produced live graphs and offline NumPy analysis of amplitude variation. The analysis stages are planned. The classifier developed under Epic #3 will consume labeled, validated recordings, and the evaluation work under Epic #4 will score its predictions against the recorded conditions.

Several design decisions shaped this architecture. The team uses several inexpensive receivers placed around the area rather than one specialized receiver. This gives the system multiple views of the same disturbance while keeping the cost and weight of the kit low. ESP32-S3 boards were chosen as receivers because the ALFA adapters' driver does not expose CSI. The alternatives considered were patched OpenWrt firmware that extracts CSI on the MediaTek-based router, and packet-only sensing through the ALFA adapters in monitor mode. The first adds firmware risk, and the second gives a weaker signal than true CSI. Raw recordings are preserved alongside processed versions so that later changes to filtering or validation can be applied to earlier trials without repeating them. [issue #65]

Figure 5 follows one recording session in time order, which makes it the figure to read first for anyone who has to run a session. The session begins when the experiment operator configures the router's network, channel, and bandwidth, so the signal matches earlier sessions. The operator then starts recording on the capture computers and enters the condition being tested and the equipment arrangement. Entering this information first matters because it is stored with every recording and cannot be reconstructed reliably afterward. Once recording starts, the router transmits through the test area. A drone, a person, or an object in the area changes the frames before they arrive, and that change is what the system is meant to detect. Each ESP32-S3 receiver exchanges traffic with the router and extracts CSI from the incoming frames.

The receivers stream their measurements over USB to the capture computers, which read them with Python and pyserial. The two capture computers each serve two receivers through a USB hub. They save the raw readings locally and forward a summary over the Ethernet switch to the third computer, which displays one live graph per receiver. A traffic filter then removes baseline traffic and frames from devices outside the test. The remaining frames are written as timestamped recordings tagged with the session identifier. When the session ends, the operator asks the validator to check the recording. The validator reads the recording and returns the number of accepted and rejected records to the operator, along with any errors it found.

Only accepted records go forward, which keeps damaged data away from the later analysis. The last two steps send an accepted, labeled recording to the drone detection pipeline. The pipeline returns a drone-presence prediction to the operator. Those steps depend on Epic #3 and are not built yet. The November trial covered the first half of the sequence: configuring the router, transmitting, receiving, recording raw readings, and showing live graphs. Filtering, validation, and detection remain planned. [issue #65]

The same narrative also fixes what the system is responsible for and what it is not. Capture, timestamping, local storage, and basic quality checks belong to the sensing path described above. Presence classification, position and movement estimates, and formal range or cost comparisons are downstream work: they consume validated recordings but are not required for a session to be considered successfully recorded. That split keeps Sprint work testable. A recording session can be finished and checked before any classifier exists, and later model results can be traced back to a specific session identifier, equipment arrangement, and condition label.

Because two computers record different receivers, clock alignment between those hosts is part of the design, not an afterthought. If the clocks drift, frames that describe the same physical moment can be ordered incorrectly when the four streams are combined. The validation step is therefore expected to look for missing timestamps, large gaps, and inconsistent session tags, and to report how many records were accepted or rejected. Keeping the raw files unchanged when those checks run means a rejected batch can be inspected without losing the original capture.

The diagrams in §4.3 are meant to be read with this narrative, not instead of it. Figure 1 and Figure 4 set the boundary of the sensing system. Figure 3 shows how the router, receivers, capture hosts, and planned detection path connect. Figure 2 and Figure 5 show the ordered steps inside a single session. None of those figures invent hardware beyond the November layout; they only make the responsibilities and sequence explicit so that later changes to firmware, labeling, or evaluation can be checked against the same structure.

### 4.5 Specification and design documents

**Every specification and design document the team writes must be listed here** with the objective it serves. This section acts as the index of the project's technical detail. CI gate G9 checks for links to these documents.

| Document                                                             | Kind          | Covers                                                                                                                   | Issues                                                                                                                                                      |
| -------------------------------------------------------------------- | ------------- | ------------------------------------------------------------------------------------------------------------------------ | ----------------------------------------------------------------------------------------------------------------------------------------------------------- |
| [Wi-Fi CSI Sensing Specification](../docs/specs/wifi-csi-sensing.md) | specification | Hardware configuration, CSI acquisition, timestamped recording, data quality, and acceptance criteria                    | [task:#45](https://github.com/sopper75/CPSC490-G19-TitanSecurity/issues/45)                                                                                 |
| [CSI Data Flow Design](../docs/design/csi-data-flow.md)              | design        | Level 0 and Level 1 CSI data flow; Objectives 1.1–1.2, high level architecture, sequence diagram, system context diagram | [task:#47](https://github.com/sopper75/CPSC490-G19-TitanSecurity/issues/47) and [task:#65](https://github.com/sopper75/CPSC490-G19-TitanSecurity/issues/65) |
| [Drone Detection Specification](../docs/specs/drone-detection.md)    | specification | Drone detection requirements and acceptance criteria                                                                     | [task:#49](https://github.com/sopper75/CPSC490-G19-TitanSecurity/issues/49)                                                                                 |
| [Evaluation Specification](../docs/specs/evaluation.md)              | specification | Detection performance and evaluation requirements                                                                        | [task:#50](https://github.com/sopper75/CPSC490-G19-TitanSecurity/issues/50)                                                                                 |

| Document                             | Kind          | Covers                               | Issues     |
| ------------------------------------ | ------------- | ------------------------------------ | ---------- |
| 〈docs/specs/account-management.md〉 | specification | 〈account management requirements〉  | 〈#n, #n〉 |
| 〈docs/design/architecture.md〉      | design        | 〈system architecture + data model〉 | 〈#n〉     |

The CSI Data Flow Design documents the proposed sensing subsystem through Level 0 and Level 1 diagrams. It identifies external inputs, measurement capture, timestamping, raw recording storage, validation, and the intended downstream detection pipeline. It also contains a high level architecture diagram showing how all parts of the system is connected, sequence diagram showing the structural view, and context diagram showing the workflow. Its editable Mermaid source and exported images are maintained in `docs/design/`.

The specification was merged through for Wi_Fi Sensing Specification [PR #46](https://github.com/sopper75/CPSC490-G19-TitanSecurity/pull/46), Drone Detection Specification [PR#59] https://github.com/sopper75/CPSC490-G19-TitanSecurity/pull/59. and Evaluation Specification [PR#61]. The design document was developed under [issue #47](https://github.com/sopper75/CPSC490-G19-TitanSecurity/issues/47) and [issue:#65](https://github.com/sopper75/CPSC490-G19-TitanSecurity/issues/65)

**Remaining documentation:** The team must add other specifications and design documents to this index as they are completed. The repository's worked examples, `docs/specs/example-spec.md` and `docs/design/example-design.md`, should be handled according to the course repository instructions.

### 4.6 Planned activities — the work items

The goals and objectives are listed in §2 as epics and user stories. The following table links supporting work items.

| Issue                                                                          | Type         | Activity                                                                                                                                 | Parent        | Owner           | Sprint   |
| ------------------------------------------------------------------------------ | ------------ | ---------------------------------------------------------------------------------------------------------------------------------------- | ------------- | --------------- | -------- |
| [[task:#11]](https://github.com/sopper75/CPSC490-G19-TitanSecurity/issues/11)  | task         | Update proposal sections 0–2                                                                                                             | Standalone    | 23jdo5          | Sprint 1 |
| [[task:#20]](https://github.com/sopper75/CPSC490-G19-TitanSecurity/issues/20)  | task         | Clean up proposal header and §2 issue links                                                                                              | Standalone    | sopper75        | Sprint 1 |
| [[task:#23]](https://github.com/sopper75/CPSC490-G19-TitanSecurity/issues/23)  | task         | Update course files to CPSC 490 c155339                                                                                                  | Standalone    | sopper75        | Sprint 1 |
| [[task:#26]](https://github.com/sopper75/CPSC490-G19-TitanSecurity/issues/26)  | task         | Revise §0–§1 from HW#4 feedback                                                                                                          | Standalone    | sopper75        | Sprint 1 |
| [[task:#27]](https://github.com/sopper75/CPSC490-G19-TitanSecurity/issues/27)  | task         | Write §1.1 Related Work (comparative table)                                                                                              | Standalone    | Zwach           | Sprint 1 |
| [[task:#28]](https://github.com/sopper75/CPSC490-G19-TitanSecurity/issues/28)  | task         | Write §1.2 Problem Statements P1..Pn                                                                                                     | Standalone    | Zwach           | Sprint 1 |
| [[task:#29]](https://github.com/sopper75/CPSC490-G19-TitanSecurity/issues/29)  | task         | Write §2 Goals and Objectives                                                                                                            | Standalone    | 23jdo5          | Sprint 1 |
| [[task:#34]](https://github.com/sopper75/CPSC490-G19-TitanSecurity/issues/34)  | task         | Add #23 and #26-#29 to §4                                                                                                                | Standalone    | dappurs         | Sprint 1 |
| [[task:#51]](https://github.com/sopper75/CPSC490-G19-TitanSecurity/issues/51)  | task         | Add Drone Detection (#49) and Evaluation (#50) specifications to proposal §4                                                             | Standalone    | dappurs         | Sprint 2 |
| [[story:#13]](https://github.com/sopper75/CPSC490-G19-TitanSecurity/issues/13) | user-story   | Objective 1.2: Save CSI measurements to timestamped files and verify their data quality                                                  | Epic #2       | sopper75        | Sprint 3 |
| [[story:#14]](https://github.com/sopper75/CPSC490-G19-TitanSecurity/issues/14) | user-story   | Objective 2.1: Collect labeled CSI datasets for drone activity, empty background, human movement, and interference conditions            | Epic #3       | Badtzi          | Sprint 3 |
| [[story:#15]](https://github.com/sopper75/CPSC490-G19-TitanSecurity/issues/15) | user-story   | Objective 2.2: Train and evaluate a classifier that distinguishes drone presence from non-drone conditions                               | Epic #3       | 23jdo5          | Sprint 3 |
| [[story:#7]](https://github.com/sopper75/CPSC490-G19-TitanSecurity/issues/7)   | user-story   | Objective 2.3: Implement and evaluate estimates of drone position and movement in a controlled test area                                 | Epic #3       | dappurs         | Sprint 3 |
| [[task:#86]](https://github.com/sopper75/CPSC490-G19-TitanSecurity/issues/86)  | task         | Write the hardware and software setup in proposal §4 (merged in [PR #87](https://github.com/sopper75/CPSC490-G19-TitanSecurity/pull/87)) | Standalone    | 23jdo5          | Sprint 3 |
| [[task:#88]](https://github.com/sopper75/CPSC490-G19-TitanSecurity/issues/88)  | task         | Write the classifier training and evaluation plan (merged in [PR #89](https://github.com/sopper75/CPSC490-G19-TitanSecurity/pull/89))    | Objective 2.2 | 23jdo5          | Sprint 3 |
| [[pr:#90]](https://github.com/sopper75/CPSC490-G19-TitanSecurity/pull/90)      | pull request | Add evaluation report for Objective 3.1                                                                                                  | Objective 3.1 | Badtzi          | Sprint 3 |
| [[task:#91]](https://github.com/sopper75/CPSC490-G19-TitanSecurity/issues/91)  | task         | Add Sprint 3 and 4 work items under Planned Activities                                                                                   | Standalone    | sopper75        | Sprint 3 |
| [[story:#6]](https://github.com/sopper75/CPSC490-G19-TitanSecurity/issues/6)   | user-story   | Objective 3.1: Measure drone-detection accuracy, missed detections, and false detections on held-out test recordings                     | Epic #4       | dappurs         | Sprint 4 |
| [[story:#16]](https://github.com/sopper75/CPSC490-G19-TitanSecurity/issues/16) | user-story   | Objective 3.2: Measure drone-detection performance at multiple distances to determine the effective detection range                      | Epic #4       | Zachary-Headley | Sprint 4 |
| [[story:#17]](https://github.com/sopper75/CPSC490-G19-TitanSecurity/issues/17) | user-story   | Objective 3.3: Compare prototype cost, portability, and setup effort with selected conventional radar systems using documented evidence  | Epic #4       | 23jdo5          | Sprint 4 |

### 4.7 Remaining work

Sprint 3 builds the data and modeling foundation. Titan Security plans to finish the recording process so CSI measurements are saved to timestamped files and checked for missing or malformed records (Objective 1.2), then use it to collect labeled datasets for drone activity, empty background, human movement, and interference conditions (Objective 2.1). A classifier that separates drone presence from non-drone conditions will be trained and evaluated on recordings held out from training (Objective 2.2). Position and movement estimates will be implemented and compared against recorded reference positions in a controlled test area (Objective 2.3). The hardware and software setup description, the classifier training and evaluation plan, and an evaluation report for Objective 3.1 are merged. The Drone Detection and Evaluation specification text for §4 carries over from Sprint 2.

Sprint 4 turns the Sprint 3 results into the project's evaluation. The team plans to measure detection accuracy, missed detections, and false detections on held-out recordings, reporting results separately for each tested condition (Objective 3.1). Detection will then be repeated at multiple distances against a success criterion defined beforehand, to find the farthest tested distance that meets it (Objective 3.2). Finally, the prototype's cost, portability, and setup effort will be compared with published information for the selected conventional radar systems, noting unavailable data and differences in testing conditions (Objective 3.3). Performance thresholds, trial counts, and test distances will be fixed before final evaluation, and results will describe only the equipment and conditions actually tested.

### 4.8 Prototype Implementation

Our current prototype establishes the foundation for detecting environmental disturbances through Wi-Fi Channel State Information (CSI). Throughout the fall semester, we focused on developing a functional data acquisition, signal processing, communication, and visualization system capable of collecting wireless channel measurements from multiple receivers simultaneously. Through this implementation, we can observe changes in wireless signal characteristics as objects move throughout the testing environment. [[task:#125]](https://github.com/sopper75/CPSC490-G19-TitanSecurity/issues/125)

Our prototype consists of four active Seeed Studio XIAO ESP32-S3 development boards, external antennas, a dedicated wireless router, an Ethernet switch, two recording computers, and a centralized visualization computer. We developed Python applications to collect, process, transmit, visualize, and analyze CSI measurements. This implementation allows us to conduct repeatable experiments and preserve recorded measurements for additional offline analysis. [[task:#101]](https://github.com/sopper75/CPSC490-G19-TitanSecurity/issues/101) [[task:#125]](https://github.com/sopper75/CPSC490-G19-TitanSecurity/issues/125)

#### 4.8.1 Hardware and System Configuration

We configured four active XIAO ESP32-S3 development boards with external antennas positioned throughout the testing environment. Each development board connects wirelessly to our dedicated router and participates in wireless communication as both a transmitter and receiver. Wireless traffic generated by these devices provides the measurements necessary to observe changes in the wireless propagation environment. [[task:#125]](https://github.com/sopper75/CPSC490-G19-TitanSecurity/issues/125)

We distribute the four development boards between two recording computers, with each computer responsible for collecting measurements from two connected devices through USB serial communication. Each development board receives a unique identifier that allows us to distinguish measurements originating from different physical locations throughout the testing environment. These identifiers remain associated with their respective development boards throughout data acquisition, visualization, and offline analysis. [[task:#125]](https://github.com/sopper75/CPSC490-G19-TitanSecurity/issues/125)

Both recording computers connect to a centralized Ethernet switch alongside our visualization computer. We use the Ethernet IP address of the visualization computer as the destination for processed measurements transmitted by the recording computers. Separating the wired communication infrastructure from the wireless sensing environment allows us to transfer processed measurements without introducing additional wireless traffic from our monitoring applications into the sensing network. [[task:#125]](https://github.com/sopper75/CPSC490-G19-TitanSecurity/issues/125)

This distributed configuration allows us to observe multiple wireless propagation paths simultaneously. As an object moves throughout the testing environment, its interaction with transmitted wireless signals may affect individual receivers differently depending on its position, direction of movement, surrounding obstacles, and antenna placement. Collecting measurements from multiple receivers provides additional information that we intend to utilize for future object classification and position estimation. [[task:#125]](https://github.com/sopper75/CPSC490-G19-TitanSecurity/issues/125)

#### 4.8.2 CSI Data Acquisition and Storage

We developed a Python application, `collect.py`, to acquire CSI measurements from the connected development boards. The application communicates with each board through a serial connection configured at 921,600 baud. We utilize Python's `ThreadPoolExecutor` to establish an independent collection thread for each connected development board, allowing multiple serial connections to be monitored concurrently. This approach allows each receiver to collect incoming measurements independently without requiring the application to finish processing another receiver's data before continuing collection. [[task:#125]](https://github.com/sopper75/CPSC490-G19-TitanSecurity/issues/125)

The collection application continuously reads incoming serial data and stores the original measurements in individual log files associated with each development board. Each recording session generates a timestamped directory containing the corresponding raw measurement files. Preserving the original measurements allows us to perform additional analysis without repeating the physical experiment and provides the opportunity to evaluate alternative signal-processing techniques using the same dataset. [[task:#125]](https://github.com/sopper75/CPSC490-G19-TitanSecurity/issues/125)

Incoming CSI measurements follow a comma-separated format containing 25 fields. These fields provide information regarding the received packet and its associated CSI measurements. Our collection application identifies records beginning with `CSI_DATA` and evaluates their structure before performing amplitude calculations. Diagnostic messages and other serial output remain available in the original recording files while being excluded from the live amplitude calculations. [[task:#125]](https://github.com/sopper75/CPSC490-G19-TitanSecurity/issues/125)

Each accepted CSI payload contains 128 numerical values representing 64 measurement pairs. We apply additional filtering conditions to select eligible high-throughput (HT) packets and exclude records that do not satisfy our expected packet configuration. The collection application also maintains counters for incoming CSI records, eligible HT measurements, and malformed records. These counters provide additional information regarding the quality and consistency of incoming measurements during experimental sessions. [[task:#101]](https://github.com/sopper75/CPSC490-G19-TitanSecurity/issues/101) [[task:#125]](https://github.com/sopper75/CPSC490-G19-TitanSecurity/issues/125)

Our repository currently contains `capture.py` and `quality_check.py`, which serve as preliminary scaffolding for the standardized acquisition and validation components. The existing `capture.py` contains a placeholder capture function, while `quality_check.py` performs a basic sample-file existence check. Experimental data acquisition is currently performed through our separate `collect.py` application. Integrating these collection and validation capabilities into the shared repository remains part of our continued development. [[task:#125]](https://github.com/sopper75/CPSC490-G19-TitanSecurity/issues/125)

#### 4.8.3 Signal Processing and Feature Extraction

After acquiring CSI measurements, we process the numerical values to determine changes in wireless channel amplitude. CSI measurements contain complex-valued information describing the wireless channel across multiple subcarriers. Each complex measurement consists of two components that can be used to calculate its magnitude. Extracting these magnitudes provides a numerical representation of the channel characteristics that we can compare across successive wireless packets. [[task:#101]](https://github.com/sopper75/CPSC490-G19-TitanSecurity/issues/101)

We calculate the amplitude of each subcarrier using the following equation.

$$
A_k = \sqrt{I_k^2 + Q_k^2}
$$

Where:

- $A_k$ represents the amplitude of subcarrier $k$.
- $I_k$ represents the in-phase component.
- $Q_k$ represents the quadrature component.

This calculation converts each pair of numerical components into a single magnitude value. Our live collection application performs this calculation using Python's `math.hypot()` function, while our offline processing application utilizes NumPy's `hypot()` function to perform equivalent calculations across arrays of recorded measurements. [[task:#101]](https://github.com/sopper75/CPSC490-G19-TitanSecurity/issues/101) [[task:#125]](https://github.com/sopper75/CPSC490-G19-TitanSecurity/issues/125)

Although each accepted CSI payload contains 64 measurement pairs, our implementation selects 52 subcarrier positions for further analysis. Using zero-based indexing, we select positions 1 through 26 and 38 through 63. Maintaining a consistent selection of subcarriers allows us to compare measurements across successive packets and recording sessions while ensuring that our live and offline processing applications examine the same subcarrier positions. [[task:#101]](https://github.com/sopper75/CPSC490-G19-TitanSecurity/issues/101)

We organize eligible measurements into approximately one-second processing windows. Within each window, we calculate the arithmetic mean and sample standard deviation of the amplitude measurements associated with each selected subcarrier. These statistical measurements allow us to evaluate the relative amount of signal variation occurring during the observation period. [[task:#125]](https://github.com/sopper75/CPSC490-G19-TitanSecurity/issues/125)

To quantify this variation, we calculate the coefficient of variation for each qualifying subcarrier using the following equation.

$$
CV_k = \frac{s_k}{\bar{A}_k}
$$

Where:

- $CV_k$ represents the coefficient of variation for subcarrier $k$.
- $s_k$ represents the sample standard deviation of the amplitude measurements.
- $\bar{A}_k$ represents the arithmetic mean of the amplitude measurements.

The coefficient of variation allows us to measure amplitude fluctuations relative to the average amplitude of each subcarrier. This is particularly useful because individual subcarriers may exhibit different baseline amplitude levels even when exposed to the same environmental conditions. Calculating relative variation provides a consistent statistical measurement through which we can examine these fluctuations across different subcarriers. [[task:#125]](https://github.com/sopper75/CPSC490-G19-TitanSecurity/issues/125)

Our implementation requires a minimum of five eligible CSI samples within a processing window before calculating a variation score. Additionally, we exclude subcarriers with a mean amplitude of one or less to reduce the influence of measurements with small denominators that could produce disproportionately large relative variation values. These conditions serve as preliminary filtering criteria that may be adjusted following additional experimental evaluation. [[task:#125]](https://github.com/sopper75/CPSC490-G19-TitanSecurity/issues/125)

After calculating the coefficient of variation for each qualifying subcarrier, we determine the overall variation score using the median of the calculated coefficients.

$$
V = 100 \times \operatorname{median}(CV_1, CV_2, \ldots, CV_n)
$$

Where:

- $V$ represents the overall CSI amplitude variation percentage.
- $CV_1$ through $CV_n$ represent the coefficients of variation of qualifying subcarriers.
- $n$ represents the number of qualifying subcarriers, with a maximum of 52.

We selected the median as our aggregation method to reduce the influence of individual subcarriers experiencing unusually large fluctuations. An isolated fluctuation could disproportionately affect an arithmetic average, whereas the median provides a measurement that is less sensitive to individual extreme values. This approach allows us to examine variation across the qualifying subcarriers while reducing the influence of isolated disturbances. [[task:#125]](https://github.com/sopper75/CPSC490-G19-TitanSecurity/issues/125)

The resulting percentage is rounded to two decimal places and transmitted to our visualization application. If insufficient measurements are available or no subcarriers satisfy the filtering conditions, the application reports an unavailable variation score. This allows us to distinguish insufficient measurements from an observation window containing minimal signal variation. [[task:#125]](https://github.com/sopper75/CPSC490-G19-TitanSecurity/issues/125)

The calculated variation score provides a quantitative representation of changes in the wireless channel. Larger variation values indicate greater relative amplitude fluctuations during the observation window. However, an increased variation score alone cannot establish the identity, location, or physical characteristics of the object responsible for the disturbance. Additional feature extraction and classification techniques will be necessary to determine whether these disturbances correspond to drone activity. [[task:#101]](https://github.com/sopper75/CPSC490-G19-TitanSecurity/issues/101) [[task:#125]](https://github.com/sopper75/CPSC490-G19-TitanSecurity/issues/125)

#### 4.8.4 Network Communication and Data Transmission

We utilize the User Datagram Protocol (UDP) to transmit processed CSI measurements from our recording computers to the centralized visualization computer. Our implementation communicates through IPv4 using destination port 45125. Each recording computer is configured with the Ethernet IP address of the visualization computer, allowing multiple collection applications to transmit measurements to a common destination through our Ethernet switch. [[task:#125]](https://github.com/sopper75/CPSC490-G19-TitanSecurity/issues/125)

Approximately once per second, each collection thread generates a JavaScript Object Notation (JSON) message containing the processed measurements associated with its development board. The transmitted message contains the following information. [[task:#125]](https://github.com/sopper75/CPSC490-G19-TitanSecurity/issues/125)

| Field   | Description                                                                            |
| ------- | -------------------------------------------------------------------------------------- |
| `board` | Unique identifier of the development board originating the measurement.                |
| `score` | Calculated CSI amplitude variation percentage.                                         |
| `rate`  | Number of incoming CSI records received per second.                                    |
| `ht`    | Number of eligible high-throughput CSI samples collected during the processing window. |
| `bad`   | Number of malformed CSI records encountered during the processing window.              |

Transmitting summarized measurements reduces the amount of network traffic generated by the monitoring system compared with continuously forwarding every raw CSI measurement. The original measurements remain available on the recording computers for subsequent offline analysis. This configuration allows the visualization computer to focus on displaying incoming measurements and recording experimental events while the recording computers handle the collection and initial processing of raw CSI data. [[task:#125]](https://github.com/sopper75/CPSC490-G19-TitanSecurity/issues/125)

UDP allows our collection applications to transmit independent measurement updates without establishing persistent connections between the recording and visualization computers. This approach supports the continuous transmission of time-sensitive measurements with minimal communication overhead. Each incoming message contains sufficient identifying information for the visualization application to associate the measurement with its corresponding receiver. [[task:#125]](https://github.com/sopper75/CPSC490-G19-TitanSecurity/issues/125)

However, UDP does not guarantee packet delivery, ordering, or retransmission. A missing network update may temporarily interrupt the visualization of a receiver's measurements. To address this limitation, we preserve the original serial measurements locally and implement visual indicators that identify when a receiver's data stream becomes stale. Additional development may include sequence numbers and transmission timestamps to improve our ability to identify missing or delayed measurements. [[task:#125]](https://github.com/sopper75/CPSC490-G19-TitanSecurity/issues/125)

#### 4.8.5 Real-Time Visualization and Event Recording

We developed a centralized visualization application, `display.py`, using Python's Tkinter graphical user interface framework. The application receives incoming UDP messages from the recording computers and displays the calculated CSI amplitude variation percentages associated with each active development board. This interface allows us to observe measurements originating from multiple receivers simultaneously during experimental sessions. [[task:#125]](https://github.com/sopper75/CPSC490-G19-TitanSecurity/issues/125)

Our visualization application supports five physical board identifiers and allows the operator to designate one board as offline. This configuration accommodates a hardware issue involving a detached antenna connector on one of our development boards while preserving the original device identifiers associated with our experimental configuration. The application subsequently generates four graphs corresponding to the remaining active receivers. [[task:#125]](https://github.com/sopper75/CPSC490-G19-TitanSecurity/issues/125)

Each active receiver is represented by an individual color-coded graph displaying approximately 60 seconds of recent CSI variation measurements. All four graphs share a dynamically adjusted vertical scale, allowing us to compare the magnitude of signal disturbances observed by different receivers. The shared scale prevents independently scaled graphs from visually exaggerating differences between receivers experiencing substantially different levels of variation. [[task:#125]](https://github.com/sopper75/CPSC490-G19-TitanSecurity/issues/125)

The graphical interface refreshes approximately every 200 milliseconds while receiving measurement updates approximately once per second from each active receiver. The application also displays the incoming CSI record rate associated with each development board, providing additional information regarding the consistency of data acquisition throughout an experiment. [[task:#125]](https://github.com/sopper75/CPSC490-G19-TitanSecurity/issues/125)

If a receiver fails to provide an update for more than three seconds, the visualization application identifies its signal feed as stale. When a receiver provides insufficient eligible HT measurements, the application displays a corresponding warning. These indicators assist us in distinguishing communication interruptions and insufficient data from normal environmental measurements. [[task:#125]](https://github.com/sopper75/CPSC490-G19-TitanSecurity/issues/125)

In addition to real-time visualization, we implemented an event-recording interface that allows an operator to manually identify changes in experimental conditions. Each event marker receives a timestamp based on the visualization computer's system clock. The following event markers are available within the application. [[task:#125]](https://github.com/sopper75/CPSC490-G19-TitanSecurity/issues/125)

| Event Marker       | Experimental Purpose                                                           |
| ------------------ | ------------------------------------------------------------------------------ |
| Still              | Establish baseline measurements under stationary conditions.                   |
| Walker only        | Observe wireless channel disturbances associated with human movement.          |
| Reflector only     | Observe disturbances associated with movement of the metallic radar reflector. |
| Walker + reflector | Observe combined disturbances associated with human and reflector movement.    |
| Movement stopped   | Observe changes in CSI variation following the conclusion of movement.         |

The visualization application stores incoming measurements and manually recorded event markers in a timestamped session directory. Each session contains a `live.csv` file and a `layout.txt` file identifying the active and inactive development boards. The recorded CSV file contains the display receipt timestamp, board identifier, variation percentage, incoming CSI record rate, eligible HT sample count, malformed record count, and experimental event markers. Recording this information allows us to compare observed changes in wireless channel characteristics against documented experimental activities during subsequent analysis. [[task:#125]](https://github.com/sopper75/CPSC490-G19-TitanSecurity/issues/125)

#### 4.8.6 Experimental Procedures

Beginning with our November 13 experiment, we conducted controlled movement experiments using human participants and a metallic radar reflector. Our objective was to evaluate the ability of the prototype to observe environmental disturbances and determine whether changes in wireless channel measurements could be associated with known movement events. These preliminary experiments allowed us to evaluate our sensing infrastructure before introducing the additional operational requirements associated with testing an actual drone. [[task:#125]](https://github.com/sopper75/CPSC490-G19-TitanSecurity/issues/125)

We utilized a metallic radar reflector as a preliminary substitute for a physical drone during our initial experimental procedures. The reflector provided a movable metallic object through which we could investigate changes in wireless signal propagation without requiring continuous drone operation throughout the development and testing process. This allowed us to focus on evaluating the responsiveness of our data acquisition and visualization applications under controlled movement conditions. [[task:#125]](https://github.com/sopper75/CPSC490-G19-TitanSecurity/issues/125)

To manipulate the reflector, we utilized a tripod as an extended support, allowing an operator to move the reflector while maintaining physical separation between the reflector and the operator's body. This arrangement was intended to reduce the direct influence of the operator's movement near the reflector. However, because the reflector was manually manipulated, the potential influence of human movement and movement of the tripod itself remains a limitation of this experimental procedure. [[task:#125]](https://github.com/sopper75/CPSC490-G19-TitanSecurity/issues/125)

We established stationary conditions to observe baseline wireless channel variation before introducing movement into the testing environment. We then conducted experiments involving human movement, reflector movement, and combined human and reflector movement. During these experiments, we utilized the event-recording functionality of our visualization application to document changes in experimental conditions. [[task:#125]](https://github.com/sopper75/CPSC490-G19-TitanSecurity/issues/125)

Following movement events, we examined the resulting CSI variation measurements across the active receivers and investigated whether measurements returned toward their previous baseline conditions. Differences between receiver measurements provide information regarding how disturbances affect individual wireless propagation paths. Additional analysis is necessary to determine whether these differences are consistent across repeated experimental sessions and alternative equipment configurations. [[task:#101]](https://github.com/sopper75/CPSC490-G19-TitanSecurity/issues/101) [[task:#125]](https://github.com/sopper75/CPSC490-G19-TitanSecurity/issues/125)

These experimental procedures allow us to evaluate the responsiveness of our sensing infrastructure and investigate potential features for future classification algorithms. Additional experiments involving actual drones will be necessary to determine whether the observed characteristics can reliably distinguish drone activity from other environmental disturbances. [[task:#125]](https://github.com/sopper75/CPSC490-G19-TitanSecurity/issues/125)

#### 4.8.7 Offline Data Processing and Analysis

In addition to our real-time monitoring applications, we developed two Python scripts, `features.py` and `event_analysis.py`, to perform offline analysis of previously recorded experimental measurements. These scripts allow us to examine recorded measurements independently of the live monitoring environment and provide a foundation for evaluating additional signal-processing techniques. [[task:#101]](https://github.com/sopper75/CPSC490-G19-TitanSecurity/issues/101)

The `features.py` script processes raw CSI recording files associated with individual development boards. It identifies CSI records, separates diagnostic messages from measurement data, validates the expected record structure, and identifies malformed measurements. The script examines the number of fields contained within each CSI record and verifies that the associated payload contains the expected number and type of numerical values. [[task:#101]](https://github.com/sopper75/CPSC490-G19-TitanSecurity/issues/101)

For each valid CSI record, the script converts the 128 numerical values into 64 measurement pairs and calculates their respective magnitudes using NumPy. It calculates the average amplitude across all 64 measurement pairs and separately processes eligible HT packets using the same 52 selected subcarrier positions utilized by our collection application. Maintaining consistent subcarrier selection allows us to compare measurements derived from our live and offline processing applications. [[task:#101]](https://github.com/sopper75/CPSC490-G19-TitanSecurity/issues/101)

The script generates statistical information describing the recording, including the number of valid CSI records, malformed records, diagnostic messages, average CSI amplitude, minimum and maximum packet averages, and the number of eligible HT measurements. These statistics provide an initial method of evaluating recording quality and identifying inconsistencies that may affect subsequent analysis. [[task:#101]](https://github.com/sopper75/CPSC490-G19-TitanSecurity/issues/101)

We also extract the device timestamp associated with each eligible HT packet. The timestamp is interpreted as an unsigned 32-bit integer and evaluated for unexpected decreases that may indicate inconsistencies in the recording. Assuming the recorded device timestamps are expressed in microseconds, we calculate the elapsed recording time using the following equation. [[task:#101]](https://github.com/sopper75/CPSC490-G19-TitanSecurity/issues/101)

$$
t_i = \frac{T_i - T_0}{10^6}
$$

Where:

- $t_i$ represents the elapsed time in seconds.
- $T_i$ represents the timestamp of the current measurement.
- $T_0$ represents the timestamp of the first eligible measurement.

This calculation allows us to represent each receiver's measurements relative to the beginning of its recording. Because each development board maintains its own internal clock, these elapsed timestamps represent receiver-local time. Additional synchronization procedures will be necessary for precise temporal alignment across multiple receivers. Converting device timestamps into elapsed time also provides a more practical representation of the recording duration when generating graphical visualizations. [[task:#101]](https://github.com/sopper75/CPSC490-G19-TitanSecurity/issues/101)

Using Matplotlib, the script generates individual amplitude graphs for each receiver, allowing us to inspect changes in the average magnitude of the selected CSI subcarriers throughout an experimental recording. These graphs provide a more detailed representation of individual packet measurements than the one-second variation summaries displayed by our live monitoring application. [[task:#101]](https://github.com/sopper75/CPSC490-G19-TitanSecurity/issues/101)

The `event_analysis.py` script processes the CSV measurements recorded by the visualization application. It converts the recorded display receipt timestamps into elapsed time relative to the beginning of the monitoring session and organizes variation measurements according to their originating development board. The script additionally filters measurements containing invalid numerical values before generating the resulting visualizations. [[task:#101]](https://github.com/sopper75/CPSC490-G19-TitanSecurity/issues/101)

The script generates four vertically aligned graphs sharing a common time axis. Experimental event markers are represented by numbered vertical dashed lines, allowing us to compare signal variation measurements before, during, and after documented movement events. Each numbered marker corresponds to a recorded experimental event and its associated elapsed time. This provides a method of examining the relationship between observed wireless channel disturbances and documented experimental activities. [[task:#101]](https://github.com/sopper75/CPSC490-G19-TitanSecurity/issues/101)

The current offline analysis script expects the monitoring dataset to be named `live_events.csv`, while the visualization application generates `live.csv`. The corresponding recording must therefore be renamed or the configured input path adjusted before performing offline event analysis. Standardizing these file naming conventions remains part of the integration work required to simplify the experimental workflow. [[task:#101]](https://github.com/sopper75/CPSC490-G19-TitanSecurity/issues/101)

Together, these applications allow us to examine both individual CSI packet measurements and aggregated variation scores. This provides a foundation for investigating the relationship between recorded wireless channel disturbances and experimental movement conditions while preserving the original measurements for future feature extraction and classification development. [[task:#101]](https://github.com/sopper75/CPSC490-G19-TitanSecurity/issues/101) [[task:#125]](https://github.com/sopper75/CPSC490-G19-TitanSecurity/issues/125)

#### 4.8.8 Current Prototype Limitations and Future Development

Our current prototype demonstrates the acquisition, processing, transmission, visualization, and offline analysis of CSI measurements across multiple wireless receivers. We have established an experimental infrastructure that allows us to collect wireless channel measurements and investigate changes associated with environmental movement. Our implementation provides the foundational components necessary to support subsequent development of drone detection and classification techniques. [[task:#101]](https://github.com/sopper75/CPSC490-G19-TitanSecurity/issues/101) [[task:#125]](https://github.com/sopper75/CPSC490-G19-TitanSecurity/issues/125)

Several technical limitations remain. Our current signal-processing approach relies primarily on amplitude variation and does not independently distinguish between different sources of environmental disturbances. Human movement, metallic objects, changes in antenna orientation, wireless interference, and surrounding environmental conditions may produce similar variations in CSI measurements. Consequently, additional feature extraction and classification methods will be required to distinguish drone-related disturbances from unrelated environmental activity. [[task:#125]](https://github.com/sopper75/CPSC490-G19-TitanSecurity/issues/125)

Additionally, our metallic radar reflector serves as a preliminary experimental substitute for a drone. Its physical characteristics and manually controlled movement differ from those of an operating drone. The reflector does not reproduce all characteristics associated with drone movement, including rotating propellers, changes in flight orientation, and independent airborne movement. Consequently, our current experiments cannot establish drone detection accuracy, reliable detection range, classification performance, or localization accuracy. [[task:#125]](https://github.com/sopper75/CPSC490-G19-TitanSecurity/issues/125)

Our implementation also requires additional development regarding receiver synchronization, automated recording validation, dataset labeling, and integration of our experimental collection applications into the shared repository. Addressing these limitations will improve the reproducibility of our experimental procedures and provide a more consistent foundation for evaluating future implementations. [[task:#125]](https://github.com/sopper75/CPSC490-G19-TitanSecurity/issues/125)

During CPSC 491, we intend to expand upon our existing implementation by collecting labeled datasets under controlled experimental conditions, developing classification algorithms, investigating position and movement estimation, and evaluating detection performance across multiple distances and environmental configurations. We will utilize the existing data acquisition and visualization infrastructure to support these developments while continuing to evaluate the reliability and reproducibility of our experimental measurements. [[task:#125]](https://github.com/sopper75/CPSC490-G19-TitanSecurity/issues/125)

## 5. Project Outcomes

When the project is finished, [PROJECT NAME] will [WHAT THE SYSTEM IS] that lets [TARGET USERS] [WHAT IT LETS THEM DO]. The deliverables are [DELIVERABLE 1], [DELIVERABLE 2], [DELIVERABLE 3], and [DELIVERABLE 4], all kept in the team GitHub repository ([REPO URL]) unless stated otherwise. [ONE OR TWO SENTENCES ON WHO RECEIVES WHICH DELIVERABLE AND HOW THEY WILL USE IT.]

Prototype v0 is already in the repository. It demonstrates [THE THIN END-TO-END PATH v0 SHOWS]. It does not yet include [WHAT IS MISSING], but [WHAT IT PROVES ABOUT THE DESIGN]. To run it, [STEP 1], [STEP 2], and [STEP 3], then [WHAT TO DO TO SEE IT WORK]. Full instructions are in the repository's `README.md`.

## 6. Project Timeline

[ONE OR TWO SENTENCES INTRODUCING THE PLAN AND HOW THE SEMESTER IS DIVIDED INTO PHASES.]

| Phase     | Weeks   | Focus   |
| --------- | ------- | ------- |
| [PHASE 1] | [WEEKS] | [FOCUS] |
| [PHASE 2] | [WEEKS] | [FOCUS] |
| [PHASE 3] | [WEEKS] | [FOCUS] |
| [PHASE 4] | [WEEKS] | [FOCUS] |

| Task (objective)   | Milestone   | Owner   | Est. hours        | Spring phase |
| ------------------ | ----------- | ------- | ----------------- | ------------ |
| [TASK / OBJECTIVE] | [MILESTONE] | [OWNER] | [HOURS]           | [PHASE]      |
| [TASK / OBJECTIVE] | [MILESTONE] | [OWNER] | [HOURS]           | [PHASE]      |
| [TASK / OBJECTIVE] | [MILESTONE] | [OWNER] | [HOURS]           | [PHASE]      |
| [TASK / OBJECTIVE] | [MILESTONE] | [OWNER] | [HOURS]           | [PHASE]      |
| [TASK / OBJECTIVE] | [MILESTONE] | [OWNER] | [HOURS]           | [PHASE]      |
| [TASK / OBJECTIVE] | [MILESTONE] | [OWNER] | [HOURS]           | [PHASE]      |
| **Total**          |             |         | **[TOTAL HOURS]** |              |

**Assumptions**

- **Sponsor availability:** [ASSUMPTION]
- **Data access:** [ASSUMPTION]
- **Hardware / hosting:** [ASSUMPTION]
- **Team capacity:** [ASSUMPTION]
- **Scope:** [ASSUMPTION]

## 7. AI Usage

Throughout Fall 2026, AI was utilized by the team. Claude (Anthropic) was used for proposal text and for issue and pull request wording assistance. Claude and ChatGPT were both used for code and scripts.

**Proposal text.** Claude produced first drafts of §4.2 and suggested edits to §4.1. Roughly 8% of the proposal's final text began as AI-generated draft text. §2, §3, and §8 were written by the team without AI drafting. The team reviewed each AI-drafted passage against the system as built and the repository's specifications, and revised it where it did not match, such as changes in tone, or use of potentially ambiguous language that is difficult for non-technical individuals to follow.

**Issues and pull requests.** Claude drafted the wording of 13 of the project's issues and pull request descriptions, including acceptance criteria and definitions of done. Team members edited these and are responsible for their accuracy. Commits containing AI-assisted work carry an `Assisted-by:` trailer.

**Code and scripts.** ChatGPT and Claude assisted in debugging the Python scripts that read and parse CSI data from the receivers. ChatGPT was also used for troubleshooting and test casing the programs to ensure they would run smoothly with the test environment conditions. Claude provided a second opinion where ChatGPT may have missed potential bugs. Roughly 10% of the prototype code was AI-assisted. Our main test for this setup would come in November with running the programs within the test environment with the hardware in place.

**Other tools.** TODO

**Verification and responsibility.** Manually verify output of AI models to ensure functionality is retained even as debugging takes place. For drafting of prose and verbiage, ensure AI follows existing tones, and proofread AI drafts, rewriting into own words. The team remains responsible for the correctness of all content in this proposal and the prototype.

## 8. References

The following references are retained from the team's supplied draft. Their bibliographic details and support for the statements above require team verification; inclusion here does not certify that they have been independently checked.

[1] Halperin, D., Hu, W., Sheth, A., and Wetherall, D. “Tool Release: Gathering 802.11n Traces with Channel State Information.” _ACM SIGCOMM Computer Communication Review_, 41(1), p. 53, 2011. https://doi.org/10.1145/1925861.1925870

[2] Geng, J. _Dense Human Pose Estimation From WiFi_. Master's thesis, Carnegie Mellon University, Technical Report CMU-RI-TR-22-59, 2022. https://publications.ri.cmu.edu/dense-human-pose-estimation-from-wifi

[3] Geng, J., Huang, D., and De la Torre, F. _DensePose From WiFi_. arXiv:2301.00250. https://arxiv.org/abs/2301.00250.

[4] Todt, J., Morsbach, F., and Strufe, T. “BFId: Identity Inference Attacks Utilizing Beamforming Feedback Information.” _Proceedings of the 2025 ACM SIGSAC Conference on Computer and Communications Security_, pp. 2399–2413, 2025. https://doi.org/10.1145/3719027.3765062

[5] Mengdu. “ESP-CSI: DIY WiFi Human Presence Detection.” _Hackster.io_, January 15, 2026. https://www.hackster.io/limengdu0117/esp-csi-diy-wifi-human-presence-detection-f80508. Accessed October 4, 2026, as recorded in the team's draft.

[6] Defence and Security Accelerator. “Competition document: Countering Drones — Finding and neutralising small UAS threats.” _GOV.UK_. [Competition document](https://www.gov.uk/government/publications/countering-drones-finding-and-neutralising-small-uas-threats/competition-document-countering-drones-finding-and-neutralising-small-uas-threats). Accessed November 29, 2026.

[7] Nguyen, P., Truong, H., Ravindranathan, M., Nguyen, A., Han, R., and Vu, T. “Matthan: Drone Presence Detection by Identifying Physical Signatures in the Drone’s RF Communication.” _Proceedings of MobiSys ’17_, 2017. [https://doi.org/10.1145/3081333.3081354](https://doi.org/10.1145/3081333.3081354).

[8] Bi, L., Xu, Z.-X., and Yang, L. “Low-cost UAV detection via WiFi traffic analysis and machine learning.” _Scientific Reports_, 13, article 20892, 2023. [https://doi.org/10.1038/s41598-023-47453-6](https://doi.org/10.1038/s41598-023-47453-6).

[9] “WiFi CSI Based Energy-Efficient Drone Detection.” _GLOBECOM 2025 — IEEE Global Communications Conference_, 2025. [https://doi.org/10.1109/GLOBECOM59602.2025.11432735](https://doi.org/10.1109/GLOBECOM59602.2025.11432735).

[10] Espressif Systems. “ESP-CSI.” _GitHub_, project repository and documentation. [https://github.com/espressif/esp-csi](https://github.com/espressif/esp-csi). Accessed November 29, 2026.
