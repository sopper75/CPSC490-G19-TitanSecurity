# Project Proposal: Radar over WiFi

**Department of Computer Science**

**CPSC 490 Undergraduate Seminar in Computer Science: Proposal for Capstone Project**

**Group G19, Titan Security** · Sponsor: RTX-2  
Authors: Do, Jonathan (23jdo5), Cao, Delvin (sopper75), Headley, Zachary (Zwach), Le, Alex (dappurs), Sisavath, Chase (Badtzi)  
Repository: https://github.com/sopper75/CPSC490-G19-TitanSecurity  
Semester: Fall 2026  
Original proposal date: October 4, 2026  
Final proposal revision date: December 20, 2026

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

Dedicated drone recordings will be required to evaluate our intended detection, localization, and range objectives.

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

Developing Radar over WiFi requires us to address four interconnected problems: reproducible wireless measurement acquisition, target discrimination and estimation, system performance and practicality, and project organization and documentation.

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

**P4. Project Organization and Documentation**

Developing an experimental sensing system requires coordination between team members, consistent documentation, and traceability between project requirements and implementation activities.

Without clearly defined responsibilities and documented technical decisions, individual contributions may become difficult to integrate, experimental procedures may be difficult to reproduce, and the relationship between project objectives and completed work may become unclear.

We must maintain documentation that describes our requirements, system architecture, experimental environment, implementation decisions, and development progress. This documentation must remain consistent with the current state of the project and distinguish completed activities from planned work.

We will use version control, GitHub issues, pull requests, sprint reviews, and technical specifications to maintain a record of project development. These practices will support collaboration, contribution tracking, technical review, and the transition from the proposal phase to implementation.

**Central problem:** How can we maintain clear project organization, reproducible technical documentation, and traceability throughout the development and evaluation of Radar over WiFi?

**Relationship Between Problems, Goals, and Objectives**

The identified problems directly inform our goals and objectives. Each problem establishes a research requirement that we must address through implementation activities and measurable evidence.

| Problem Statement                                               | Associated Goals and Objectives | Required Evidence                                                                                                                             |
| --------------------------------------------------------------- | ------------------------------- | --------------------------------------------------------------------------------------------------------------------------------------------- |
| P1. Reproducible Wireless Measurement Acquisition               | Goal 1; Objectives 1.1–1.2      | Documented acquisition procedures, identifiable recordings, repeatable configurations, and data-quality reports                               |
| P2. Drone Discrimination, Localization, and Movement Estimation | Goal 2; Objectives 2.1–2.3      | Labeled experimental datasets, independent classification results, reference position and movement information, and prediction-error analysis |
| P3. System Performance and Practicality                         | Goal 3; Objectives 3.1–3.3      | Detection performance measurements, distance-based experiments, equipment inventory, setup assessments, and documented radar comparisons      |
| P4. Project Organization and Documentation                                 | Goal 4; Objectives 4.1–4.8      | Well formatted documentation, clearly understandable with no ambiguity, and a paper trail of our team's findings throughout the process       |

The four problems establish a progressive research and development framework.Reproducible measurements provide the foundation for reliable data interpretation, while successful implementation enables systematic evaluation of system capabilities and limitations.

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

### Goal 4: Maintain clear team organization and documentation [[epic:#55]](https://github.com/sopper75/CPSC490-G19-TitanSecurity/issues/55)

**Objective 4.1: Define and document team roles and leadership designation.**  
We will record each team member's role and the designated team leader in the project README. **[[story:#56]](https://github.com/sopper75/CPSC490-G19-TitanSecurity/issues/56).**

**Objective 4.2: Document alternative approaches and justify the selected approach.**
We will define the approaches we considered for achieving the stated goals, listing possible strategies and the reasoning that decided between them. **[[story:#67]](https://github.com/sopper75/CPSC490-G19-TitanSecurity/issues/67).**

**Objective 4.3: Complete Sprint 2 Review.**  
We will complete the Sprint 2 review in `docs/sprint-reviews/sprint-2.md`, recording progress, velocity, carry-overs, and member contributions for Sprint 2. **[[story:#69]](https://github.com/sopper75/CPSC490-G19-TitanSecurity/issues/69).**

**Objective 4.4: Release the end-of-Sprint-2 build to main.**  
We will merge the reviewed Sprint 2 work from develop into main through a release branch and tag it v0.2, so main holds the work we submitted for the sprint. **[[story:#73]](https://github.com/sopper75/CPSC490-G19-TitanSecurity/issues/73).**

**Objective 4.5: Document the proposed system environment and technical design.**
We will write §4 environment of our proposal, describing the operating and testing environment, three per-epic specification summaries, and a design narrative. **[[story:#97]](https://github.com/sopper75/CPSC490-G19-TitanSecurity/issues/97).**

**Objective 4.6: Replace proposal skeleton sections with substantive project documentation.**
We will revise section 4 and fill out §5–§7 with content according to the skeleton guidelines. **[[story:#105]](https://github.com/sopper75/CPSC490-G19-TitanSecurity/issues/105).**

**Objective 4.7: Revise and update Sections 0–4 of the proposal.**
We will update sections 0–4 to match the new guidelines. The proposal should read well when converted into a docx file without the diagrams, with prose explicitly describing them. **[[story:#112]](https://github.com/sopper75/CPSC490-G19-TitanSecurity/issues/112).**

**Objective 4.8: Improve document conversion, formatting, and consistency throughout the proposal.**
Section 6 will receive an initial first draft, and Section 7 will receive revisions to ensure proper use of AI tools. The proposal should maintain a consistent tone with first person verbiage used to describe the team and their accomplishments. **[[story:#123]](https://github.com/sopper75/CPSC490-G19-TitanSecurity/issues/123).**

## 3. Proposed Approaches

We considered multiple approaches to implementing Radar over WiFi before selecting the architecture described in Section 4. Our decisions were influenced by hardware compatibility, measurement availability, processing requirements, equipment cost, reproducibility, and the experimental nature of the project.

Because our objective is to investigate the feasibility of Wi-Fi-based drone sensing, we selected an architecture that allows us to develop and evaluate individual components independently rather than committing to a complete detection system before establishing a reliable measurement platform.

### 3.1 Hardware acquisition alternatives

#### Approach A: Standard USB Wi-Fi adapters

One approach we considered was using standard USB Wi-Fi adapters to receive wireless traffic from the test environment.

USB Wi-Fi adapters are widely available and can be connected directly to conventional computers. Compatible adapters may support monitor mode, allowing us to observe wireless frames without relying exclusively on ordinary network communication.

However, capturing wireless frames does not necessarily provide access to detailed Channel State Information. CSI availability depends on the wireless chipset, firmware, drivers, and software configuration.

The ALFA adapters investigated during our preliminary research provided a possible foundation for packet-level wireless observation, but their existing software configuration did not provide the detailed CSI measurements required by our proposed sensing methodology.

This approach remains potentially useful for monitoring wireless traffic and investigating interference, but packet capture alone does not satisfy our primary CSI acquisition requirements.

#### Approach B: Router-based CSI acquisition

Another approach we considered was obtaining CSI directly through compatible router hardware and modified firmware.

A router-based acquisition platform could potentially combine wireless communication and measurement acquisition within a smaller number of devices. It could also provide greater control over network configuration and measurement collection if the required firmware support were available.

However, this approach introduces additional firmware development and compatibility requirements. Modifying the router's firmware could increase configuration complexity and make troubleshooting more difficult.

Because our project depends on obtaining reproducible measurements within a limited development schedule, we determined that this approach introduced additional uncertainty during the initial proposal phase.

#### Approach C: ESP32-S3-based CSI receivers

Our selected approach uses Seeed Studio XIAO ESP32-S3 boards with external antennas as the primary CSI receivers.

These devices provide a development platform supported by ESP-IDF and Espressif's CSI-oriented examples. This allows us to configure the receiver firmware, examine the measurement format, and modify acquisition behavior as our experimental requirements develop.

The boards are sufficiently compact to support multiple receiver positions around the experimental area. External antennas and tripods allow us to document and reproduce receiver placement, height, and orientation.

Using multiple receivers also allows us to investigate how measurements collected from different positions respond to the same environmental activity.

We selected this approach because it provides direct access to the type of wireless measurements required by our project while supporting a configurable and comparatively accessible experimental platform.

### 3.2 Data acquisition and processing architecture

We considered several approaches to distributing recording, processing, and monitoring responsibilities across the available computers.

#### Approach A: Centralized acquisition and processing

A centralized architecture would connect all receiver devices to a single computer responsible for recording, processing, visualization, and future detection.

This arrangement would simplify equipment configuration and reduce the number of computers required. Recording all measurements on one host could also reduce some of the clock-alignment challenges associated with independent recording computers.

However, the computer would need to manage multiple serial connections, concurrent recording operations, visualization, and potentially computationally intensive analysis.

As the measurement rate or processing workload increases, these responsibilities could compete for available computing resources. A failure of the centralized computer could also interrupt both recording and monitoring.

#### Approach B: Distributed acquisition with centralized monitoring

Our selected architecture distributes acquisition across two recording computers and uses a third computer for centralized monitoring.

Each recording computer receives measurements from two ESP32-S3 boards and preserves the raw readings locally. The recording computers also transmit measurement summaries over a wired Ethernet network to the monitoring computer.

The monitoring computer displays information from all four receivers, allowing the operator to observe the experimental session without directly interrupting the recording processes.

This architecture separates raw data preservation from live visualization. It also distributes the acquisition workload and allows recordings to remain available even if the monitoring application experiences a failure.

The primary disadvantages are the additional equipment requirements, network configuration, and the need to align timestamps across independent recording computers.

We selected this arrangement for the preliminary prototype because it provides a practical separation between acquisition and monitoring while allowing us to investigate measurements from multiple receivers.

### 3.3 Signal interpretation and detection alternatives

Obtaining CSI measurements does not independently establish the presence of a drone. We must also investigate methods for interpreting changes in the wireless channel.

#### Approach A: Threshold-based movement detection

A threshold-based approach would examine numerical characteristics of CSI measurements, such as amplitude variation, and identify intervals in which those characteristics exceed a defined threshold.

This method is relatively straightforward to implement and provides an interpretable baseline for examining environmental activity.

However, changes in CSI amplitude may be caused by human movement, reflector movement, interference, or other environmental changes. A threshold that identifies movement does not necessarily distinguish a drone from other sources of disturbance.

We therefore consider threshold-based analysis useful for preliminary investigation and comparison, but insufficient by itself to establish reliable drone discrimination.

#### Approach B: Feature-based machine learning

A feature-based machine-learning approach would transform recorded CSI measurements into numerical representations describing wireless-channel behavior.

These representations could include amplitude statistics, temporal variation, and other characteristics identified during experimental analysis.

Using labeled recordings, we would train candidate classifiers to distinguish drone presence from non-drone conditions and evaluate their predictions using independent recordings.

This approach provides a method for investigating relationships between multiple measurement characteristics rather than relying on a single threshold.

Its effectiveness depends on the quality, quantity, diversity, and labeling of the collected data. It also introduces additional requirements for feature selection, model evaluation, and prevention of data leakage between training and testing.

We plan to investigate this approach during CPSC 491.

#### Approach C: Multi-receiver spatial estimation

A multi-receiver approach would compare measurements obtained from different positions around the experimental area.

Differences in measurement behavior across receivers may provide information useful for investigating target position and movement.

However, the relationship between CSI variation and physical position is influenced by multipath propagation, receiver placement, environmental conditions, and timestamp consistency.

We therefore treat spatial estimation as a separate experimental objective rather than assuming that multiple receivers automatically provide accurate localization.

This approach will require independently documented reference positions and movement information before we can evaluate its effectiveness.

### 3.4 Comparison of considered approaches

| Approach | Primary advantage | Primary limitation | Project decision |
|---|---|---|---|
| Standard USB Wi-Fi adapters | Accessible hardware and packet-monitoring capabilities | Detailed CSI access is not guaranteed | Retain as a possible supporting tool |
| Router-based CSI acquisition | Potentially consolidated acquisition architecture | Firmware and compatibility uncertainty | Not selected for the initial prototype |
| ESP32-S3 CSI receivers | Configurable firmware and direct CSI acquisition | Requires embedded development and configuration | Selected |
| Centralized acquisition | Simpler equipment arrangement and timestamp coordination | Concentrates recording and processing responsibilities | Not selected for the initial prototype |
| Distributed acquisition | Separates recording and monitoring responsibilities | Additional equipment and synchronization requirements | Selected |
| Threshold-based analysis | Simple and interpretable preliminary analysis | Cannot independently distinguish drones from other movement | Preliminary baseline |
| Feature-based machine learning | Supports investigation of target-specific measurement patterns | Requires suitable labeled datasets and independent evaluation | Planned |
| Multi-receiver spatial estimation | Supports investigation of position and movement | Requires reference measurements and experimental validation | Planned |

### 3.5 Selected approach

Our selected approach combines ESP32-S3-based CSI acquisition, distributed recording, centralized live monitoring, and preliminary offline signal analysis.

During the proposal phase, this arrangement allows us to investigate wireless measurement acquisition and examine changes in CSI under controlled experimental conditions. The preliminary reflector experiments provide opportunities to evaluate the recording and visualization workflow without presenting surrogate-target observations as evidence of actual drone detection.

During CPSC 491, we will build upon this architecture by improving recording validation, collecting labeled experimental datasets, developing classification methods, and investigating position and movement estimation.

The final selection of analytical methods will depend on experimental evidence rather than assumptions about their effectiveness. We will evaluate candidate methods using independent recordings and document both successful results and limitations.

Our selected architecture balances technical feasibility, equipment accessibility, modularity, and reproducibility. It allows us to establish the sensing foundation before developing more advanced detection capabilities.

Section 4 describes the selected architecture, experimental environment, technical specifications, data flow, and preliminary prototype implementation in greater detail.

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

#### Software selection rationale

We selected ESP-IDF because it provides access to the ESP32-S3 hardware and supports the CSI acquisition functionality required by our sensing architecture. Using Espressif's existing CSI examples reduces the initial firmware development effort while allowing us to modify the acquisition behavior as our experimental requirements develop.

Python was selected for the host-side software because it supports rapid development, serial communication, networking, numerical processing, and visualization across multiple operating systems. This allows us to develop and modify experimental tools without introducing unnecessary platform-specific dependencies.

The pyserial library provides communication between the receiver boards and recording computers. NumPy supports numerical operations on CSI measurements, including amplitude calculations and statistical analysis. Matplotlib provides offline visualization, while Tkinter supports the lightweight live monitoring interface described in Section 4.8.

These tools allow us to separate firmware development, measurement acquisition, numerical analysis, and visualization into individual responsibilities. This modular approach is appropriate for an experimental system whose processing and detection methods may change as additional data becomes available.

Git and GitHub provide version control, contribution tracking, issue management, and collaborative review. Markdown and Pandoc support maintaining the proposal alongside the implementation while producing the required Word document for submission.

### 4.2 How data moves through the system

Our prototype is a pipeline. A signal enters at one end, is turned into stored and checked measurements in the middle, and leaves as datasets and quality reports that the drone-detection stage can consume. Each stage has a separate responsibility, beginning with the transmission of Wi-Fi signals and ending with the preparation of measurements for later analysis. We separate these stages to make the system easier to understand, test, and maintain. It also allows us to identify where a problem occurs if measurements are missing, incomplete, or inconsistent.

The process begins with the router transmitting Wi-Fi signals through the test environment. The ESP32-S3 receivers collect CSI from incoming frames and send the measurements to recording computers. The computers store the raw readings and provide summaries for live monitoring. After recording, the data is intended to pass through processing and validation before we organize it into datasets for the later drone-detection stage. Each stage builds on the work of the previous one. The quality of the final dataset depends on the signal being captured correctly, the measurements being recorded with the appropriate information, and the recordings being checked before we use them for further analysis.

**The signal source and the environment.** The process begins with the GL.iNet GL-MT3000 router providing the Wi-Fi connection used during testing. During the November indoor trial, the wireless communication took place over the 2.4 GHz band. As the signals travel through the testing area, they may reach the receivers directly or reflect off surrounding objects. Movement within the area can change these signal paths, which affects the CSI measurements collected by the receivers.

These changes are not necessarily caused by a drone. People walking, objects moving, equipment placement, and wireless interference can also affect the wireless channel. We must account for these other sources of variation when evaluating whether the collected measurements can distinguish drone activity from non-drone conditions.

The environment is therefore an important part of the sensing process. The measurements do not only contain information related to the target being tested. They can also reflect changes caused by people walking, objects moving, equipment placement, and wireless interference. For example, a person walking through the area may change the signal paths even when no drone is present. Similarly, wireless traffic from another device may affect the channel independently of any physical movement. We must account for these possible sources of change so that later analysis can distinguish drone activity from other conditions.

**Capturing the measurements.** The setup uses four Seeed Studio XIAO ESP32-S3 boards as receivers, each equipped with an external antenna and mounted on a tripod. Each board pings the router and records channel state information (CSI) from the frames it receives. CSI describes how the signal arrived at the receiver across different frequencies, which provides more detailed information than a single signal-strength number. These measurements give us information about changes in the wireless channel that may occur when objects move through the test area.

Using four receivers allows us to collect measurements from multiple positions around the testing area. Each receiver observes the wireless environment from its own location, so the measurements may vary depending on the receiver's position relative to the transmitter and the target. Comparing readings from multiple receivers may help us understand how a moving object affects the signal at different locations. This multi-receiver arrangement is also important for our later work on position and movement estimation, where measurements from different locations may provide additional information about the target's movement.

The firmware is written in C with ESP-IDF, based on Espressif's ESP-CSI router example. The firmware configures the receiver boards and handles the collection of CSI measurements from incoming Wi-Fi frames. Each board streams its readings over USB to a recording computer. The USB connection provides a direct way to transfer the collected measurements from each receiver to the computer responsible for recording them.

**Recording and tagging.** The incoming measurements are saved locally on the two recording MacBooks, with each computer handling data from its assigned receivers. Keeping the raw readings allows us to revisit the collected data and apply different processing or analysis methods as the project develops. This is useful when comparing results, testing new approaches, or investigating unexpected measurements without having to repeat the original trial.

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

_Supporting issues: [[task:#45]](https://github.com/sopper75/CPSC490-G19-TitanSecurity/issues/45), [[task:#47]](https://github.com/sopper75/CPSC490-G19-TitanSecurity/issues/47), [[task:#65]](https://github.com/sopper75/CPSC490-G19-TitanSecurity/issues/65)._

#### Proposed data model

The proposed data model organizes experimental information into related entities representing recording sessions, receiver devices, CSI measurements, validation results, and future detection predictions.

Separating these entities allows measurements to remain associated with their original experimental conditions throughout processing, training, and evaluation.

| Entity | Proposed attributes | Purpose |
|---|---|---|
| Recording Session | Session ID, start time, end time, condition label, wireless channel, environment description | Identifies an individual experimental session |
| Receiver | Receiver ID, device type, position, antenna height, antenna orientation | Identifies the source and placement of measurements |
| CSI Measurement | Measurement ID, session ID, receiver ID, timestamp, CSI values, measurement length | Preserves an individual wireless channel observation |
| Validation Result | Validation ID, session ID, receiver ID, accepted record count, rejected record count, error descriptions | Documents recording quality |
| Experimental Event | Event ID, session ID, timestamp, event label | Associates observed activities with recorded measurements |
| Detection Prediction | Prediction ID, session ID, observation interval, predicted class, confidence score when supported | Stores future classifier outputs |
| Reference Measurement | Reference ID, session ID, timestamp, target position, activity label | Provides independent information for evaluating predictions and spatial estimates |

A recording session may contain measurements from multiple receivers. Each receiver may contribute multiple measurements to a session, and each measurement must remain associated with its source receiver and session.

Validation results describe the quality of the recorded measurements. Experimental events identify changes in activity during a recording, while reference measurements provide independent information for evaluating future detection and position estimates.

The logical relationships are as follows:

- One recording session contains many CSI measurements.
- One receiver produces many CSI measurements.
- One recording session may contain multiple experimental events.
- One recording session may produce multiple validation results.
- One recording session may produce multiple detection predictions.
- One recording session may contain multiple reference measurements.

This model describes the intended organization of experimental data rather than a completed database implementation. During the proposal phase, measurements are primarily preserved in recording files and associated experimental artifacts. During CPSC 491, we will refine the storage formats and metadata structure as the acquisition and detection components develop.

The separation between raw measurements, experimental metadata, validation results, and predictions will support reproducibility and prevent processed results from replacing the original experimental evidence.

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

Two things leave the system and go back to the experiment operator. The recording files hold the measurements with their timestamps and session information. The quality reports indicate whether those recordings are usable and list any records that failed a check. A third arrow, drawn dotted, carries validated recordings to the drone detection pipeline, and it is marked planned because that pipeline does not exist yet. In the November trial, the router supplied the signal, the four receivers measured it, and the operator viewed live graphs and kept raw recordings. We did not use the arrow to the detection pipeline in that trial, because classification remains a later stage. We are responsible for capture, recording, and validation, while the router, the room, and the people in it supply signals and disturbances but are not parts of the system. [[task:#47]](https://github.com/sopper75/CPSC490-G19-TitanSecurity/issues/47)

Figure 2 opens the single process in Figure 1 into three smaller processes and three data stores, and it reads from top to bottom in the order a measurement is handled. The processes are numbered 1.0, 2.0, and 3.0, and the stores are labeled D1, D2, and D3. Everything starts at the wireless test environment, which supplies the received Wi-Fi signals that enter process 1.0. Those signals are what the router transmitted after the room, the people, and any other object have changed them. Process 1.0 captures the CSI measurements from the signals, using the capture settings that the experiment operator supplies. In the November trial, four Seeed Studio XIAO ESP32-S3 receivers performed this step, each extracting CSI from the frames it received over 2.4 GHz Wi-Fi. Each receiver streamed its readings over USB to a MacBook, which read them with Python and pyserial. The capture settings come from the operator because the same hardware can be configured in different ways, and a recording is only useful if we know the settings. The output of this process is a stream of CSI measurements that passes to process 2.0.

Process 2.0 adds timestamps and metadata to each CSI measurement. The timestamps come from the recording computer, and the metadata comes from the experiment information that the operator provides. That information includes the session identifier, the condition being tested, the equipment arrangement, and the Wi-Fi channel. We attach both at this stage because we cannot reconstruct them reliably after a session ends. Timestamps need particular care, because two separate computers recorded the receivers in November, so we must align their clocks before we can combine recordings from different receivers. The result is a set of timestamped records, which are written to D1, the raw CSI recordings. We never edit D1 after it is written, which keeps the original data available for any later analysis. This was the idea behind the November trial, where each MacBook saved its raw readings locally so we could analyze the trial again afterward. NumPy then calculated how much the signal amplitude varied, and Matplotlib plotted those variations over time.

Process 3.0 validates the data quality by reading the recorded measurements from D1. It checks each recording for missing or malformed records and for inconsistent timestamps. The output is split in two. Records that pass go to D2, the validated CSI dataset, as accepted records, and the findings go to D3, the quality reports, as validation results. D3 sends a quality report back to the experiment operator, so the operator can see whether a session produced usable data. A dotted arrow leaves D2 for the future drone detection pipeline, labeled as future classifier input, because no classifier exists yet. Keeping the three stores separate means we can always trace a problem found late back to the original recording. The November trial covered capture and local recording, so we used process 1.0 and part of 2.0. Automated validation, the validated dataset, the quality reports, and full timestamped recording across all four receivers are planned work under Objectives 1.1 and 1.2. [[task:#47]](https://github.com/sopper75/CPSC490-G19-TitanSecurity/issues/47)

Figures 3 through 5 together describe how our components interact, following the order in which data moves through the system. As Figure 5 shows, a session begins when the experiment operator configures the router's network, channel, and bandwidth, then starts recording on the capture computers and enters the session's condition and equipment arrangement. The router transmits through the test area, and each ESP32-S3 receiver exchanges traffic with it and extracts CSI from the incoming frames. The drone, people, or objects in the area alter those frames before they arrive.

Each receiver streams its measurements over USB to a capture computer, which reads them with Python and pyserial. Two capture computers each serve two receivers through a USB hub. They save the raw readings locally, so we can reanalyze every trial, and forward a summary over a wired Ethernet switch to a third computer that displays one live graph per receiver. Sending these summaries over the wired network keeps recording traffic off the wireless channel being measured. A traffic filter then removes baseline traffic and frames from devices outside the test, and the remaining frames are written as timestamped recordings tagged with the session identifier. The validator checks each recording and returns counts of accepted and rejected records to the operator, and accepted recordings enter the validated dataset.

Figure 3 shows the main parts of the system and groups them by what they do, which gives four groups: the test environment, acquisition, processing, and analysis. Where Figures 1 and 2 follow the data, this figure follows the equipment. A reader can use it to see which piece of hardware or software does which job. The test environment holds the things the system is meant to sense, which are a drone, people, and other objects. We draw these as sources of disturbance and not as parts of the system. The acquisition group holds the equipment that sends and receives the signal. The GL.iNet GL-MT3000 router is the transmitter, and in the November trial it ran on 2.4 GHz.

Four Seeed Studio XIAO ESP32-S3 boards with external antennas on tripods are the receivers. Each board pings the router and extracts CSI from the frames it receives. Two MacBooks serve as capture computers, and each is connected to two receivers through a USB hub. A third MacBook displays one live graph per receiver, and it receives its summaries over a wired Ethernet switch that joins all three computers. The switch is separate from the router's wireless link, so monitoring traffic never competes with the signal being measured. We use several inexpensive receivers placed around the area rather than one specialized receiver. This gives the system multiple views of the same disturbance while keeping the cost and weight of the kit low.

The processing group holds the traffic filter, the timestamped recordings, and the validator. The filter removes baseline traffic and frames from devices outside the test, and the remaining frames are written as timestamped recordings tagged with the session identifier. The validator then checks each recording and passes only accepted records on to the validated dataset. The analysis group holds the drone detection pipeline from Epic #3 and the evaluation from Epic #4. We draw both as planned, because the classifier will consume labeled, validated recordings and the evaluation will score its predictions against the recorded conditions. The November trial built and ran the acquisition group and the local saving of raw readings, and our analysis used NumPy and Matplotlib on amplitude variation. We have not built the filter, the validator, and both analysis stages yet, so each group depends on the one before it and we cannot start the planned work until the earlier stages produce trustworthy data. [[task:#65]](https://github.com/sopper75/CPSC490-G19-TitanSecurity/issues/65)

Figure 4 draws the system boundary around this sensing pipeline. The operator, the transmitter, and the test environment lie outside it and supply settings, signals, and disturbances. The drone detection pipeline sits downstream as a consumer of validated recordings. Within Figure 3, the acquisition and processing stages exist in their current form: the November trial produced live graphs and offline NumPy analysis of amplitude variation. The analysis stages are planned. The classifier we develop under Epic #3 will consume labeled, validated recordings, and the evaluation work under Epic #4 will score its predictions against the recorded conditions.

Several design decisions shaped this architecture. We use several inexpensive receivers placed around the area rather than one specialized receiver. This gives the system multiple views of the same disturbance while keeping the cost and weight of the kit low. We chose ESP32-S3 boards as receivers because the ALFA adapters' driver does not expose CSI. The alternatives we considered were patched OpenWrt firmware that extracts CSI on the MediaTek-based router, and packet-only sensing through the ALFA adapters in monitor mode. The first adds firmware risk, and the second gives a weaker signal than true CSI. We preserve raw recordings alongside processed versions so that we can apply later changes to filtering or validation to earlier trials without repeating them. [[task:#65]](https://github.com/sopper75/CPSC490-G19-TitanSecurity/issues/65)

Figure 5 follows one recording session in time order, which makes it the figure to read first for anyone who has to run a session. The session begins when the experiment operator configures the router's network, channel, and bandwidth, so the signal matches earlier sessions. The operator then starts recording on the capture computers and enters the condition being tested and the equipment arrangement. Entering this information first matters because we store it with every recording and cannot reconstruct it reliably afterward. Once recording starts, the router transmits through the test area. A drone, a person, or an object in the area changes the frames before they arrive, and that change is what the system is meant to detect. Each ESP32-S3 receiver exchanges traffic with the router and extracts CSI from the incoming frames.

The receivers stream their measurements over USB to the capture computers, which read them with Python and pyserial. The two capture computers each serve two receivers through a USB hub. They save the raw readings locally and forward a summary over the Ethernet switch to the third computer, which displays one live graph per receiver. A traffic filter then removes baseline traffic and frames from devices outside the test. The remaining frames are written as timestamped recordings tagged with the session identifier. When the session ends, the operator asks the validator to check the recording. The validator reads the recording and returns the number of accepted and rejected records to the operator, along with any errors it found.

Only accepted records go forward, which keeps damaged data away from the later analysis. The last two steps send an accepted, labeled recording to the drone detection pipeline. The pipeline returns a drone-presence prediction to the operator. Those steps depend on Epic #3 and are not built yet. The November trial covered the first half of the sequence: configuring the router, transmitting, receiving, recording raw readings, and showing live graphs. Filtering, validation, and detection remain planned. [[task:#65]](https://github.com/sopper75/CPSC490-G19-TitanSecurity/issues/65)

The same narrative also fixes what the system is responsible for and what it is not. Capture, timestamping, local storage, and basic quality checks belong to the sensing path described above. Presence classification, position and movement estimates, and formal range or cost comparisons are downstream work: they consume validated recordings but are not required for a session to be considered successfully recorded. That split keeps our sprint work testable. We can finish and check a recording session before any classifier exists, and we can trace later model results back to a specific session identifier, equipment arrangement, and condition label.

Because two computers record different receivers, clock alignment between those hosts is part of the design, not an afterthought. If the clocks drift, frames that describe the same physical moment can be ordered incorrectly when we combine the four streams. We therefore expect the validation step to look for missing timestamps, large gaps, and inconsistent session tags, and to report how many records were accepted or rejected. Because we keep the raw files unchanged when those checks run, we can inspect a rejected batch without losing the original capture.

The diagrams in §4.3 are meant to be read with this narrative, not instead of it. Figure 1 and Figure 4 set the boundary of the sensing system. Figure 3 shows how the router, receivers, capture hosts, and planned detection path connect. Figure 2 and Figure 5 show the ordered steps inside a single session. None of those figures invent hardware beyond the November layout; they only make the responsibilities and sequence explicit so that we can check later changes to firmware, labeling, or evaluation against the same structure.

### 4.5 Specification and design documents

We developed three technical specifications to establish the requirements, responsibilities, acceptance criteria, and limitations of our proposed sensing system. These specifications correspond to the three technical goals introduced in Section 2: Wi-Fi CSI sensing, drone detection and estimation, and system evaluation.

Each specification defines the intended behavior of its respective subsystem and establishes the evidence necessary to determine whether its objectives have been achieved. Together with our design documentation, these specifications provide the technical foundation for continued development during CPSC 491.

| Document | Kind | Objectives Covered | Issues |
|---|---|---|---|
| [Wi-Fi CSI Sensing Specification](../docs/specs/wifi-csi-sensing.md) | Specification | Objectives 1.1–1.2 | [task:#45](https://github.com/sopper75/CPSC490-G19-TitanSecurity/issues/45) |
| [CSI Data Flow Design](../docs/design/csi-data-flow.md) | Design | Objectives 1.1–1.2 and downstream system architecture | [task:#47](https://github.com/sopper75/CPSC490-G19-TitanSecurity/issues/47), [task:#65](https://github.com/sopper75/CPSC490-G19-TitanSecurity/issues/65) |
| [Drone Detection Specification](../docs/specs/drone-detection.md) | Specification | Objectives 2.1–2.3 | [task:#49](https://github.com/sopper75/CPSC490-G19-TitanSecurity/issues/49) |
| [Evaluation Specification](../docs/specs/evaluation.md) | Specification | Objectives 3.1–3.3 | [task:#50](https://github.com/sopper75/CPSC490-G19-TitanSecurity/issues/50) |

#### 4.5.1 Wi-Fi CSI sensing specification

**Purpose and scope**

The Wi-Fi CSI sensing subsystem establishes the measurement acquisition foundation of Radar over WiFi. Its primary responsibility is to collect, preserve, and validate wireless channel measurements that can subsequently be used for drone detection and movement analysis.

We require the subsystem to support repeatable experimental configurations, identifiable recording sessions, timestamped measurements, and documented data formats. The subsystem must also distinguish genuine CSI measurements from ordinary wireless packet metadata and synthetic test data.

Classifier development, position estimation, and final detection performance evaluation remain outside the responsibilities of this subsystem.

**Functional requirements**

The sensing subsystem must identify the transmitter, receivers, wireless channel, and acquisition method associated with each experiment. When compatible hardware receives supported wireless traffic, the acquisition software must preserve the available CSI measurements in their documented format.

Recorded measurements must include timestamps and sufficient information to associate them with an experimental session. The validation process must identify malformed records, missing fields, inconsistent timestamps, and unexpected measurement dimensions. Detected errors must be reported so that unsuitable recordings can be identified before further processing.

| Requirement IDs | Required functionality |
|---|---|
| FR-01–FR-04 | Equipment identification, CSI acquisition, measurement preservation, and source-type identification |
| FR-05–FR-06 | Timestamped recording and structured file storage |
| FR-07–FR-08 | Data-quality validation and error reporting |
| FR-09 | Experimental configuration and environmental documentation |

**Non-functional requirements**

We require the sensing subsystem to preserve original recordings when processed data is generated. Repeated validation of an unchanged recording should produce consistent results, and documented procedures should allow another team member to reproduce the acquisition and validation process.

The system must provide readable error messages and avoid exposing authentication credentials or private configuration information through the repository. Recording metadata must provide sufficient traceability to associate measurements with their original experimental conditions.

**Acceptance criteria**

We will consider Objective 1.1 satisfied when we demonstrate genuine CSI acquisition using documented transmitter and receiver configurations, inspect the resulting measurements, and provide instructions that another team member can follow to reproduce the capture procedure.

Objective 1.2 requires timestamped recording files, identifiable session metadata, successful loading of recorded measurements, detection of malformed records and timestamp inconsistencies, and a validation summary describing accepted and rejected measurements.

**Technical risks and open questions**

Hardware compatibility remains an important consideration because ordinary Wi-Fi packet capture does not necessarily provide access to detailed CSI measurements. Environmental interference, receiver placement, recording consistency, and differences between device clocks may also affect the usefulness of collected data.

Our preliminary experiments established an acquisition configuration using four XIAO ESP32-S3 devices. During CPSC 491, we will refine this configuration and investigate acceptable recording-quality thresholds, receiver placement, sampling consistency, and synchronization requirements. We will also evaluate the potential role of the ALFA AWUS036AXM adapters without assuming that their standard packet-capture capabilities provide full CSI.

The complete requirements and acceptance criteria are maintained in the [Wi-Fi CSI Sensing Specification](../docs/specs/wifi-csi-sensing.md). [task:#45](https://github.com/sopper75/CPSC490-G19-TitanSecurity/issues/45)

#### 4.5.2 Drone detection specification

**Purpose and scope**

The drone detection subsystem investigates whether wireless channel measurements can distinguish drone activity from other environmental conditions. It builds upon the validated recordings produced by the sensing subsystem and extends the system toward classification, position estimation, and movement estimation.

Its scope includes labeled dataset development, feature extraction, classifier training, independent classifier evaluation, and the investigation of spatial estimation methods within a controlled test environment.

Operational surveillance, unrestricted field deployment, and production-level reliability remain outside the scope of our proposed experimental system.

**Functional requirements**

The dataset must contain identifiable recordings describing drone activity, empty background conditions, human movement, and wireless interference. Each recording must preserve its experimental condition, equipment arrangement, session identifier, and measurement source.

We will separate complete recording sessions into training, validation, and final testing groups. Measurements collected by different receivers during the same session must remain in the same group to reduce the risk of information leakage between development and evaluation datasets.

The classifier must produce a prediction indicating drone presence or non-drone activity. Its evaluation must report predictions separately for the relevant experimental conditions.

The spatial estimation component must produce position and movement estimates that can be compared with independently recorded reference information. We will document estimation errors, movement consistency, and conditions under which reliable estimates cannot be produced.

| Requirement IDs | Required functionality |
|---|---|
| FR-01–FR-04 | Dataset labeling, recording inventory, session separation, and measurement-source identification |
| FR-05–FR-06 | Binary drone classification and condition-specific evaluation |
| FR-07–FR-09 | Position estimation, movement estimation, reference comparison, and failure reporting |

**Non-functional requirements**

Original recordings must remain available after labeling and preprocessing. Experimental conditions, equipment arrangements, model settings, and processing procedures must be documented sufficiently for another team member to reproduce the reported results.

We will distinguish recordings involving actual drones from recordings involving surrogate targets. Although surrogate targets are useful for developing and testing the processing pipeline, their results must not be presented as verified evidence of actual drone detection.

**Acceptance criteria**

Objective 2.1 requires a labeled dataset containing the specified experimental conditions, session identifiers, equipment information, and an inventory describing the amount of data collected. Training and evaluation recordings must remain independent at the session level.

Objective 2.2 requires a trained classifier evaluated using recordings excluded from training and model selection. The evaluation must report correct detections, missed detections, and false detections separately for the tested conditions. Model settings, dataset assignments, and execution instructions must be documented.

Objective 2.3 requires position and movement estimates derived from CSI recordings and compared with independently recorded reference measurements. The evaluation must report estimation errors, movement consistency, unsuccessful cases, and relevant limitations.

**Technical risks and open questions**

A change in CSI does not uniquely identify drone activity. Human movement, environmental changes, and wireless interference may produce similar disturbances. Consequently, we must investigate whether the selected features provide sufficient information to distinguish the intended target.

Additional decisions include the classifier architecture, required dataset size, feature representation, test-area dimensions, reference measurement procedures, and suitable methods for estimating position and movement.

Our current proof of concept provides preliminary signal analysis and visualization. The labeled drone dataset, trained classifier, and spatial estimation components remain planned development activities for CPSC 491.

The complete requirements and acceptance criteria are maintained in the [Drone Detection Specification](../docs/specs/drone-detection.md). [task:#49](https://github.com/sopper75/CPSC490-G19-TitanSecurity/issues/49)

#### 4.5.3 Evaluation specification

**Purpose and scope**

The evaluation subsystem establishes how we will measure the technical performance and practical characteristics of Radar over WiFi. Its purpose is to determine whether the completed experimental system provides useful drone detection capabilities under documented conditions.

The evaluation covers classification performance, effective detection range, equipment cost, portability, setup effort, and comparison with selected conventional radar systems.

Our comparison with conventional radar is literature-based. We do not assume access to operational radar equipment or claim that the proposed Wi-Fi sensing system provides equivalent capabilities.

**Functional requirements**

We will evaluate the classifier using held-out recording sessions that were excluded from training and model selection. The evaluation must report detection accuracy, missed detections, and false detections, together with definitions of the metrics and the experimental conditions associated with each result.

For effective-range testing, we will define the distance reference, equipment arrangement, tested distances, trial counts, and successful-detection criterion before conducting the final experiments. We will repeat trials at each distance and identify the farthest tested distance that satisfies the predefined criterion.

We will also document equipment cost, physical dimensions, weight, and setup time. These measurements will be compared with available published information for selected conventional radar systems, while identifying unavailable information and differences in system capabilities.

| Requirement IDs | Required functionality |
|---|---|
| FR-01–FR-03 | Detection metrics, metric definitions, and condition-specific reporting |
| FR-04–FR-06 | Controlled distance testing and effective-range determination |
| FR-07–FR-09 | Equipment assessment and documented radar comparison |

**Non-functional requirements**

We require evaluation results to remain traceable to their original recordings, experimental configurations, model settings, and measurement procedures.

Performance thresholds, trial counts, and test distances must be established before final testing to reduce the possibility of selecting criteria that favor previously observed results.

Published radar information must be appropriately cited, and another team member must be able to reproduce the reported calculations using the documented procedure.

**Acceptance criteria**

Objective 3.1 requires an evaluation report containing correct detections, missed detections, false detections, and correct non-drone predictions. The report must identify the dataset, classifier, evaluation unit, metric definitions, and tested conditions.

Objective 3.2 requires repeated drone-present and drone-absent trials at documented distances. The report must identify the farthest tested distance satisfying the predefined detection criterion, or explicitly state that none of the tested distances satisfied it.

Objective 3.3 requires a documented equipment inventory, cost assessment, physical measurements, setup-time measurements, and comparison with published information for selected radar systems. Missing information and differences in capabilities must be identified rather than estimated without supporting evidence.

**Technical risks and open questions**

Evaluation results may be affected by limited datasets, environmental variability, insufficient trial counts, and differences between controlled experiments and operational environments.

Published information about conventional radar systems may also be incomplete or based on substantially different testing conditions.

Before final evaluation, we must establish detection thresholds, trial counts, test distances, equipment cost boundaries, setup-time measurement procedures, and the conventional radar systems selected for comparison.

The current proposal establishes these evaluation requirements and procedures. Quantitative drone detection results, effective-range measurements, and final radar comparisons will be produced through subsequent experimental work.

The complete requirements and acceptance criteria are maintained in the [Evaluation Specification](../docs/specs/evaluation.md). [task:#50](https://github.com/sopper75/CPSC490-G19-TitanSecurity/issues/50)

#### 4.5.4 CSI data flow design

Our CSI Data Flow Design describes how measurements move through the proposed sensing architecture, from wireless acquisition to recording, validation, processing, visualization, and subsequent detection.

The Level 0 data flow diagram establishes the boundaries of the sensing subsystem and identifies its external inputs and outputs. The Level 1 diagram expands this representation into individual processing responsibilities, including measurement capture, timestamping, raw recording storage, validation, and downstream analysis.

The design documentation also contains a high-level architecture diagram describing the relationships between hardware and software components, a sequence diagram describing interactions between components, and a system context diagram identifying the relationships between the sensing system and its surrounding environment.

Separating acquisition, recording, processing, and interpretation allows us to develop and evaluate individual components without requiring every downstream capability to be completed simultaneously. This separation also allows us to preserve original recordings and repeat analytical experiments without necessarily repeating physical data collection.

The editable diagram sources and exported images are maintained in `docs/design/`. Additional design explanations and implementation details are provided in the surrounding subsections of Section 4.

The complete design documentation is available in the [CSI Data Flow Design](../docs/design/csi-data-flow.md). [task:#47](https://github.com/sopper75/CPSC490-G19-TitanSecurity/issues/47), [task:#65](https://github.com/sopper75/CPSC490-G19-TitanSecurity/issues/65)

#### 4.5.5 Relationship between specifications and implementation

The three technical specifications establish a progressive development structure. The sensing subsystem produces documented measurements, the detection subsystem interprets those measurements, and the evaluation subsystem determines the effectiveness and limitations of the resulting predictions.

| Subsystem | Primary input | Expected output |
|---|---|---|
| Wi-Fi CSI sensing | Wireless transmissions and experimental configuration | Timestamped and validated CSI recordings |
| Drone detection | Validated and labeled CSI recordings | Classification predictions and spatial estimates |
| Evaluation | Predictions, reference measurements, and equipment information | Performance metrics, range measurements, and practical comparisons |

This structure allows us to investigate technical feasibility incrementally. Successful measurement acquisition does not automatically establish reliable drone detection, and successful classification does not automatically establish accurate localization or practical superiority over conventional radar.

During CPSC 490, we established the specifications, designed the architecture, and conducted preliminary experiments to investigate the sensing and analysis pipeline. During CPSC 491, we will use these specifications to guide implementation, testing, and evaluation.

The documentation requirements completed during the proposal phase establish what the system is intended to achieve without presenting planned functionality as completed experimental results.

### 4.6 Planned activities: the work items

The goals and objectives established in Section 2 are divided into individual work items that support the research, design, documentation, prototyping, and evaluation of Radar over WiFi. These work items are tracked through GitHub issues and associated pull requests.

During CPSC 490, our activities primarily focused on establishing technical feasibility, developing system requirements, designing the proposed architecture, conducting preliminary experiments, and preparing the project proposal. Full system implementation and quantitative performance evaluation will continue during CPSC 491.

#### 4.6.1 Proposal development and project organization

Our initial activities established the project scope, identified relevant research, defined the problems addressed by the proposed system, and developed measurable goals and objectives.

These activities provided the foundation for subsequent technical decisions and ensured that our proposed implementation remained aligned with the project sponsor's expectations.

| Issue | Activity |
|---|---|
| [[task:#11]](https://github.com/sopper75/CPSC490-G19-TitanSecurity/issues/11) | Update proposal sections 0–2 |
| [[task:#20]](https://github.com/sopper75/CPSC490-G19-TitanSecurity/issues/20) | Correct proposal header and objective references |
| [[task:#23]](https://github.com/sopper75/CPSC490-G19-TitanSecurity/issues/23) | Update repository course files |
| [[task:#26]](https://github.com/sopper75/CPSC490-G19-TitanSecurity/issues/26) | Revise the abstract and introduction |
| [[task:#27]](https://github.com/sopper75/CPSC490-G19-TitanSecurity/issues/27) | Develop the related-work comparison |
| [[task:#28]](https://github.com/sopper75/CPSC490-G19-TitanSecurity/issues/28) | Define project problem statements |
| [[task:#29]](https://github.com/sopper75/CPSC490-G19-TitanSecurity/issues/29) | Develop project goals and objectives |
| [[task:#34]](https://github.com/sopper75/CPSC490-G19-TitanSecurity/issues/34) | Establish proposal work-item traceability |
| [[task:#53]](https://github.com/sopper75/CPSC490-G19-TitanSecurity/issues/53) | Resolve team leadership designation |
| [[task:#71]](https://github.com/sopper75/CPSC490-G19-TitanSecurity/issues/71) | Document Objective 4.3 |
| [[task:#75]](https://github.com/sopper75/CPSC490-G19-TitanSecurity/issues/75) | Document Objective 4.4 |
| [[task:#108]](https://github.com/sopper75/CPSC490-G19-TitanSecurity/issues/108) | Expand and revise proposal sections 0–1 |
| [[task:#116]](https://github.com/sopper75/CPSC490-G19-TitanSecurity/issues/116) | Incorporate additional project objectives |
| [[task:#127]](https://github.com/sopper75/CPSC490-G19-TitanSecurity/issues/127) | Finalize Sections 0–3 and ensure consistency with the technical design |

#### 4.6.2 Technical specifications and system design

Following the establishment of our project objectives, we developed specifications describing the intended behavior of the sensing, detection, and evaluation subsystems.

The specifications establish functional requirements, non-functional requirements, acceptance criteria, and technical limitations. Supporting design documents describe the relationships between hardware components, software modules, recording procedures, and downstream analytical processes.

| Issue | Activity |
|---|---|
| [[task:#45]](https://github.com/sopper75/CPSC490-G19-TitanSecurity/issues/45) | Develop the Wi-Fi CSI sensing specification |
| [[task:#47]](https://github.com/sopper75/CPSC490-G19-TitanSecurity/issues/47) | Create CSI data flow diagrams |
| [[task:#49]](https://github.com/sopper75/CPSC490-G19-TitanSecurity/issues/49) | Develop the drone detection specification |
| [[task:#50]](https://github.com/sopper75/CPSC490-G19-TitanSecurity/issues/50) | Develop the evaluation specification |
| [[task:#51]](https://github.com/sopper75/CPSC490-G19-TitanSecurity/issues/51) | Incorporate specifications into the proposal |
| [[task:#65]](https://github.com/sopper75/CPSC490-G19-TitanSecurity/issues/65) | Develop architecture, context, and sequence diagrams |
| [[task:#84]](https://github.com/sopper75/CPSC490-G19-TitanSecurity/issues/84) | Document the capture architecture decision |
| [[task:#93]](https://github.com/sopper75/CPSC490-G19-TitanSecurity/issues/93) | Update Section 4 specifications and diagrams |
| [[task:#110]](https://github.com/sopper75/CPSC490-G19-TitanSecurity/issues/110) | Expand the system design narrative |

These activities establish the technical requirements against which future implementation decisions will be evaluated. The specifications and design documents will remain reference materials throughout CPSC 491 and may be revised when experimental evidence identifies necessary changes.

#### 4.6.3 Experimental environment and prototype development

The prototype development activities investigate whether the selected hardware and software architecture can acquire and process Wi-Fi CSI measurements.

Our preliminary implementation focuses on wireless communication, measurement acquisition, recording, signal visualization, and offline analysis. These capabilities provide a foundation for subsequent classification and spatial estimation experiments.

| Issue | Activity |
|---|---|
| [[task:#39]](https://github.com/sopper75/CPSC490-G19-TitanSecurity/issues/39) | Verify and configure CSI capture equipment |
| [[task:#79]](https://github.com/sopper75/CPSC490-G19-TitanSecurity/issues/79) | Verify serial recording and replay integrity |
| [[task:#86]](https://github.com/sopper75/CPSC490-G19-TitanSecurity/issues/86) | Document hardware and software configuration |
| [[task:#98]](https://github.com/sopper75/CPSC490-G19-TitanSecurity/issues/98) | Document the experimental environment |
| [[task:#99]](https://github.com/sopper75/CPSC490-G19-TitanSecurity/issues/99) | Describe operating and testing environments |
| [[task:#101]](https://github.com/sopper75/CPSC490-G19-TitanSecurity/issues/101) | Implement preliminary CSI processing and event analysis |
| [[task:#106]](https://github.com/sopper75/CPSC490-G19-TitanSecurity/issues/106) | Revise environment and data flow documentation |
| [[task:#115]](https://github.com/sopper75/CPSC490-G19-TitanSecurity/issues/115) | Expand the environment and data flow narrative |
| [[task:#125]](https://github.com/sopper75/CPSC490-G19-TitanSecurity/issues/125) | Document prototype implementation and CSI processing |

The prototype is intended to reduce uncertainty surrounding measurement acquisition and signal processing before committing to a complete detection architecture. Observations from these preliminary experiments will inform hardware placement, recording procedures, feature selection, and future implementation decisions.

#### 4.6.4 Dataset preparation and detection methodology

The detection-related activities establish the procedures necessary to develop a classifier and investigate position and movement estimation.

These activities include defining recording labels, documenting experimental sessions, separating training and evaluation data, establishing reference measurements, and selecting appropriate analytical methods.

| Issue | Activity |
|---|---|
| [[task:#78]](https://github.com/sopper75/CPSC490-G19-TitanSecurity/issues/78) | Define the reference-position annotation sheet |
| [[task:#80]](https://github.com/sopper75/CPSC490-G19-TitanSecurity/issues/80) | Create a session manifest for labeled trials |
| [[task:#81]](https://github.com/sopper75/CPSC490-G19-TitanSecurity/issues/81) | Audit the recording-level evaluation split |
| [[task:#88]](https://github.com/sopper75/CPSC490-G19-TitanSecurity/issues/88) | Develop the classifier training and evaluation plan |

The completed detection system will require representative recordings collected under controlled conditions. During CPSC 491, we will use the established methodology to collect additional measurements, develop suitable features, train candidate classifiers, and evaluate their ability to distinguish drone activity from other environmental disturbances.

#### 4.6.5 Evaluation and comparative analysis

Our evaluation activities establish the methodology for determining whether the proposed system satisfies its technical objectives.

We will investigate classification performance, effective detection range, spatial estimation accuracy, equipment cost, portability, and setup effort. Evaluation procedures must distinguish preliminary observations from quantitative results obtained through controlled testing.

| Issue | Activity |
|---|---|
| [[task:#77]](https://github.com/sopper75/CPSC490-G19-TitanSecurity/issues/77) | Establish error reporting by held-out recording |
| [[task:#82]](https://github.com/sopper75/CPSC490-G19-TitanSecurity/issues/82) | Document distance and trial coverage |
| [[task:#83]](https://github.com/sopper75/CPSC490-G19-TitanSecurity/issues/83) | Develop the radar comparison evidence table |
| [[pr:#90]](https://github.com/sopper75/CPSC490-G19-TitanSecurity/pull/90) | Incorporate evaluation documentation for Objective 3.1 |

The evaluation documentation establishes how performance will be measured during the implementation phase. Completion of an evaluation plan or reporting template does not independently establish that the corresponding performance objective has been achieved.

#### 4.6.6 Repository maintenance and proposal integration

Throughout CPSC 490, we maintained the repository and integrated contributions from individual team members into the shared proposal.

Repository maintenance supports reproducibility, documentation consistency, contribution traceability, and the preparation of submission-ready artifacts.

| Issue | Activity |
|---|---|
| [[task:#37]](https://github.com/sopper75/CPSC490-G19-TitanSecurity/issues/37) | Update repository README information |
| [[task:#38]](https://github.com/sopper75/CPSC490-G19-TitanSecurity/issues/38) | Correct repository README revisions |
| [[task:#43]](https://github.com/sopper75/CPSC490-G19-TitanSecurity/issues/43) | Integrate updated team information into the release branch |
| [[task:#91]](https://github.com/sopper75/CPSC490-G19-TitanSecurity/issues/91) | Incorporate Sprint 3 and Sprint 4 work items |
| [[task:#109]](https://github.com/sopper75/CPSC490-G19-TitanSecurity/issues/109) | Revise the AI usage section |
| [[task:#119]](https://github.com/sopper75/CPSC490-G19-TitanSecurity/issues/119) | Replace outdated outcome and timeline templates |

#### 4.6.7 Development dependencies

The planned technical activities follow a dependency structure in which subsequent stages rely on evidence and artifacts produced by earlier stages.

| Development stage | Required foundation | Expected result |
|---|---|---|
| Requirements and design | Project scope and research | Technical specifications and architecture |
| Measurement acquisition | Compatible hardware and firmware | Recorded CSI measurements |
| Data preparation | Recorded measurements | Validated and labeled datasets |
| Detection development | Prepared datasets | Drone classification predictions |
| Spatial estimation | Multiple sensing observations and reference measurements | Position and movement estimates |
| System evaluation | Implemented detection and estimation components | Quantitative performance results |
| Final integration | Evaluated components | Documented experimental system |

During CPSC 490, we concentrated on requirements, architecture, measurement acquisition, preliminary analysis, and experimental planning. The remaining implementation activities will build upon these foundations during CPSC 491.

GitHub issues and associated pull requests provide traceability between these activities and their supporting artifacts. The acceptance criteria established in Section 2 and the technical specifications remain the basis for determining whether individual project objectives have been satisfied.

### 4.7 Remaining work

During CPSC 490, we established the project requirements, developed the proposed system architecture, configured experimental hardware, and investigated preliminary CSI acquisition and signal processing methods. These activities provide the foundation for continued development during CPSC 491.

Although the preliminary prototype demonstrates portions of the proposed sensing pipeline, additional implementation and experimental validation are necessary before the system can satisfy its complete technical objectives.

#### 4.7.1 Measurement acquisition and recording

We will refine the existing acquisition architecture to improve recording consistency, measurement quality, synchronization, and experimental reproducibility.

Remaining activities include improving automated recording validation, documenting experimental configurations, investigating receiver placement, and evaluating the compatibility of additional wireless adapters with the proposed sensing architecture.

#### 4.7.2 Dataset development

We will collect labeled CSI recordings representing drone activity, empty background conditions, human movement, and wireless interference.

Each recording session will include relevant experimental metadata, including equipment configuration, environmental conditions, target activity, and recording identifiers. We will establish independent training, validation, and testing groups before classifier evaluation.

#### 4.7.3 Drone detection and classification

We will investigate suitable signal-processing techniques, feature representations, and classification methods using the collected datasets.

Candidate classifiers will be trained and evaluated using independent recordings. Their performance will be assessed through documented detection metrics, including correct detections, missed detections, and false detections.

The final classifier selection will depend on experimental performance, computational requirements, and suitability for integration with the sensing architecture.

#### 4.7.4 Position and movement estimation

We will investigate whether measurements collected across multiple wireless sensing paths provide sufficient information to estimate target position and movement.

Controlled experiments will compare estimated positions and movement against independently recorded reference measurements. The resulting analysis will identify estimation errors, limitations, and environmental conditions that affect performance.

#### 4.7.5 System evaluation

Following implementation of the detection components, we will conduct controlled experiments to evaluate detection performance at multiple distances.

Detection thresholds, trial counts, and experimental conditions will be established before final evaluation. We will also assess equipment cost, portability, and setup effort and compare these characteristics with documented information about selected conventional radar systems.

The evaluation will report measured results and limitations without assuming that the proposed system provides capabilities equivalent to conventional radar.

#### 4.7.6 Integration and final documentation

The final implementation activities will integrate the acquisition, processing, detection, estimation, and visualization components into a documented experimental system.

We will expand automated testing, improve execution instructions, preserve relevant experimental artifacts, and prepare the final project report.

The detailed schedule, estimated work hours, milestones, and assumptions associated with these activities are presented in Section 6.

Completion of CPSC 490 establishes the technical and organizational foundation for these activities. CPSC 491 will focus on implementing the remaining capabilities, evaluating their effectiveness, and documenting the resulting experimental system.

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

## 5. Project Outcomes

When the project is finished, Radar over WiFi will be a documented experimental sensing system that uses Channel State Information from accessible Wi-Fi hardware to investigate small-drone detection under controlled conditions. It is not an operational radar product and is not intended for unsupervised field deployment. The primary audience is our team, our sponsor (RTX-2), and the course review committee. The finished work lets that audience inspect how CSI was collected, how sessions were labeled, how detection and range claims were tested, and where the approach succeeds or fails relative to cost, portability, and setup effort.

Our main deliverables are kept in the project GitHub repository (https://github.com/sopper75/CPSC490-G19-TitanSecurity) unless a file is marked otherwise:

1. **Technical documentation** — the project proposal, specifications under `docs/specs/`, and design material under `docs/design/`, including the CSI data-flow diagrams and architecture figures used in Section 4.
2. **Sensing and analysis prototype** — firmware and Python software under `prototype/` for CSI capture from the four Seeed Studio XIAO ESP32-S3 receivers, timestamped recording, data-quality checks, feature extraction, and offline event analysis.
3. **Experimental records** — session inventories, condition labels, equipment-arrangement notes, and any evaluation tables needed to reproduce detection, range, and comparison claims.
4. **Evaluation reports** — written results for detection accuracy, missed detections and false detections on held-out sessions (Objective 3.1), effective range under a predefined criterion (Objective 3.2), and cost, portability, and setup comparison against selected conventional radar systems (Objective 3.3).

The team uses the repository daily to build and review the system. The sponsor and course reviewers use the same materials to judge feasibility, limitations, and whether further development is justified. Nothing in these outcomes assumes that Wi-Fi CSI matches the performance of dedicated radar; the outcome is a measured answer under the conditions we actually test.

Our current prototype (v0) is already in the repository. It demonstrates the thin end-to-end path exercised in the November indoor trial: a fixed GL.iNet GL-MT3000 transmitter, four external-antenna receivers on tripods, USB capture on two recording hosts (two receivers per host), optional live amplitude graphs on a third machine over Ethernet, local timestamped saves, and offline scripts that parse CSI, compute amplitude features, and plot signal variation against documented experiment events (`features.py`, `event_analysis.py`). A movable metal reflector was used as a surrogate target so we could stress placement, labeling, and the measurement path before dedicated drone flights. That path proves that the selected hardware can produce repeatable CSI recordings and that the team can inspect those recordings without inventing a new acquisition stack for every trial.

v0 does not yet include a trained drone-presence classifier evaluated only on held-out sessions, automated completeness of every quality-check case, formal multi-distance drone range campaigns, or production packaging. Those items remain CPSC 491 work under Objectives 1.2, 2.1, 2.2, 2.3, 3.1, and 3.2. What v0 does establish is that the design in Section 4 is implementable on the November equipment, that surrogate and background conditions can be recorded with session metadata, and that later classification and evaluation can consume the same file formats and labels.

To run the current prototype, flash the ESP-IDF firmware to each XIAO receiver, connect the four receivers through the USB hubs to the two recording hosts, configure the GL-MT3000 to the fixed channel and bandwidth used for the session, start the capture process on each recording host, and confirm live graphs if the display host is connected. After the session, run the offline feature and event-analysis scripts on the saved recordings and confirm that session identifiers, condition labels, and timestamps are present. Full setup, firmware, and script commands are maintained in the repository `README.md` and the linked specification and design documents so a teammate can repeat the path without relying on undocumented local settings.

 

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

**What CPSC 490 already delivered versus what CPSC 491 must finish.**  
In Fall 2026 we locked the research question, wrote the specifications and design narrative, ran the November four-receiver indoor trial with a reflector surrogate, and landed a working capture-and-offline-analysis path in the repository. CPSC 491 does not restart that work. Phase 1 finishes recording and validation so every session is reproducible. Phase 2 turns that path into labeled datasets for drone, empty background, human movement, and interference. Phase 3 trains and scores the presence classifier and the position and movement estimates. Phase 4 measures held-out accuracy, effective range, and the literature-based cost and portability comparison, then closes the final report. If Phase 1 slips, labeled collection cannot stay honest; if Phase 2 is thin, model results in Phase 3 are not trustworthy.

**Dependencies between phases.**  
Phase 2 needs stable session identifiers, timestamps, and quality reports from Phase 1 so whole sessions can stay in either training or evaluation and never both. Phase 3 needs the inventory and train/holdout split from Phase 2 before any classifier is fit. Phase 4 uses only sessions and models held out from training, and it reuses the same equipment list and setup procedure documented in Section 4 so the radar comparison stays tied to what we actually operate. We treat a missed Phase 1 validator as a stop point: we do not collect “final” drone sets on a capture path that still drops clocks or corrupts labels.

**Review cadence and risk buffers.**  
We plan a short internal checkpoint at the end of each phase (weeks 3, 7, 11, and 15) against the milestone column in the task table. Sponsor check-ins are targeted after Phases 2 and 4, when there is new data or evaluation evidence to show. The hour estimates total 365 against about 450 available member-hours over 15 weeks; the gap is the buffer for flight approval delays, failed outdoor sessions, and re-recording. The largest schedule risks are site and flight permission for Phase 2 and insufficient volume or balance across the four conditions. Mitigations are early contact for site rules, keeping reflector sessions clearly labeled as surrogates only, and freezing metric definitions and test distances before Phase 4 runs so evaluation criteria are not rewritten after results are seen.

**How to read the task table.**  
Each row maps to a user-story objective from Section 2. The owner is the person accountable for the milestone, not the only person who may help. Estimated hours are planning figures for CPSC 491, not a claim that Fall work is zero. When a phase ends, the milestone should be demonstrable from the repository (scripts, recordings, or a short report) so the next phase does not depend on undocumented local state.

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
