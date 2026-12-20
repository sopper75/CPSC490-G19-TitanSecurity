# Project Proposal: Radar over WiFi

**Department of Computer Science**

**CPSC 490 Undergraduate Seminar in Computer Science: Proposal for Capstone Project**

**Group G19, Titan Security** · Sponsor: RTX-2  
Authors: Do, Jonathan (23jdo5), Cao, Delvin (sopper75), Headley, Zachary (Zwach), Le, Alex (dappurs), Sisavath, Chase (Badtzi)  
Repository: https://github.com/sopper75/CPSC490-G19-TitanSecurity  
Semester: Fall 2026  
Original proposal date: October 4, 2026  
Draft revision date: Nov 29, 2026

**Draft status:** Sections 0–2 combine our supplied project description with revised wording and proposed objectives. Section 4 now includes the planned Wi-Fi CSI data-flow diagrams and associated design-document references. Sections 3 and 5–7, along with the remaining environment and architecture details in Section 4, still require us to complete them. We must review the draft, resolve **TO CONFIRM** fields, add actual issue links, and verify references before submission.

## 0. Abstract
 
The detection of small drones presents a technical challenge that extends beyond identifying movement within an environment. A reliable sensing system must distinguish drone activity from human movement, environmental changes, and wireless interference while providing measurable and reproducible results. As an alternative to specialized sensing equipment, we propose Radar over WiFi, an experimental system for investigating the feasibility of using accessible Wi-Fi hardware for small-drone detection, localization, and movement estimation.
 
Our system uses Channel State Information (CSI), which describes characteristics of a wireless communication channel between a transmitter and receiver. Physical objects and movement within an environment can influence the propagation of wireless signals, producing measurable variations that may contain information about surrounding activity. By collecting and analyzing these measurements, we seek to determine whether distinguishable patterns associated with drone activity can be identified.
 
Our architecture integrates wireless measurement acquisition, data recording, validation, feature extraction, classification, and performance evaluation. We will use multiple compatible Wi-Fi receivers to collect CSI measurements, which we will process and analyze using labeled experimental datasets. We will evaluate the system using independent recordings to assess detection accuracy, false positives, missed detections, effective detection range, and the feasibility of position and movement estimation.
 
During CPSC 490, we establish the research, design, and preliminary experimental foundation for implementation in CPSC 491. The preliminary indoor experiments we conducted in November used four receivers and a movable metal reflector to investigate wireless measurement behavior under controlled conditions. These experiments give us an initial foundation for developing the acquisition and analysis pipeline before we conduct dedicated drone trials.
 
The expected outcome is a reproducible experimental prototype and a quantitative assessment of its sensing capabilities and limitations. We will additionally examine equipment cost, portability, and setup complexity relative to selected conventional radar systems. Through this investigation, we aim to establish whether accessible Wi-Fi infrastructure represents a technically viable and practically useful approach to small-drone sensing under defined experimental conditions.

 
## 1. Introduction
 
Small-drone detection is a sensing problem that requires the identification and interpretation of physical activity within a monitored environment. A detection system must determine whether an observed change corresponds to an actual target rather than unrelated movement, environmental variation, or interference. Beyond detecting the presence of a drone, more advanced sensing capabilities may provide information about its position and movement.
 
Although conventional radar represents an established approach to object detection, the practical suitability of a sensing system depends on more than its detection capabilities. Equipment requirements, deployment complexity, portability, operating conditions, and overall cost are also important considerations when evaluating a system for a particular application.
 
We propose Radar over WiFi to investigate whether accessible wireless communication hardware can serve as the foundation of an alternative experimental sensing platform. Rather than assuming that Wi-Fi can replace conventional radar, we examine whether wireless-channel measurements contain sufficient information to support meaningful drone detection and whether such an approach offers practical advantages within a controlled environment.
 
Our central research question is:
 
**Can Channel State Information obtained from accessible Wi-Fi hardware be used to reliably distinguish small-drone activity from other environmental conditions while supporting a practical and reproducible sensing system?**
 
Addressing this question requires an understanding of wireless signal behavior, measurement acquisition, data interpretation, experimental design, and system evaluation.
 
**Wireless Communication as a Sensing Mechanism**
 
Wi-Fi is primarily designed to facilitate wireless communication between electronic devices. During communication, a transmitter sends electromagnetic signals that propagate through the surrounding environment before reaching a receiver. These signals may travel directly between devices or follow additional propagation paths created by reflections from walls, objects, and other surfaces.

This phenomenon is known as multipath propagation. Because the characteristics of these propagation paths depend on the surrounding environment, changes in the environment can influence the signal received by a wireless device.
 
For example, a person walking through a room or an object moving between wireless devices may alter the combination of signals reaching a receiver. Although the primary purpose of these signals is communication, their measurable characteristics may also provide information about physical changes within the environment.
 
A useful analogy is the propagation of sound within a room. A listener receives both direct sound and reflections from surrounding surfaces. Moving an object within the room may change the resulting sound observed by the listener. Similarly, changes within a wireless environment can influence the characteristics of received radio signals.
 
We investigate whether these variations can be systematically measured and interpreted for drone-related sensing applications.
 
**Channel State Information**
 
Channel State Information, commonly referred to as CSI, describes characteristics of the wireless communication channel between a transmitter and receiver. Depending on the hardware and measurement platform, CSI can provide information associated with different frequency components and transmitter–receiver antenna combinations.
 
These measurements may include magnitude and phase information, allowing researchers to examine wireless-channel behavior at a more detailed level than basic network connectivity or overall signal-strength measurements.
 
The Linux 802.11n CSI Tool developed by Halperin and colleagues demonstrates how compatible wireless hardware can expose channel measurements for research and experimental analysis [1].
 
However, ordinary Wi-Fi connectivity does not guarantee access to CSI. Measurement availability depends on the hardware, firmware, drivers, and software configuration of the receiving device. Establishing a compatible and reproducible acquisition platform is therefore a fundamental requirement of our system.
 
For us, CSI is the primary source of experimental data. We will use multiple receivers to collect wireless-channel measurements that we record, process, and compare across different environmental conditions.
 
**Transforming Wireless Measurements into Meaningful Information**
 
Although CSI provides information about the wireless channel, it does not directly identify the objects responsible for observed changes. A recording contains numerical measurements rather than explicit descriptions of physical activity.
 
Consequently, our system must establish a relationship between observed wireless behavior and independently documented experimental conditions.
 
We will first organize recorded measurements into suitable time intervals and extract numerical features describing their behavior. Potential features include summaries of amplitude variation and changes in measurement characteristics over time.
 
Feature extraction provides a structured representation of the recorded data, allowing us to compare experimental conditions without examining every individual measurement manually.
 
Once we have acquired sufficient labeled recordings, we will investigate classification methods capable of identifying patterns associated with drone presence and non-drone activity.
 
Our experimental labels will describe the actual conditions under which measurements were collected. These conditions may include:
 
- An empty or stationary environment.
- Human movement within the test area.
- Drone activity within the test area.
- Wireless interference.
- Other documented environmental changes.
 
During development, we will use labeled recordings to investigate whether meaningful differences exist between these conditions. We will then evaluate the classifier using independent recordings excluded from model development.
 
Maintaining this separation is essential for determining whether the classifier learns characteristics associated with the intended target rather than characteristics unique to a particular recording session or equipment arrangement.
 
**Challenges Associated with Drone Detection**
 
The primary technical challenge of Radar over WiFi is target discrimination.
 
Wireless measurements may respond to numerous environmental changes, including human movement, object displacement, interference, and changes in equipment configuration. An observed variation in CSI is therefore insufficient, by itself, to establish the presence of a drone.
 
Our system must determine whether drone-related measurements exhibit characteristics that can be distinguished from relevant non-drone conditions.
 
To investigate this problem, we will incorporate controlled comparisons between target activity, background conditions, human movement, and interference into our experimental methodology. These comparisons will give us a basis for evaluating the reliability of our detection methods and identifying conditions that contribute to incorrect predictions.
 
We also distinguish between three related sensing capabilities:
 
| Capability          | Research Question                                                        |
| ------------------- | ------------------------------------------------------------------------ |
| Detection           | Is a drone present within the monitored environment?                     |
| Localization        | Where is the drone relative to a defined reference or coordinate system? |
| Movement estimation | How does the drone's position or movement change over time?              |
 
Drone detection is our initial classification task. Localization and movement estimation extend the investigation by examining whether measurements collected from multiple receivers can support additional spatial information.
 
Each capability requires an appropriate evaluation methodology. We can compare detection predictions with documented target presence, while localization and movement estimates require suitable reference positions or trajectories.
 
We will therefore assess each capability independently rather than assuming that successful drone detection automatically establishes accurate localization.
 
**Motivation and Practical Significance**
 
Small-drone detection matters when an operator needs to recognize an aircraft approaching an area where its presence could disrupt normal activities. The difficulty includes separating a small target from surrounding activity. A UK government research challenge identifies small size, low operating altitude, and background clutter as obstacles to detecting and identifying small unmanned aircraft. These characteristics motivate investigation of sensing methods that can provide useful evidence under clearly defined conditions. [6]
 
Existing approaches use different sources of information. A camera observes appearance, a microphone records sound, and radar examines radio reflections. Another approach monitors radio transmissions associated with the drone. A detector's usefulness depends partly on whether the information it needs is available. We focus on whether a drone's effect on a separate Wi-Fi measurement link can provide useful evidence of its presence.

This research direction has a direct precedent. The study _WiFi CSI Based Energy-Efficient Drone Detection_ investigates CSI variations associated with drone motion and considers interference, sampling rate, and energy consumption together. It establishes that CSI-based drone detection is an existing research area and that acquisition settings are part of the detection problem. [9]
 
Our motivation is to investigate this direction using our accessible receiver platform and a documented experimental workflow. This configuration lets us study acquisition, processing, and classification together. Preserving recordings and experimental context lets us investigate how changes in equipment arrangement or processing affect our conclusions.
 
We will assess practical value across the complete system. Equipment cost includes the router, receivers, antennas, computers, tripods, and cables. Portability includes what we must transport and arrange, while setup effort includes configuration and checks before recording. These measurements will help us establish whether the configuration is practical for repeated experiments.
 
Our contribution is a reproducible implementation and evaluation of the selected arrangement. We will identify which conditions produce useful predictions, which conditions cause errors, and what resources are needed to operate the system. This creates an engineering basis for deciding whether further development is justified, while keeping operational deployment outside the scope of our initial prototype.
 
**Overview of the Proposed System**
 
We organize Radar over WiFi as an experimental sensing pipeline that connects wireless measurement acquisition with data interpretation and performance evaluation.
 
Our workflow consists of the following stages:
 
1. **Measurement acquisition:** Compatible Wi-Fi receivers collect CSI measurements generated through wireless communication.

2. **Data recording:** Recording computers preserve raw measurements alongside information identifying the equipment, experimental conditions, and recording sessions.

3. **Data validation:** We examine recorded measurements for structural consistency, completeness, and suitability for subsequent analysis.

4. **Feature extraction:** We process raw measurements into numerical representations that describe relevant wireless-channel behavior.

5. **Classification and estimation:** We use analytical and machine-learning methods to investigate drone presence, localization, and movement estimation.

6. **Performance evaluation:** We use independent experimental recordings to assess prediction performance, detection errors, effective range, and system limitations.
 
This modular structure separates measurement collection from interpretation, allowing us to develop, test, and improve individual components independently.
 
It also supports reproducibility by ensuring that we can associate experimental results with documented configurations, recording conditions, and processing procedures.
 
**Preliminary Investigation and Project Scope**
 
We divide the development of Radar over WiFi between CPSC 490 and CPSC 491.
 
In CPSC 490 we focus on research, system design, experimental preparation, and preliminary investigations. These activities establish the technical and methodological foundation required for subsequent prototype development.
 
During November, we conducted preliminary indoor experiments using four Seeed Studio XIAO ESP32-S3 receivers, a Wi-Fi router, recording computers, and a movable metal reflector.
 
In these experiments we investigated wireless measurement behavior under several conditions, including environmental stillness, human movement, reflector movement, and simultaneous human and reflector movement. We used live monitoring and preliminary offline analysis to examine variations in the recorded measurements.
 
The reflector served as a mock target for investigating the measurement acquisition and analysis process in place of a real drone. These experiments gave us practical experience with the equipment and initial opportunities to examine wireless-channel behavior under controlled conditions.
 
We likely will need dedicated drone recordings to investigate our intended detection, localization, and range objectives.
 
In CPSC 491 we will build upon this foundation through further implementation, labeled data collection, classifier development, and experimental evaluation.
 
We initially limit the project to controlled experimental environments. Our conclusions will describe the performance of the selected hardware, software, and sensing configuration under the conditions we evaluated. Operational deployment and performance in untested environments remain outside the established scope of our initial prototype.
 
### 1.1 Related Work
 
Our work builds upon existing research in wireless-channel measurement, wireless sensing, machine learning, and CSI-based application development.
 
Previous research demonstrates that wireless communication signals can contain information beyond their intended communication purpose. However, obtaining wireless measurements, interpreting environmental activity, and establishing reliable target-specific detection represent separate technical challenges.

The following research and development platforms provide foundations for our system while informing our acquisition methods, analytical approach, and experimental requirements.

**Drone Detection Through Physical Radio Signatures**

Nguyen and colleagues developed Matthan, a system that examines physical motion signatures in a drone's own radio communication. Their implementation used a USRP B200 mini software-defined radio and a directional antenna. Experiments covered seven drone models and included comparisons with wireless devices carried by a person or moving vehicle. [7]

Matthan combined evidence associated with body shifting and vibration. In one evaluation using 600 ten-second segments at 50 meters, the authors reported 93.9% accuracy, 92.2% precision, and 95.6% recall when all six forms of evidence were included. These results describe that experimental configuration. [7]

Our lesson from Matthan is to test target-related features against realistic alternatives. However, Matthan receives the drone's transmissions, whereas our system measures a separate Wi-Fi link. Its hardware and reported distances cannot be adopted as expected results for our ESP32-S3 arrangement.

Source: [Matthan](https://people.cs.umass.edu/~phuc/papers/Drone_MobiSys_2017.pdf)

**Drone Detection Through Wi-Fi Traffic Analysis**

Bi, Xu, and Yang proposed a three-stage UAV-detection framework based on Wi-Fi traffic analysis and machine learning. Their method uses information from captured traffic, including packet-header fields, lengths, and timing, rather than interpreting environmental CSI disturbances. [8]

The reported results illustrate why evaluation conditions matter. Table 2 gives a detection probability of 0.9993 and a false-alarm ratio of zero in Scenario 1. In Scenario 4, detection probability remains 0.9941, but the false-alarm ratio rises to 0.1792 and the F-score falls to 0.8992. High detection probability therefore does not fully describe the detector's behavior. [8]

For us, this supports reporting missed detections and false detections separately. It also clarifies our scope: packet behavior and channel sensing are different sources of evidence. A traffic-analysis result does not establish recognition of a drone from its effect on our sensing link.

Source: [Low-cost UAV detection via WiFi traffic analysis and machine learning](https://doi.org/10.1038/s41598-023-47453-6)

**Drone Detection Using Wi-Fi CSI**

_WiFi CSI Based Energy-Efficient Drone Detection_, published in GLOBECOM 2025, directly investigates CSI-based drone detection. The authors propose reinforcement learning to select transmission channel, CSI sampling rate, and detection threshold while balancing detection performance and energy consumption. The publisher's abstract describes outdoor experiments involving two network interface cards, a Raspberry Pi, a laptop, a DJI Mavic 3, and interference, and reports improvement over a benchmark. [9]

This work motivates us to document sampling settings and test interference rather than treating acquisition as a fixed preliminary step. We use different receivers and have not adopted the study's reinforcement-learning method, so we must measure its performance independently. We use no numerical result from this paper here because the publisher abstract we inspected does not supply one.

Source: [WiFi CSI Based Energy-Efficient Drone Detection](https://doi.org/10.1109/GLOBECOM59602.2025.11432735)

**Wireless Channel Measurement and CSI Acquisition**

Halperin and colleagues developed the Linux 802.11n CSI Tool, which provides access to detailed wireless-channel measurements through compatible Intel 5300 wireless hardware, modified firmware, and Linux drivers [1].

The tool enables researchers to examine channel information associated with wireless communication, including magnitude and phase measurements. This provides a foundation for investigating how wireless-channel characteristics respond to different environmental conditions.

A particularly relevant contribution of this work is the establishment of a documented measurement acquisition platform. Wireless sensing depends on access to suitable measurements, and the ability to reproduce an acquisition configuration is essential for meaningful experimental comparisons.

However, the tool is designed around specific hardware and software requirements. Its acquisition procedures cannot automatically be transferred to every wireless device.

For our work, this research establishes several design considerations:

- The selected receiving hardware must expose suitable CSI measurements.
- Measurement formats and acquisition configurations must be documented.
- Our processing pipeline must remain compatible with the characteristics of the collected data.
- Experimental results must be associated with identifiable hardware and software configurations.

While the Linux 802.11n CSI Tool provides a foundation for channel measurement, we extend the investigation toward a project-specific sensing pipeline using our selected receiver platform and drone-related experimental conditions.

Source: [Linux 802.11n CSI Tool](https://dhalperi.github.io/linux-80211n-csitool/)

**Human Sensing and Pose Estimation Using Wi-Fi**

Geng's thesis [2] and the related research paper, _DensePose From WiFi_ [3], investigate the use of wireless signals to obtain information about human physical activity and body representation.

The research describes a neural-network-based approach that maps wireless phase and amplitude information to representations of human body surfaces.

This approach demonstrates an important distinction between conventional environmental-change detection and more advanced wireless sensing. Rather than simply determining whether a wireless signal has changed, the research investigates whether measurable wireless characteristics can be associated with structured physical information.

This concept is particularly relevant to us because we similarly seek to interpret wireless measurements using known experimental conditions.

The research supports the investigation of several methodological principles, including:

- Processing wireless measurements into representations suitable for analysis.
- Associating wireless measurements with known physical conditions.
- Developing models that learn relationships between measurements and intended outputs.
- Evaluating predictions against independently established reference information.

However, human-pose estimation and drone detection involve different physical targets, experimental conditions, and prediction objectives.

We adopt a narrower initial classification problem, investigating whether drone presence can be distinguished from specified non-drone conditions. We will investigate additional spatial capabilities through separate localization and movement-estimation objectives.

The relevance of DensePose From WiFi lies primarily in its demonstration of learned interpretation of wireless measurements rather than direct validation of drone sensing.

Source: [DensePose From WiFi](https://arxiv.org/abs/2301.00250)

**Beamforming Feedback and Identity Inference**

BFId investigates whether information contained within wireless beamforming feedback can support identity inference [4].

Beamforming feedback provides wireless devices with information associated with channel characteristics. The research examines whether such information can reveal characteristics related to individuals within a wireless environment.

This work contributes to the broader understanding that wireless communication information may contain patterns associated with physical entities and environmental conditions.

Its relevance to our work is target-specific inference. Both research directions examine whether wireless measurements contain distinguishable information that can be associated with an intended target or condition.

However, BFId utilizes a different source of wireless information and addresses a different prediction task. Its methods and reported performance therefore cannot be directly applied to CSI-based drone detection.

The research also highlights an important consideration for wireless sensing: measurements collected for environmental analysis may contain information associated with human activity.

We will address this consideration by documenting the purpose of our human-movement experiments and limiting collection to information necessary for evaluating the proposed sensing capabilities.

Source: [BFId Publication Record](https://publikationen.bibliothek.kit.edu/1000185756)

**Embedded CSI Acquisition Using ESP-CSI**

Espressif's ESP-CSI project provides software, examples, and development resources for implementing CSI-based applications on supported ESP hardware [10].

The project is particularly relevant to us because our preliminary experimental configuration uses ESP32-S3-based receiving devices.

ESP-CSI provides a practical development foundation for investigating measurement acquisition using compatible embedded wireless hardware. It also supports our broader objective of constructing a configurable experimental platform from accessible components.

Unlike research primarily concerned with demonstrating sensing or classification performance, ESP-CSI contributes to the implementation infrastructure required to obtain and process wireless measurements.

We build on this type of development foundation by adding our own project-specific requirements for:

- Receiver identification and configuration.
- Raw measurement preservation.
- Experimental session documentation.
- Data validation and preprocessing.
- Labeled dataset development.
- Drone-related classification and evaluation.

We must document our acquisition implementation with sufficient detail to reproduce the selected hardware configuration, software version, measurement format, and recording procedure.

Source: [Espressif ESP-CSI](https://github.com/espressif/esp-csi)

**Comparative Analysis of Existing Approaches**

The reviewed work contributes different forms of evidence. An acquisition tool makes measurements available, a sensing model interprets them, and a drone-detection experiment tests a particular target and configuration. The source of the signal is especially important: observing a drone's transmissions differs from observing its effect on a separate sensing link.

The comparison below separates these contributions so that we do not treat reported results as interchangeable.

| Existing Approach                  | Evidence or Contribution                        | Strength                                     | Limitation for Us                         | Design Implication                              |
| ---------------------------------- | ----------------------------------------------- | -------------------------------------------- | ----------------------------------------- | ----------------------------------------------- |
| Matthan [7]                        | Physical signatures in drone transmissions      | Tests other moving wireless devices          | Different signal source and SDR hardware  | Include realistic non-drone comparisons         |
| Wi-Fi traffic analysis [8]         | Packet and traffic information                  | Evaluates multiple operating scenarios       | Different evidence from environmental CSI | Report errors by experimental condition         |
| Energy-efficient CSI detection [9] | Adaptive CSI acquisition and detection          | Directly considers drones and interference   | Different receivers and processing method | Document acquisition settings                   |
| Linux 802.11n CSI Tool [1]         | Access to channel measurements                  | Documented acquisition platform              | Hardware-specific                         | Verify compatibility and data format            |
| Human-pose research [2], [3]       | Learned interpretation of wireless measurements | Investigates structured physical information | Human targets and outputs differ          | Establish reference information for each output |
| BFId [4]                           | Identity inference from wireless feedback       | Examines information beyond communication    | Different measurement source and task     | Document human-recording purposes               |
| Espressif ESP-CSI [10]             | Embedded acquisition resources                  | Practical implementation foundation          | Does not validate our detector            | Record exact firmware and configuration         |

**Research Position and Proposed Contribution**

The reviewed literature establishes that radio-based drone detection, including CSI-based detection, already exists. We therefore position the project as an experimental implementation and evaluation of our selected configuration. Our contribution will be evidence about the complete arrangement, including its measurements, processing, errors, and practical demands.

Our planned primary classifier has two outputs: drone and non-drone, consistent with Objective 2.2. Empty background and human movement are experimental conditions we use to evaluate those outputs. Interference can occur with either target state, so we will record it as an additional experimental factor when applicable. This distinction allows us to investigate performance when several influences occur together.

Three questions organize our investigation. First, can the receiver arrangement produce sufficiently consistent and documented measurements for repeatable analysis? Second, can the selected features distinguish drone activity in recordings excluded from model development? Third, how do errors and practical demands change across the tested conditions?

We will preserve raw recordings, labels, session identifiers, and processing settings so that we can trace results to their inputs. Our evaluation will separate recordings used for development from those reserved for assessment. We will assess position and movement estimates using their own reference information.

This approach connects the literature to concrete experimental responsibilities. We will establish which methods work for our arrangement, identify conditions that cause failures, and document the resources needed to reproduce the results. Those findings will provide an engineering basis for further development.

### 1.2 Problem Statements

Developing Radar over WiFi requires us to investigate three interconnected problems: reproducible wireless measurement acquisition, target discrimination and estimation, and system performance and practicality.

These problems establish the foundation for our goals, objectives, implementation approach, and evaluation methodology.

**P1. Reproducible Wireless Measurement Acquisition**

The reliability of a wireless sensing system depends on its ability to obtain consistent, identifiable, and usable measurements.

CSI acquisition is influenced by hardware compatibility, software configuration, receiver placement, environmental conditions, and recording procedures. Without a documented and reproducible acquisition process, observed differences between experimental recordings may result from inconsistencies in the measurement environment rather than the intended target activity.

We need an acquisition and validation pipeline capable of preserving raw wireless measurements alongside sufficient information about their experimental context.

The problem includes receiver configuration, measurement formats, timestamps, recording integrity, session documentation, and data-quality assessment.

To address it, we must establish repeatable acquisition procedures that let us reproduce experimental configurations, identify unsuitable recordings, and provide reliable inputs for subsequent analysis.

**Central problem:** How can we configure accessible Wi-Fi hardware to consistently acquire and preserve usable CSI measurements for controlled drone-sensing experiments?

**P2. Drone Discrimination, Localization, and Movement Estimation**

Wireless-channel measurements may be influenced by numerous physical and environmental conditions. Human movement, interference, object displacement, and drone activity can all contribute to changes in the recorded wireless signal.

The central analytical challenge is determining whether these measurements contain sufficiently distinguishable patterns to identify drone activity accurately.

We must investigate methods for transforming recorded CSI measurements into meaningful features and develop classification approaches capable of distinguishing drone-related activity from specified non-drone conditions.

Beyond detection, we will investigate whether measurements obtained from multiple receivers can support estimates of drone position and movement.

These additional capabilities require appropriate reference information, experimental labels, and independent evaluation procedures.

We will address this problem by developing and assessing analytical methods using controlled experimental recordings while identifying conditions that contribute to incorrect or unreliable predictions.

**Central problem:** Can recorded CSI measurements support reliable drone discrimination and provide meaningful information about drone position and movement?

**P3. System Performance and Practicality**

The successful implementation of a sensing prototype does not, by itself, establish that the resulting system is effective or practically useful.

We must systematically evaluate the detection accuracy, false-positive rate, missed-detection rate, effective range, equipment cost, portability, and setup complexity of our Wi-Fi sensing configuration.

We require an evaluation methodology that measures performance under documented experimental conditions and identifies limitations affecting its operation.

We will additionally investigate the practical characteristics of the complete system relative to selected conventional radar systems. These comparisons must consider differences in equipment requirements, intended applications, operating environments, and documented capabilities.

To do this, we need quantitative performance measurements, controlled distance experiments, equipment documentation, setup assessments, and appropriately sourced comparisons.

**Central problem:** Under what experimental conditions does our Wi-Fi sensing system provide useful performance, and what technical or practical limitations affect its viability?

**Relationship Between Problems, Goals, and Objectives**

The identified problems directly inform our goals and objectives. Each problem establishes a research requirement that we must address through implementation activities and measurable evidence.

| Problem Statement                                               | Associated Goals and Objectives | Required Evidence                                                                                                                             |
| --------------------------------------------------------------- | ------------------------------- | --------------------------------------------------------------------------------------------------------------------------------------------- |
| P1. Reproducible Wireless Measurement Acquisition               | Goal 1; Objectives 1.1–1.2      | Documented acquisition procedures, identifiable recordings, repeatable configurations, and data-quality reports                               |
| P2. Drone Discrimination, Localization, and Movement Estimation | Goal 2; Objectives 2.1–2.3      | Labeled experimental datasets, independent classification results, reference position and movement information, and prediction-error analysis |
| P3. System Performance and Practicality                         | Goal 3; Objectives 3.1–3.3      | Detection performance measurements, distance-based experiments, equipment inventory, setup assessments, and documented radar comparisons      |
| P4. Evaluation of Documentation                                 | Goal 4; Objectives 4.1–4.8      | Well formatted documentation, clearly understandable with no ambiguity, and a paper trail of our team's findings throughout the process       |

The three problems establish a progressive research framework. Reproducible measurements provide the foundation for reliable data interpretation, while successful implementation enables systematic evaluation of system capabilities and limitations.

Together, these problem statements define our technical direction for Radar over WiFi and establish the basis for the goals, objectives, system architecture, and experimental methodology presented in the following sections.

## 2. Goals and Objectives

### Goal 1: Build a Wi-Fi CSI sensing platform

**[[epic:#2]](https://github.com/sopper75/CPSC490-G19-TitanSecurity/issues/2).**

**Objective 1.1: Set up a Wi-Fi transmitter and receiver pair and demonstrate CSI frame capture.**  
We will document the equipment and configuration needed to reproduce the setup, and verify that the receiver captures CSI frames during a test recording. **[[story:#8]](https://github.com/sopper75/CPSC490-G19-TitanSecurity/issues/8).**

**Objective 1.2: Save CSI measurements to timestamped files and verify their data quality.**  
We will implement a recording process and check the saved measurements for missing or malformed records and timestamp consistency. We will document the checks and their results. **[[story:#13]](https://github.com/sopper75/CPSC490-G19-TitanSecurity/issues/13).**

### Goal 2: Detect drones and estimate their position and movement using Wi-Fi CSI

**[[epic:#3]](https://github.com/sopper75/CPSC490-G19-TitanSecurity/issues/3).**

**Objective 2.1: Collect labeled CSI datasets for drone activity, empty background, human movement, and interference conditions.**  
We will record the condition and equipment arrangement for each recording. We will document the amount of data collected for each condition and separate training and evaluation recordings. **[[story:#14]](https://github.com/sopper75/CPSC490-G19-TitanSecurity/issues/14).**

**Objective 2.2: Train and evaluate a classifier that distinguishes drone presence from non-drone conditions.**  
We will use the labeled datasets to develop the classifier and evaluate it on recordings excluded from training. We will report its predictions for drone activity, empty background, human movement, and interference conditions. **[[story:#15]](https://github.com/sopper75/CPSC490-G19-TitanSecurity/issues/15).**

**Objective 2.3: Implement and evaluate estimates of drone position and movement in a controlled test area.**  
We will compare the estimates with recorded reference positions and movements. We will report position error and how consistently the system identifies movement, including conditions where estimation fails. **[[story:#7]](https://github.com/sopper75/CPSC490-G19-TitanSecurity/issues/7).**

### Goal 3: Evaluate detection performance and practical trade-offs against conventional radar

**[[epic:#4]](https://github.com/sopper75/CPSC490-G19-TitanSecurity/issues/4).**

**Objective 3.1: Measure drone-detection accuracy, missed detections, and false detections on held-out test recordings.**  
We will report the evaluation results and define how we calculate each metric. We will present results separately for the tested conditions so that the effects of human movement and interference are visible. **[[story:#6]](https://github.com/sopper75/CPSC490-G19-TitanSecurity/issues/6).**

**Objective 3.2: Measure drone-detection performance at multiple distances to determine the effective detection range.**  
Before conducting the evaluation, we will define the distance reference, test arrangement, and criterion for successful detection. We will repeat trials at each tested distance and report the farthest tested distance that meets the criterion under those conditions. **[[story:#16]](https://github.com/sopper75/CPSC490-G19-TitanSecurity/issues/16).**

**Objective 3.3: Compare prototype cost, portability, and setup effort with selected conventional radar systems using documented evidence.**  
We will record the prototype's equipment cost, physical size, weight, and setup time. We will compare these measurements with available published information for the selected radar systems, identifying unavailable data and differences in capabilities or testing conditions. **[[story:#17]](https://github.com/sopper75/CPSC490-G19-TitanSecurity/issues/17).**

Our radar comparison is literature-based rather than a commitment to obtain radar equipment. We must confirm this scope. We will specify performance thresholds, trial counts, and test distances before final evaluation. If we use surrogate targets during development, we will identify them separately and will not present them as evidence of actual drone detection.

### Goal 4: Maintain clear team organization and documentation [[epic: #55]](https://github.com/sopper75/CPSC490-G19-TitanSecurity/issues/55)

**Objective 4.1: Define and document team roles and leadership designation.**  
We will record each team member's role and the designated team leader in the project README. **[[story:#56]](https://github.com/sopper75/CPSC490-G19-TitanSecurity/issues/56).**  

**Objective 4.2: Define different approaches considered and choosen approach.**
We will define the approaches we considered for achieving the stated goals, listing possible strategies and the reasoning that decided between them. **[[story:#67]](https://github.com/sopper75/CPSC490-G19-TitanSecurity/issues/67).**  

**Objective 4.3: Complete Sprint 2 Review.**  
We will complete the Sprint 2 review in `docs/sprint-reviews/sprint-2.md`, recording progress, velocity, carry-overs, and member contributions for Sprint 2. **[[story:#69]](https://github.com/sopper75/CPSC490-G19-TitanSecurity/issues/69).**  

**Objective 4.4: Release the end-of-Sprint-2 build to main.**   
We will merge the reviewed Sprint 2 work from develop into main through a release branch and tag it v0.2, so main holds the work we submitted for the sprint. **[[story:#73]](https://github.com/sopper75/CPSC490-G19-TitanSecurity/issues/73).**  

**Objective 4.5: Add documentation for project proposal for enviornment**  
We will write §4 environment of our proposal, describing the operating and testing environment, three per-epic specification summaries, and a design narrative. **[[story:#97]](https://github.com/sopper75/CPSC490-G19-TitanSecurity/issues/97).**  

**Objective 4.6: Fix skeleton structures within proposal.md, replacement with content**  
We will revise section 4 and fill out §5–§7 with content according to the skeleton guidelines. **[[story:#105]](https://github.com/sopper75/CPSC490-G19-TitanSecurity/issues/105).**  

**Objective 4.7: Prepare §0-§4 of proposal with revisions and updates**  
We will update sections 0–4 to match the new guidelines. The proposal should read well when converted into a docx file without the diagrams, with prose explicitly describing them. **[[story:#112]](https://github.com/sopper75/CPSC490-G19-TitanSecurity/issues/112).**  

**Objective 4.8: Add spacers to allow proper Pandoc conversion, adjust wording for consistent tone throughout Proposal**
Section 6 will receive an initial first draft, and Section 7 will receive revisions to ensure proper use of AI tools. The proposal should maintain a consistent tone with first person verbiage used to describe the team and their accomplishments. **[[story:123]](https://github.com/sopper75/CPSC490-G19-TitanSecurity/issues/123).** 
 

## 3. Proposed Approaches

Our approach consists of mounting Wifi antennas to tripods, connected to a mini microcontroller detecting CSI packets, and sending the packets received to two computers. These two computers jobs are to filter the packets for any traffic that is not needed. The computers will then send the filtered packets to a main processing computer, which then processes the CSI packets to detect for drone movement & detection.

We considered two alternatives. One was to have only computer filter the CSI packets to be sent for processing. This streamlines the process, and makes the test setup easier to configure. But this creates a single bottleneck, meaning if the packet rate increases, or all the antennas start sending traffic, could slow down the filtering or worse, shut down the pipeline if the computer is overwhelmed. Another was to use standard Wifi adapters to intercept traffic instead of the microcontrollers. These are more familar and more widely available, but usually it's signifcantly harder to capture CSI packets without specailized hardware, making it harder to configure the setup.

We chose two filtering computers feeding one processing computer, using the microcontroller modules, because this keeps each stage's workload manageable and gives us direct access to CSI. Exact implementation is described in §4.

## 4. Required Environment, Resources, and Planned Activities

### 4.1 Environment and resources

For the November indoor trial, we placed four Seeed Studio XIAO ESP32-S3 receivers with external antennas on tripods around the test area. The receivers collected Channel State Information (CSI) from Wi-Fi frames exchanged with a GL.iNet GL-MT3000 router over the 2.4 GHz band. The router provided the wireless connection, while the ESP32-S3 boards collected measurements from different positions around the testing area. Using multiple receivers allowed us to observe changes in the wireless channel from several locations rather than relying on a single receiver.

During the November trial, we used a movable metal reflector as a substitute target to compare measurements under four conditions: stillness, a person walking, reflector movement, and a person walking while the reflector moved. Stillness provided a baseline, while the other conditions introduced different types of movement into the testing area. Comparing these conditions allowed us to observe how individual and combined movement affected the wireless measurements. We used the reflector for initial experimentation and did not treat it as evidence of actual drone detection.

Two MacBooks each recorded data from two receivers through a USB hub. Each computer saved the raw readings locally so we could review and reanalyze the data after the trial. Keeping the original measurements allows us to apply different processing or analysis methods later without having to repeat the experiment.

The recording computers also sent summaries over an Ethernet switch to a third MacBook, which displayed one live graph per receiver. This computer served as the monitoring station and allowed the operator to observe incoming measurements during a trial. The wired connection between the three computers was separate from the router's wireless connection. This kept monitoring traffic off the 2.4 GHz channel being measured.

We built the receiver firmware in C using ESP-IDF 6.0.3 and Espressif's ESP-CSI router example. This provided a starting point for configuring the ESP32-S3 boards and collecting CSI measurements. We first tested a single receiver on Windows 11 before moving to the four-receiver setup on macOS.

On the recording computers, Python and pyserial handled communication with the ESP32-S3 boards through their USB connections. For offline analysis, we used NumPy to calculate signal amplitude variations and Matplotlib to plot those changes over time. These tools gave us an initial way to examine the collected measurements and compare the results from different testing conditions. The November graphs used these calculations directly; machine learning remains a later stage of the project. [task:#86](https://github.com/sopper75/CPSC490-G19-TitanSecurity/issues/86)

#### Testing environment

We conducted the November trial indoors under controlled conditions. We used the four testing conditions described above to observe how different types of movement affected the collected CSI measurements. These initial tests gave us a starting point for examining the wireless channel before moving on to more extensive drone-related testing.

Our future testing will include four conditions relevant to the drone detection requirements: drone activity, an empty background, human movement, and wireless interference. These conditions will allow us to compare measurements collected when a drone is present against measurements from other sources of activity. We will need actual drone testing before we can draw conclusions about the system's ability to detect drones.

We also plan to investigate the effective detection range of the system. These tests will examine how distance affects the collected measurements and whether the system can identify activity as the target moves farther away. We will document receiver height, antenna orientation, spacing, and target distance so that comparable trials use a consistent arrangement. We must establish specific testing distances, trial counts, and evaluation criteria before the range tests begin.

#### Environmental conditions and setup considerations

Because CSI reflects every path the signal takes from transmitter to receiver, anything that changes those paths changes the measurement. Indoors, walls, floors, furniture, and equipment create multipath reflections, so the same target can produce different readings in different rooms or at different positions within one room. These reflections can cause the signal to arrive at a receiver through several paths with different characteristics. When those paths change, the combined signal received by the ESP32-S3 boards can change as well. This makes the physical environment an important factor in collecting and interpreting CSI measurements.

The location and arrangement of objects in the testing area can also affect the measurements. For example, moving a piece of furniture or changing the position of equipment may alter the paths through which the signal travels. Even if the target and router remain in the same positions, changes to the surrounding environment could produce differences in the collected data. This is why we record the equipment arrangement and attempt to keep the setup consistent within groups of trials that we will compare. Documenting the environment makes it easier to determine whether differences between recordings may have been caused by changes in the setup rather than the target being tested.

Human movement is another important factor. A person is a larger and more reflective target than a small drone, which makes human movement both a likely source of false detections and an explicit test condition. A person walking through the testing area can interrupt or change the signal paths between the transmitter and receivers. These changes may produce variations in CSI that overlap with measurements collected during other types of movement. We must therefore include human movement in the evaluation rather than treat it as unrelated background activity. By collecting separate human-movement recordings, we can examine whether the system can distinguish this activity from drone-related measurements.

The 2.4 GHz band is shared with campus Wi-Fi networks, Bluetooth devices, and other equipment, whose traffic can add noise to the channel. Wireless activity from nearby devices may affect the measurements even when the target is not moving. This can make it difficult to determine whether a change in CSI came from the target or from unrelated wireless activity. We therefore record the channel used in each session and filter out frames that did not come from the test devices. We will also include wireless interference as a separate testing condition so that we can evaluate how outside wireless activity affects the collected data.

Antenna height, orientation, and spacing all affect signal strength, as do the distance between transmitter and receivers and whether the path between them is line-of-sight. The position and direction of each antenna can influence which signal paths reach a receiver and how strongly those paths are represented in the measurements. The spacing between receivers also matters because each receiver observes the environment from a different position. For that reason, we record the equipment arrangement with every session and hold it constant within any set of trials that we will compare. Recording the positions and orientations of the receivers will help us reproduce the setup and understand differences between experiments.

The distance and position of the transmitter are also important setup considerations. Changing the transmitter's location can change the paths through which the signal reaches the receivers. Similarly, changing the target's starting position or movement path may affect the measurements collected during a trial. Keeping these positions consistent during comparable tests will make it easier for us to evaluate the effect of a specific testing condition. When a test requires changing the distance or position of a target, we will record the new arrangement so that we can interpret the resulting measurements correctly.

Because two separate computers record the receivers, we need to align their clocks before we can combine recordings from different receivers. Each computer records its connected receivers independently, so differences between their clocks could cause measurements from the same event to appear at different times. Without consistent timestamps, it may be difficult to compare the readings from multiple receivers or determine how a signal changed as an object moved through the testing area. This is especially important for our later work on position and movement estimation. Timestamp consistency is therefore an important part of preparing recordings for combined analysis.

Outdoor sessions add wind, temperature changes, and nearby moving vehicles or vegetation as further sources of variation, and we will note these with each recording. Wind can move vegetation and other objects within the area, while nearby vehicles and people can introduce additional movement. Changes in temperature and other environmental conditions may also cause differences between sessions. These factors may introduce changes in the wireless channel that are unrelated to the drone being tested. Recording these conditions will help us identify possible environmental influences when comparing indoor and outdoor results.

To control for these effects, we plan to begin each session with a recording of the empty area as its baseline. This provides a reference for the wireless environment before we introduce the other testing conditions. Comparing later recordings against the baseline may help us identify changes associated with movement or interference. We will also store the condition label, session identifier, equipment arrangement, and channel alongside every timestamped recording. This information provides context for the measurements and helps ensure that we can trace recordings back to the conditions under which we collected them.

Consistent documentation is especially important as the project moves from the initial indoor trial to more extensive testing. If we collect recordings without documenting the equipment arrangement or testing conditions, it may be difficult for us to explain why two recordings produced different results. By keeping the session information with the raw measurements, we can compare experiments more reliably, identify possible sources of error, and separate recordings collected under different conditions. This will also support the creation of labeled datasets for later training and evaluation.[task:#99](https://github.com/sopper75/CPSC490-G19-TitanSecurity/issues/99)

#### Why these components were chosen

We selected each major item in the setup for a concrete reason tied to the sensing goals, not for convenience alone. We use the GL.iNet GL-MT3000 as the transmitter because it is a compact, configurable access point: we can set the network name, channel, and bandwidth and keep those settings fixed across sessions. A fixed transmitter reduces one source of session-to-session variation so changes in the recordings are more likely to reflect the test area than router reconfiguration.

We use the Seeed Studio XIAO ESP32-S3 boards with external antennas as receivers because we can build and version firmware with ESP-IDF and work from Espressif’s CSI-oriented examples. That path is more controllable than relying on commodity USB adapters, which often expose only packet-level information without full per-subcarrier CSI. External antennas on tripods let us set height and orientation and record those choices with each session.

Two recording MacBooks, each handling two receivers through a USB hub, spread capture load so four streams do not contend for a single host’s USB and disk bandwidth. Local saves on those machines preserve raw data for reanalysis. The Ethernet switch and third MacBook support live graphs without turning the display machine into a single point of failure for storage. The router stays on the wireless side of the experiment; the switch stays on the wired monitoring side, which keeps the sensing link separate from the operator’s monitoring network.

We used a movable metal reflector in the November trial as a surrogate target. It lets us exercise placement, labeling, and offline plots before dedicated drone flights. 

### 4.2 How data moves through the system

Our prototype is a pipeline. A signal enters at one end, is turned into stored and checked measurements in the middle, and leaves as datasets and quality reports that the drone-detection stage can consume. Each stage has a separate responsibility, beginning with the transmission of Wi-Fi signals and ending with the preparation of measurements for later analysis. We separate these stages to make the system easier to understand, test, and maintain. It also allows us to identify where a problem occurs if measurements are missing, incomplete, or inconsistent.

The process begins with the router transmitting Wi-Fi signals through the test environment. The ESP32-S3 receivers collect CSI from incoming frames and send the measurements to recording computers. The computers store the raw readings and provide summaries for live monitoring. After recording, the data is intended to pass through processing and validation before we organize it into datasets for the later drone-detection stage. Each stage builds on the work of the previous one. The quality of the final dataset depends on the signal being captured correctly, the measurements being recorded with the appropriate information, and the recordings being checked before we use them for further analysis.

**The signal source and the environment.** The process begins with the GL.iNet GL-MT3000 router providing the Wi-Fi connection used during testing. During the November indoor trial, the wireless communication took place over the 2.4 GHz band. As the signals travel through the testing area, they may reach the receivers directly or reflect off surrounding objects. Movement within the area can change these signal paths, which affects the CSI measurements collected by the receivers.

These changes are not necessarily caused by a drone. People walking, objects moving, equipment placement, and wireless interference can also affect the wireless channel. We must account for these other sources of variation when evaluating whether the collected measurements can distinguish drone activity from non-drone conditions.

The environment is therefore an important part of the sensing process. The measurements do not only contain information related to the target being tested. They can also reflect changes caused by people walking, objects moving, equipment placement, and wireless interference. For example, a person walking through the area may change the signal paths even when no drone is present. Similarly, wireless traffic from another device may affect the channel independently of any physical movement. We must account for these possible sources of change so that later analysis can distinguish drone activity from other conditions.

**Capturing the measurements.** The setup uses four Seeed Studio XIAO ESP32-S3 boards as recievers, each equipped with an external antenna and mounted on a tripod. Each board pings the router and records channel state information (CSI) from the frames it receives. CSI describes how the signal arrived at the receiver across different frequencies, which provides more detailed information than a single signal-strength number. These measurements give us information about changes in the wireless channel that may occur when objects move through the test area.

Using four receivers allows us to collect measurements from multiple positions around the testing area. Each receiver observes the wireless environment from its own location, so the measurements may vary depending on the receiver's position relative to the transmitter and the target. Comparing readings from multiple receivers may help us understand how a moving object affects the signal at different locations. This multi-receiver arrangement is also important for our later work on position and movement estimation, where measurements from different locations may provide additional information about the target's movement.

The firmware is written in C with ESP-IDF, based on Espressif's ESP-CSI router example. The firmware configures the receiver boards and handles the collection of CSI measurements from incoming Wi-Fi frames. Each board streams its readings over USB to a recording computer. The USB connection provides a direct way to transfer the collected measurements from each receiver to the computer responsible for recording them.

**Recording and tagging.**  The incoming measurements are saved locally on the two recording MacBooks, with each computer handling data from its assigned receivers. Keeping the raw readings allows us to revisit the collected data and apply different processing or analysis methods as the project develops. This is useful when comparing results, testing new approaches, or investigating unexpected measurements without having to repeat the original trial.

Each recording is intended to include information about the testing condition, session identifier, equipment arrangement, and Wi-Fi channel. These details provide context for the measurements and help us identify what was happening during each trial. For example, we need to distinguish recordings from human movement from recordings collected during drone activity or wireless interference. The labels and session information will also help us organize the data into separate groups for later training and evaluation.

Because two computers record data from different receivers, we must align their clocks before we combine the measurements. Otherwise, readings from the same event could have different timestamps, making it difficult to compare changes across receivers. Consistent timestamps will be especially important for later position and movement estimation.

**Live monitoring.** While recording, each MacBook also sends a summary of its data over an Ethernet switch to a third MacBook. That machine displays one live graph per receiver, so the operator can see during a trial whether each receiver is working and whether measurements are being received. Having a separate monitoring computer allows the operator to observe the incoming data without having to interrupt the recording process on the other two computers.

The graphs provide a visual representation of changes in signal amplitude over time. During a testing session, the operator can observe whether the measurements are changing as expected when a person or object moves through the area. The graphs can also help identify possible problems, such as a receiver that stops providing measurements or data that appears unusually inconsistent. However, the live graphs are intended for monitoring and initial observation. They do not independently determine whether the movement being observed is caused by a drone.

The wired network is separate from the router's wireless link, so monitoring traffic never competes with the signal being measured. The Ethernet switch connects the three computers and allows the recording computers to send summaries to the monitoring computer. Keeping this communication on a wired network reduces the amount of additional wireless traffic that monitoring introduces. This is important because we are measuring changes in a wireless channel, and unnecessary wireless activity could affect the same measurements we are collecting.

**Processing and analysis.**
After we collect measurements, we can examine the recorded data to identify changes in the wireless channel. During the November trial, we used NumPy to calculate signal amplitude variation and Matplotlib to plot those changes over time. These tools gave us an initial way to examine the measurements and compare the behavior of the receivers under different testing conditions.

The amplitude calculations helped us observe how the measurements changed during stillness, walking, reflector movement, and the combined movement condition. The plots provided a visual way to compare the readings and identify periods when the signal changed. This initial analysis was useful for examining the collected measurements, but it was not a completed drone-detection process. Changes in signal amplitude alone do not establish that a drone is present because other objects and environmental conditions can also affect the signal.
 
Our later processing work will build on the recorded measurements and prepare them for the drone-detection stage. This may involve organizing recordings by condition, applying our selected processing methods, and preparing separate training and evaluation datasets. Keeping the original readings available will allow us to compare the results of different processing approaches without losing the measurements collected during the original trials.
 
**Validation.** After recording, the data is intended to pass through a quality check. The check looks for missing or malformed records and for inconsistent timestamps. These checks are important because incomplete or incorrectly timed measurements could affect later analysis and make it difficult to compare recordings from different receivers. For example, missing records could leave gaps in the measurements, while inconsistent timestamps could make it difficult to determine whether readings from different receivers correspond to the same event.
 
The validation process is intended to identify these issues before we use recordings in later stages of the project. Data that passes becomes part of the validated dataset. A quality report describes what was found, including any records that failed a check. These reports provide the operator with information about the condition of the collected data and help identify recordings that may need additional attention.
  
Separating raw recordings, validated datasets, and reports means we can always trace a problem found late back to the original data. The raw recordings preserve what the receivers originally collected, the validated dataset contains measurements that pass the quality checks, and the report documents the results of the validation process. This separation also prevents recordings with known quality issues from being treated as reliable data without further review.
  
Validation is especially important before we use the data for training or evaluation. If a dataset contains incomplete recordings, incorrect labels, or timing problems, the results of later analysis may not accurately reflect the system's performance. We therefore intend to keep training recordings and evaluation recordings separate and to use recordings that have passed the appropriate checks. We keep the planned validation workflow described here separate from the validation functionality we have completed.
 
**Hand-off to detection.** The validated datasets are intended to be the input for the drone-detection stage. Keeping this hand-off separate ensures that the detection process uses recordings that have been checked and labeled rather than relying directly on unprocessed measurements. The sensing system is responsible for collecting the wireless measurements, recording the associated session information, and preparing the data for later use. The drone-detection stage is responsible for analyzing the prepared measurements and determining whether they are consistent with drone activity or non-drone conditions.
 
The detection stage will use the collected data to identify drone activity and distinguish it from other conditions, including empty background, human movement, and wireless interference. This distinction is important because we must evaluate whether the system can identify drone-related changes without incorrectly identifying other sources of movement or signal variation as drones. The labeled recordings will provide the information we need to compare the detection results against the actual conditions recorded during each session.
 
We will also evaluate position and movement estimation. This work will examine whether measurements from the receivers can provide useful information about a target's position and movement within the controlled testing area. We will need to compare the estimated results against recorded reference positions and movements to evaluate their accuracy. Detection and position estimation are later stages of the project and should not be confused with the capture and recording functionality established during the initial trial.
 
Keeping a clear boundary between sensing and detection allows us to evaluate the data collection process before depending on it for later analysis. If the sensing system does not collect consistent measurements or preserve the necessary session information, the detection stage may not have reliable data to work with. By treating data capture, recording, validation, and detection as separate stages, we can identify limitations in the sensing platform and address them before using the measurements to evaluate drone detection.
 
**Current status.** The November indoor trial included the capture, recording, and live display stages. The trial used four Seeed Studio XIAO ESP32-S3 receivers, a GL.iNet GL-MT3000 router, two recording MacBooks, and a third MacBook for monitoring. The receivers collected CSI measurements from the wireless signals, while the recording computers received and saved the incoming readings. The monitoring computer displayed live graphs so we could observe the measurements during testing.
 
Those graphs used NumPy to calculate signal amplitude variation and Matplotlib to plot it over time. We used these calculations to examine changes in the measurements under the four initial testing conditions. This gave us an initial way to study how the environment and moving objects affected the wireless channel. However, the results were limited to the equipment, indoor environment, and substitute-target conditions we used during the November trial. They should not be treated as completed evidence of actual drone detection.
 
Automated validation and full timestamped recording across all four receivers are planned work under Objectives 1.1 and 1.2, not completed functionality. The later stages involving labeled datasets, drone detection, position estimation, and performance evaluation will build on the capture and recording process as we complete those parts of the system. We will continue to evaluate the sensing approach under additional conditions, including actual drone activity, empty background, human movement, and wireless interference. These later tests will help us establish the capabilities and limitations of the system under the conditions included in our project scope.
 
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
 
Figure 1 shows the sensing system as a single process, with everything that crosses its boundary drawn as an arrow. It deliberately says nothing about what happens inside the system. Our purpose is to settle what goes in and what comes out before we add any internal detail. We can then check every later figure against these same inputs and outputs. Reading the figure from left to right, the Wi-Fi transmitter sends signals through the test environment, and the sensing system receives what arrives. The experiment operator and the drone detection pipeline sit on the right, as the two parties that receive the system's outputs. This keeps the scope of the project easy to state at a glance.
 
The signal enters first. The GL.iNet GL-MT3000 router acts as the transmitter at a fixed position, so its placement remains consistent from one session to the next. The signal crosses the test environment, where walls, furniture, people, and other objects reflect it along multiple paths. What reaches the receivers is affected by these reflections and changes in the environment. The sensing system uses Channel State Information (CSI) to measure how the wireless signal behaves as it travels between the transmitter and receivers. CSI provides information about the signal across different frequencies, allowing us to examine changes that may be caused by movement or objects in the environment. The operator also sends capture settings and session information into the system. The session information records the condition being tested and the equipment arrangement. We store both with each recording because we cannot reconstruct them reliably afterward.
 
Two things leave the system and go back to the experiment operator. The recording files hold the measurements with their timestamps and session information. The quality reports indicate whether those recordings are usable and list any records that failed a check. A third arrow, drawn dotted, carries validated recordings to the drone detection pipeline, and it is marked planned because that pipeline does not exist yet. In the November trial, the router supplied the signal, the four receivers measured it, and the operator viewed live graphs and kept raw recordings. We did not use the arrow to the detection pipeline in that trial, because classification remains a later stage. We are responsible for capture, recording, and validation, while the router, the room, and the people in it supply signals and disturbances but are not parts of the system. [issue #47]
 
Figure 2 opens the single process in Figure 1 into three smaller processes and three data stores, and it reads from top to bottom in the order a measurement is handled. The processes are numbered 1.0, 2.0, and 3.0, and the stores are labeled D1, D2, and D3. Everything starts at the wireless test environment, which supplies the received Wi-Fi signals that enter process 1.0. Those signals are what the router transmitted after the room, the people, and any other object have changed them. Process 1.0 captures the CSI measurements from the signals, using the capture settings that the experiment operator supplies. In the November trial, four Seeed Studio XIAO ESP32-S3 receivers performed this step, each extracting CSI from the frames it received over 2.4 GHz Wi-Fi. Each receiver streamed its readings over USB to a MacBook, which read them with Python and pyserial. The capture settings come from the operator because the same hardware can be configured in different ways, and a recording is only useful if we know the settings. The output of this process is a stream of CSI measurements that passes to process 2.0.
 
Process 2.0 adds timestamps and metadata to each CSI measurement. The timestamps come from the recording computer, and the metadata comes from the experiment information that the operator provides. That information includes the session identifier, the condition being tested, the equipment arrangement, and the Wi-Fi channel. We attach both at this stage because we cannot reconstruct them reliably after a session ends. Timestamps need particular care, because two separate computers recorded the receivers in November, so we must align their clocks before we can combine recordings from different receivers. The result is a set of timestamped records, which are written to D1, the raw CSI recordings. We never edit D1 after it is written, which keeps the original data available for any later analysis. This was the idea behind the November trial, where each MacBook saved its raw readings locally so we could analyze the trial again afterward. NumPy then calculated how much the signal amplitude varied, and Matplotlib plotted those variations over time.
 
Process 3.0 validates the data quality by reading the recorded measurements from D1. It checks each recording for missing or malformed records and for inconsistent timestamps. The output is split in two. Records that pass go to D2, the validated CSI dataset, as accepted records, and the findings go to D3, the quality reports, as validation results. D3 sends a quality report back to the experiment operator, so the operator can see whether a session produced usable data. A dotted arrow leaves D2 for the future drone detection pipeline, labeled as future classifier input, because no classifier exists yet. Keeping the three stores separate means we can always trace a problem found late back to the original recording. The November trial covered capture and local recording, so we used process 1.0 and part of 2.0. Automated validation, the validated dataset, the quality reports, and full timestamped recording across all four receivers are planned work under Objectives 1.1 and 1.2. [issue #47]
 
Figures 3 through 5 together describe how our components interact, following the order in which data moves through the system. As Figure 5 shows, a session begins when the experiment operator configures the router's network, channel, and bandwidth, then starts recording on the capture computers and enters the session's condition and equipment arrangement. The router transmits through the test area, and each ESP32-S3 receiver exchanges traffic with it and extracts CSI from the incoming frames. The drone, people, or objects in the area alter those frames before they arrive.
 
Each receiver streams its measurements over USB to a capture computer, which reads them with Python and pyserial. Two capture computers each serve two receivers through a USB hub. They save the raw readings locally, so we can reanalyze every trial, and forward a summary over a wired Ethernet switch to a third computer that displays one live graph per receiver. Sending these summaries over the wired network keeps recording traffic off the wireless channel being measured. A traffic filter then removes baseline traffic and frames from devices outside the test, and the remaining frames are written as timestamped recordings tagged with the session identifier. The validator checks each recording and returns counts of accepted and rejected records to the operator, and accepted recordings enter the validated dataset.
 
Figure 3 shows the main parts of the system and groups them by what they do, which gives four groups: the test environment, acquisition, processing, and analysis. Where Figures 1 and 2 follow the data, this figure follows the equipment. A reader can use it to see which piece of hardware or software does which job. The test environment holds the things the system is meant to sense, which are a drone, people, and other objects. We draw these as sources of disturbance and not as parts of the system. The acquisition group holds the equipment that sends and receives the signal. The GL.iNet GL-MT3000 router is the transmitter, and in the November trial it ran on 2.4 GHz.
 
Four Seeed Studio XIAO ESP32-S3 boards with external antennas on tripods are the receivers. Each board pings the router and extracts CSI from the frames it receives. Two MacBooks serve as capture computers, and each is connected to two receivers through a USB hub. A third MacBook displays one live graph per receiver, and it receives its summaries over a wired Ethernet switch that joins all three computers. The switch is separate from the router's wireless link, so monitoring traffic never competes with the signal being measured. We use several inexpensive receivers placed around the area rather than one specialized receiver. This gives the system multiple views of the same disturbance while keeping the cost and weight of the kit low.
 
The processing group holds the traffic filter, the timestamped recordings, and the validator. The filter removes baseline traffic and frames from devices outside the test, and the remaining frames are written as timestamped recordings tagged with the session identifier. The validator then checks each recording and passes only accepted records on to the validated dataset. The analysis group holds the drone detection pipeline from Epic #3 and the evaluation from Epic #4. We draw both as planned, because the classifier will consume labeled, validated recordings and the evaluation will score its predictions against the recorded conditions. The November trial built and ran the acquisition group and the local saving of raw readings, and our analysis used NumPy and Matplotlib on amplitude variation. We have not built the filter, the validator, and both analysis stages yet, so each group depends on the one before it and we cannot start the planned work until the earlier stages produce trustworthy data. [issue #65]
 
Figure 4 draws the system boundary around this sensing pipeline. The operator, the transmitter, and the test environment lie outside it and supply settings, signals, and disturbances. The drone detection pipeline sits downstream as a consumer of validated recordings. Within Figure 3, the acquisition and processing stages exist in their current form: the November trial produced live graphs and offline NumPy analysis of amplitude variation. The analysis stages are planned. The classifier we develop under Epic #3 will consume labeled, validated recordings, and the evaluation work under Epic #4 will score its predictions against the recorded conditions.

Several design decisions shaped this architecture. We use several inexpensive receivers placed around the area rather than one specialized receiver. This gives the system multiple views of the same disturbance while keeping the cost and weight of the kit low. We chose ESP32-S3 boards as receivers because the ALFA adapters' driver does not expose CSI. The alternatives we considered were patched OpenWrt firmware that extracts CSI on the MediaTek-based router, and packet-only sensing through the ALFA adapters in monitor mode. The first adds firmware risk, and the second gives a weaker signal than true CSI. We preserve raw recordings alongside processed versions so that we can apply later changes to filtering or validation to earlier trials without repeating them. [issue #65]

Figure 5 follows one recording session in time order, which makes it the figure to read first for anyone who has to run a session. The session begins when the experiment operator configures the router's network, channel, and bandwidth, so the signal matches earlier sessions. The operator then starts recording on the capture computers and enters the condition being tested and the equipment arrangement. Entering this information first matters because we store it with every recording and cannot reconstruct it reliably afterward. Once recording starts, the router transmits through the test area. A drone, a person, or an object in the area changes the frames before they arrive, and that change is what the system is meant to detect. Each ESP32-S3 receiver exchanges traffic with the router and extracts CSI from the incoming frames.

The receivers stream their measurements over USB to the capture computers, which read them with Python and pyserial. The two capture computers each serve two receivers through a USB hub. They save the raw readings locally and forward a summary over the Ethernet switch to the third computer, which displays one live graph per receiver. A traffic filter then removes baseline traffic and frames from devices outside the test. The remaining frames are written as timestamped recordings tagged with the session identifier. When the session ends, the operator asks the validator to check the recording. The validator reads the recording and returns the number of accepted and rejected records to the operator, along with any errors it found.

Only accepted records go forward, which keeps damaged data away from the later analysis. The last two steps send an accepted, labeled recording to the drone detection pipeline. The pipeline returns a drone-presence prediction to the operator. Those steps depend on Epic #3 and are not built yet. The November trial covered the first half of the sequence: configuring the router, transmitting, receiving, recording raw readings, and showing live graphs. Filtering, validation, and detection remain planned. [issue #65] 

The same narrative also fixes what the system is responsible for and what it is not. Capture, timestamping, local storage, and basic quality checks belong to the sensing path described above. Presence classification, position and movement estimates, and formal range or cost comparisons are downstream work: they consume validated recordings but are not required for a session to be considered successfully recorded. That split keeps our sprint work testable. We can finish and check a recording session before any classifier exists, and we can trace later model results back to a specific session identifier, equipment arrangement, and condition label.

Because two computers record different receivers, clock alignment between those hosts is part of the design, not an afterthought. If the clocks drift, frames that describe the same physical moment can be ordered incorrectly when we combine the four streams. We therefore expect the validation step to look for missing timestamps, large gaps, and inconsistent session tags, and to report how many records were accepted or rejected. Because we keep the raw files unchanged when those checks run, we can inspect a rejected batch without losing the original capture.

The diagrams in §4.3 are meant to be read with this narrative, not instead of it. Figure 1 and Figure 4 set the boundary of the sensing system. Figure 3 shows how the router, receivers, capture hosts, and planned detection path connect. Figure 2 and Figure 5 show the ordered steps inside a single session. None of those figures invent hardware beyond the November layout; they only make the responsibilities and sequence explicit so that we can check later changes to firmware, labeling, or evaluation against the same structure.

### 4.5 Specification and design documents

**Every specification and design document we write must be listed here** with the objective it serves. This section acts as the index of our project's technical detail. CI gate G9 checks for links to these documents.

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

The CSI Data Flow Design documents our proposed sensing subsystem through Level 0 and Level 1 diagrams. It identifies external inputs, measurement capture, timestamping, raw recording storage, validation, and the intended downstream detection pipeline. It also contains a high level architecture diagram showing how all parts of the system is connected, sequence diagram showing the structural view, and context diagram showing the workflow. Its editable Mermaid source and exported images are maintained in `docs/design/`.

We merged the Wi-Fi Sensing Specification through [PR #46](https://github.com/sopper75/CPSC490-G19-TitanSecurity/pull/46), the Drone Detection Specification through [PR #59](https://github.com/sopper75/CPSC490-G19-TitanSecurity/pull/59), and the Evaluation Specification through [PR #61](https://github.com/sopper75/CPSC490-G19-TitanSecurity/pull/61). We developed the design document under [issue #47](https://github.com/sopper75/CPSC490-G19-TitanSecurity/issues/47) and [issue #65](https://github.com/sopper75/CPSC490-G19-TitanSecurity/issues/65).

**Remaining documentation:** We must add other specifications and design documents to this index as we complete them. We should handle the repository's worked examples, `docs/specs/example-spec.md` and `docs/design/example-design.md`, according to the course repository instructions.

### 4.6 Planned activities: the work items

The goals and objectives are listed in §2 as epics and user stories. The following table links our supporting work items.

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

Sprint 3 builds the data and modeling foundation. We plan to finish the recording process so that CSI measurements are saved to timestamped files and checked for missing or malformed records (Objective 1.2), then use it to collect labeled datasets for drone activity, empty background, human movement, and interference conditions (Objective 2.1). We will train a classifier that separates drone presence from non-drone conditions and evaluate it on recordings held out from training (Objective 2.2). We will implement position and movement estimates and compare them against recorded reference positions in a controlled test area (Objective 2.3). We have merged the hardware and software setup description, the classifier training and evaluation plan, and an evaluation report for Objective 3.1. The Drone Detection and Evaluation specification text for §4 carries over from Sprint 2.

Sprint 4 turns the Sprint 3 results into our evaluation. We plan to measure detection accuracy, missed detections, and false detections on held-out recordings, reporting results separately for each tested condition (Objective 3.1). We will then repeat detection at multiple distances against a success criterion we define beforehand, to find the farthest tested distance that meets it (Objective 3.2). Finally, we will compare the prototype's cost, portability, and setup effort with published information for the selected conventional radar systems, noting unavailable data and differences in testing conditions (Objective 3.3). We will fix performance thresholds, trial counts, and test distances before final evaluation, and our results will describe only the equipment and conditions we actually tested.
 

## 5. Project Outcomes

When the project is finished, Radar over WiFi will [WHAT THE SYSTEM IS] that lets [TARGET USERS] [WHAT IT LETS THEM DO]. Our deliverables are [DELIVERABLE 1], [DELIVERABLE 2], [DELIVERABLE 3], and [DELIVERABLE 4], all kept in our GitHub repository ([REPO URL]) unless stated otherwise. [ONE OR TWO SENTENCES ON WHO RECEIVES WHICH DELIVERABLE AND HOW THEY WILL USE IT.]
 
Our prototype v0 is already in the repository. It demonstrates [THE THIN END-TO-END PATH v0 SHOWS]. It does not yet include [WHAT IS MISSING], but [WHAT IT PROVES ABOUT THE DESIGN]. To run it, [STEP 1], [STEP 2], and [STEP 3], then [WHAT TO DO TO SEE IT WORK]. Full instructions are in the repository's `README.md`.
 

## 6. Project Timeline

In CPSC 491 we will build the system in four phases over a 15-week semester. We finish and validate the recording pipeline first, then collect labeled data, then build and tune the classifier and position estimates, and spend the last weeks on evaluation and the final report. Each phase depends on the output of the one before it.

| Phase | Weeks | Focus |
|---|---|---|
| 1. Pipeline | 1-3 | Timestamped recording on all four receivers, clock alignment, automated validation |
| 2. Data collection | 4-7 | Labeled recordings for drone, empty background, human movement, and interference |
| 3. Modeling | 8-11 | Feature extraction, classifier, position and movement estimation |
| 4. Evaluation | 12-15 | Held-out evaluation, range tests, radar comparison, final report |

| Task (objective) | Milestone | Owner | Est. hours | Spring phase |
|---|---|---|---|---|
| Timestamped recording and validation (1.2) | Validator runs on all four receivers and a high quality report is written from it | sopper75 | 40 | 1 |
| Labeled dataset collection (2.1) | Recordings accounting for all four conditions, split it into training and withheld sets | Badtzi | 80 | 2 |
| Drone vs. non-drone classifier (2.2) | Trained classifier(s) scored on held-out recordings | 23jdo5 | 70 | 3 |
| Position and movement estimation (2.3) | Compare estimates with recorded reference positions | dappurs | 60 | 3 |
| Detection accuracy evaluation (3.1) | Accuracy, missed detections, and/or false detections reported per condition | dappurs | 40 | 4 |
| Detection range tests (3.2) | Furthest tested distance meets the success criteria | Zachary-Headley | 50 | 4 |
| Cost and portability comparison (3.3) | Compare prototype measurements with published radar data | 23jdo5 | 25 | 4 |
| **Total** | | | **365** | |

**Assumptions**

- **Sponsor availability:** RTX-2 is available for feedback at the end of Phases 2 and 4 to ensure we are on the right track.
- **Data access:** We have access to a drone (or stand-in object to mimic a drone) and a test site where we are permitted to fly it or conduct testing. We may need to obtain flight approval before Phase 2 begins.
- **Hardware / hosting:** We reuse the November hardware (four ESP32-S3 receivers, the GL-MT3000 router, and three laptops). We do not need all new equipment.
- **Team capacity:** Each of the five members should contribute approximately 6 hours per week, for roughly 450 hours total. We plan 365 and keep the rest as buffer.
- **Scope:** The radar comparison is literature based. The results may only describe the equipment and conditions we tested.
 
**Assumptions**
 
- **Sponsor availability:** Our project mentor from RTX is reachable by message online, and is receptive to questions and concerns.
- **Data access:** Data we create will be directly fed into analysis and evaluation.
- **Hardware / hosting:** We have accessible hardware when a testing environment session is conducted.
- **Team capacity:** We have obligations outside of this project, so we cannot full-time commit every week to it. We will spend a reasonable amount of time.
- **Scope:** Reasonable performance and identifying of a rough "zone" of a flying object's location within a testing space. Be able to segregate that object from background noise such as stray Wi-Fi signals, or individuals in the environment.
 

## 7. AI Usage

Throughout Fall 2026, we used AI tools. We used Claude (Anthropic) for proposal text and for help wording issues and pull requests. We used Claude and ChatGPT for code and scripts.

**Proposal text.** We wrote first drafts to §4.2 and consulted Claude for suggested edits to §4.1 and §4.2. Initially, this text saw 8% begin as AI-drafted text, but we rewrote it to ensure consistent tone and delivery throughout. Sections §2, §3, and §8 were written without AI drafting. We reviewed each passage against the system as built and the repository's specifications, and revised it where it did not match with assistance from Claude and ChatGPT. For example to adjust tone or to rephrase ambiguous language that can be difficult for non-technical readers to follow.

**Issues and pull requests.** Claude drafted the wording of 13 of our issue and pull request descriptions, including acceptance criteria and definitions of done. We edited these and are responsible for their accuracy. Commits containing AI-assisted work carry an `Assisted-by:` trailer.

**Code and scripts.** ChatGPT and Claude gave us assistance in the Python scripts that read and parse CSI data from the receivers. We also used ChatGPT to aid in troubleshooting and writing test cases so the programs would run smoothly under our test environment conditions. We used Claude as a second opinion where ChatGPT may have missed potential bugs, but we handled the majority of code-writing, and checked all of the output source code. Roughly 10% of the prototype code was AI-assisted. Our main test of this setup came in November, when we ran the programs in the test environment with the hardware in place.

**Other tools.** TODO

**Verification and responsibility.** We manually verify the output of AI models so that functionality is retained as debugging takes place. For prose, we make sure the AI follows our existing tone, proofread its drafts, and rewrite them in our own words. We remain responsible for the correctness of all content in this proposal and the prototype.
 

## 8. References

The following references are retained from our supplied draft. Their bibliographic details and support for the statements above require our verification; inclusion here does not certify that we have independently checked them.

[1] Halperin, D., Hu, W., Sheth, A., and Wetherall, D. “Tool Release: Gathering 802.11n Traces with Channel State Information.” _ACM SIGCOMM Computer Communication Review_, 41(1), p. 53, 2011. https://doi.org/10.1145/1925861.1925870

[2] Geng, J. _Dense Human Pose Estimation From WiFi_. Master's thesis, Carnegie Mellon University, Technical Report CMU-RI-TR-22-59, 2022. https://publications.ri.cmu.edu/dense-human-pose-estimation-from-wifi

[3] Geng, J., Huang, D., and De la Torre, F. _DensePose From WiFi_. arXiv:2301.00250. https://arxiv.org/abs/2301.00250.

[4] Todt, J., Morsbach, F., and Strufe, T. “BFId: Identity Inference Attacks Utilizing Beamforming Feedback Information.” _Proceedings of the 2025 ACM SIGSAC Conference on Computer and Communications Security_, pp. 2399–2413, 2025. https://doi.org/10.1145/3719027.3765062

[5] Mengdu. “ESP-CSI: DIY WiFi Human Presence Detection.” _Hackster.io_, January 15, 2026. https://www.hackster.io/limengdu0117/esp-csi-diy-wifi-human-presence-detection-f80508. Accessed October 4, 2026, as recorded in our draft.

[6] Defence and Security Accelerator. “Competition document: Countering Drones — Finding and neutralising small UAS threats.” _GOV.UK_. [Competition document](https://www.gov.uk/government/publications/countering-drones-finding-and-neutralising-small-uas-threats/competition-document-countering-drones-finding-and-neutralising-small-uas-threats). Accessed November 29, 2026.

[7] Nguyen, P., Truong, H., Ravindranathan, M., Nguyen, A., Han, R., and Vu, T. “Matthan: Drone Presence Detection by Identifying Physical Signatures in the Drone’s RF Communication.” _Proceedings of MobiSys ’17_, 2017. [https://doi.org/10.1145/3081333.3081354](https://doi.org/10.1145/3081333.3081354).

[8] Bi, L., Xu, Z.-X., and Yang, L. “Low-cost UAV detection via WiFi traffic analysis and machine learning.” _Scientific Reports_, 13, article 20892, 2023. [https://doi.org/10.1038/s41598-023-47453-6](https://doi.org/10.1038/s41598-023-47453-6).

[9] “WiFi CSI Based Energy-Efficient Drone Detection.” _GLOBECOM 2025 — IEEE Global Communications Conference_, 2025. [https://doi.org/10.1109/GLOBECOM59602.2025.11432735](https://doi.org/10.1109/GLOBECOM59602.2025.11432735).

[10] Espressif Systems. “ESP-CSI.” _GitHub_, project repository and documentation. [https://github.com/espressif/esp-csi](https://github.com/espressif/esp-csi). Accessed November 29, 2026.
