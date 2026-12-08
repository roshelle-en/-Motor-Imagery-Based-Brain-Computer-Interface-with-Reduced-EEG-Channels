# Motor Imagery-Based Brain–Computer Interface with Reduced EEG Channels

## 1. Project Overview

This project focuses on developing a **Motor Imagery (MI)-based Brain–Computer Interface (BCI) using a reduced number of EEG channels**.

A Brain–Computer Interface enables communication between the human brain and an external system by analysing brain activity. In Motor Imagery-based BCI systems, users imagine performing specific movements without physically executing them. The corresponding brain activity is recorded using Electroencephalography (EEG) and processed to identify the imagined movement.

Conventional EEG-based BCI systems often rely on multiple electrodes to capture brain activity. However, using a large number of EEG channels can increase system complexity, electrode preparation time, computational requirements, and practical difficulties during real-time use.

The main objective of this project is to investigate how EEG channel reduction can be used to develop a more practical Motor Imagery-based BCI while maintaining reliable classification performance.

The project is carried out as the Final Year Project of **Group 24** at the Department of Electronic and Telecommunication Engineering, University of Moratuwa.

## 2. Project Objectives

The main objectives of this project are:

- Develop a Motor Imagery-based Brain–Computer Interface using EEG signals.
- Investigate methods for reducing the number of EEG channels required for Motor Imagery classification.
- Develop an EEG preprocessing pipeline to improve signal quality.
- Identify and reduce unwanted EEG artifacts.
- Investigate suitable channel selection and reduction techniques.
- Explore machine learning and deep learning approaches for Motor Imagery classification.
- Evaluate the performance of reduced-channel configurations against larger channel configurations.
- Work towards a system suitable for practical and real-time BCI applications.

## 3. Dataset

The project uses publicly available EEG datasets for development and evaluation.

### BCI Competition IV Dataset 2a

The BCI Competition IV Dataset 2a is one of the main datasets used in this project.

Key characteristics:

| Parameter | Description |
|---|---|
| EEG channels | 22 |
| Sampling frequency | 250 Hz |
| Motor Imagery classes | 4 |
| Classes | Left hand, Right hand, Feet, Tongue |
| Recording types | Training and Evaluation |

The dataset provides EEG recordings collected during different Motor Imagery tasks.

It is used to investigate EEG preprocessing, channel selection, and classification performance.

### Other Datasets

Additional datasets considered for research and experimentation include:

- BCI Competition IV Dataset 2b
- OpenBMI Dataset
- PhysioNet EEG Motor Movement/Imagery Dataset

These datasets provide opportunities to explore different channel configurations, recording conditions, and Motor Imagery classification tasks.

## 4. EEG Signal Preprocessing

EEG signals contain useful brain activity as well as unwanted components caused by eye movements, muscle activity, electrical interference, and other sources of noise.

Preprocessing is therefore an important stage before feature extraction and classification.

The preprocessing methods investigated in this project include:

### 4.1 Bandpass Filtering

Bandpass filtering is used to retain EEG frequency components relevant to Motor Imagery analysis while reducing unwanted frequencies.

The project investigates frequency ranges associated with Motor Imagery, particularly:

- **Mu rhythm:** 8–13 Hz
- **Beta rhythm:** 13–30 Hz

A wider 4–40 Hz bandpass range is also considered in the preprocessing pipeline.

### 4.2 Notch Filtering

A notch filter is used to suppress power-line interference.

For recordings affected by 50 Hz electrical interference, a 50 Hz notch filter can be applied.

### 4.3 Artifact Removal

EEG recordings may contain artifacts that affect the quality of the signals and the reliability of classification.

The project investigates automated artifact removal approaches, including:

- Independent Component Analysis (ICA)
- Artifact Subspace Reconstruction (ASR)
- Automated identification and removal of unwanted signal components

These methods are explored to reduce artifacts while preserving relevant neural activity.

### 4.4 Independent Component Analysis

Independent Component Analysis is a signal decomposition technique that separates multichannel EEG recordings into statistically independent components.

It can help identify components associated with unwanted activity, such as eye movement artifacts.

The project explores automated component identification and artifact removal approaches rather than relying entirely on manual component selection.

### 4.5 Artifact Subspace Reconstruction

Artifact Subspace Reconstruction is investigated as an approach for identifying and correcting high-amplitude artifacts in EEG recordings.

The method uses a calibration recording to estimate the characteristics of relatively clean EEG activity. Deviations from the estimated signal characteristics are then used to identify artifact-contaminated activity.

The selection of suitable calibration data and the effect of ASR parameters are important considerations during implementation.

## 5. EEG Channel Reduction

A major focus of this project is reducing the number of EEG channels required for Motor Imagery classification.

Using fewer electrodes could simplify the overall BCI setup and reduce the complexity of EEG acquisition.

The project investigates channel reduction approaches based on the information available across EEG channels.

Areas of investigation include:

- Channel correlation analysis.
- Comparison of EEG activity across different electrode locations.
- Identification of channels that provide useful Motor Imagery information.
- Evaluation of reduced-channel configurations.
- Comparison between reduced-channel and full-channel performance.

Different channel configurations, including 8-channel and 16-channel subsets, are considered in comparison with the original 22-channel configuration.

The objective is to identify a smaller channel configuration that retains useful information for Motor Imagery classification.

## 6. Feature Extraction and Classification

After preprocessing and channel reduction, EEG signals can be used for feature extraction and classification.

The project explores traditional machine learning approaches as well as deep learning architectures.

### 6.1 Traditional Machine Learning

Common approaches investigated for EEG Motor Imagery classification include:

- Common Spatial Patterns (CSP)
- Log-variance feature extraction
- Feature-based classification using machine learning models

CSP is a spatial filtering technique commonly used in Motor Imagery BCI systems. It aims to identify spatial patterns that distinguish between different Motor Imagery classes.

### 6.2 Deep Learning

Deep learning approaches are also explored to investigate their ability to learn relevant representations directly from EEG data.

Architectures and approaches of interest include:

- Deep Neural Networks (DNNs)
- EEGConformer
- Convolutional neural network-based EEG classification

The project also investigates the challenges of training models across multiple subjects and evaluating subject-specific performance.

## 7. Tools and Technologies

The project uses a combination of programming languages, signal processing libraries, and machine learning frameworks.

| Technology | Application |
|---|---|
| Python | Data processing and model development |
| MATLAB | EEG data handling and signal processing |
| MNE-Python | EEG analysis and preprocessing |
| NumPy | Numerical operations |
| SciPy | Signal processing and filtering |
| Scikit-learn | Machine learning and evaluation |
| PyTorch | Deep learning model development |
| TensorFlow | Deep learning experimentation |
| Kaggle | Dataset handling and model experimentation |
| OpenBCI Cyton | EEG acquisition hardware |

## 8. EEG Acquisition Hardware

The project also considers practical EEG acquisition using the **OpenBCI Cyton** board.

The hardware provides a platform for acquiring multichannel EEG signals and exploring the implementation of a reduced-channel BCI system.

The long-term objective is to investigate how the preprocessing and classification pipeline can be applied to acquired EEG signals in a practical BCI setup.

## 9. Evaluation

The performance of different preprocessing and channel configurations is evaluated to understand their effect on Motor Imagery classification.

The evaluation considers:

- Classification accuracy.
- Performance across different Motor Imagery classes.
- Comparison of full-channel and reduced-channel configurations.
- Effects of artifact removal on EEG signal characteristics.
- Subject-specific and cross-subject performance.
- The practical suitability of reduced-channel configurations.

The aim is not simply to reduce the number of electrodes, but to investigate the balance between channel count, signal quality, and classification performance.

## 10. Project Workflow

The overall research and development process follows these stages:

1. **Dataset Exploration** – Inspecting EEG datasets, recording structures, channel information, and Motor Imagery labels.
2. **Signal Preprocessing** – Applying filtering and investigating artifact removal techniques.
3. **Artifact Analysis** – Evaluating methods such as ICA and ASR.
4. **Channel Reduction** – Investigating channel relationships and selecting reduced-channel configurations.
5. **Feature Extraction** – Extracting useful spatial and statistical features from EEG signals.
6. **Model Development** – Exploring traditional machine learning and deep learning classification approaches.
7. **Performance Evaluation** – Comparing classification performance across different channel configurations.
8. **Hardware Exploration** – Investigating practical EEG acquisition using OpenBCI Cyton.

## 11. Expected Outcomes

The project aims to develop and evaluate a Motor Imagery-based BCI approach that requires fewer EEG channels than conventional configurations.

The expected outcomes include:

- A structured EEG preprocessing pipeline.
- Investigation of automated artifact removal methods.
- Identification of suitable reduced-channel configurations.
- Evaluation of traditional machine learning and deep learning approaches.
- Comparison of classification performance across different channel counts.
- Progress towards a practical reduced-channel EEG-based BCI system.

## 12. Project Information

| Detail | Information |
|---|---|
| Project | Final Year Project |
| Group | Group 24 |
| Title | Motor Imagery-Based Brain–Computer Interface with Reduced EEG Channels |
| University | University of Moratuwa |
| Department | Electronic and Telecommunication Engineering |
| EEG Hardware | OpenBCI Cyton |
| Main Dataset | BCI Competition IV Dataset 2a |

## 13. Acknowledgements

This project is carried out as part of the undergraduate research programme at the University of Moratuwa, under the supervision of:

- Dr. Pranjeevan Kulasingham
- Dr. Chamira Edussooriya

---

*This repository documents the research, experimentation, and development of a reduced-channel Motor Imagery-based Brain–Computer Interface.*
