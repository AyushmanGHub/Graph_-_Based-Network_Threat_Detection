# **Graph-Based Network Threat Detection using GCN**

## Problem Statement

Modern network systems generate large volumes of traffic data in the form of communication between IP addresses. Traditional machine learning approaches treat each network flow independently, which makes it difficult to capture **relationships and structural patterns** in the data.

The problem addressed in this project is to build a system that can **detect network threats by modeling communication patterns between IPs**, instead of relying only on isolated flow statistics.


## Solution

This project uses a **Graph Neural Network (GCN)** to model network traffic as graphs.

* Each **IP address → node**
* Each **communication → edge**
* Traffic features such as **bytes and packets → edge attributes**

Network data is divided into time windows, and each window is converted into a graph.
The GCN learns **structural and relational patterns** from these graphs to detect suspicious behavior.



### Data Description

The dataset consists of **NetFlow-like network traffic logs**, where each row represents a communication between two IP addresses.

Features include:

* Source IP and Destination IP
* Number of bytes transferred
* Number of packets
* Label (Normal / Attack)

## Data Preparation

The following steps were performed:

* Combined inbound and outbound traffic:
  * `bytes = IN_BYTES + OUT_BYTES`
  * `packets = IN_PKTS + OUT_PKTS`
* Renamed columns for consistency
* Removed missing values
* Converted raw flows into **graph structures using time windows**

Each graph represents a **snapshot of network behavior**.

## Exploratory Data Analysis (EDA)

Basic analysis was performed to understand the dataset:

* Checked class distribution
* Visualized network graphs
* Observed structural differences between normal and attack traffic

<p align="center">
<img src="plots/LabelDistribution.png" width="700">
</p>


### Graph Visualization

Normal and attack graphs show different structural patterns in connectivity and communication intensity.

<p align="center">
<img src="plots/AttackAndNormalGraph.png" height = 300 width="800">
</p>


## Graph Construction

* Data is split into **fixed-size windows**
* Each window is converted into a graph:

  * Nodes = IP addresses
  * Edges = communication between IPs
* Multiple interactions are aggregated:

  * Edge weights = total bytes and packets
* Each graph is assigned a label using **majority voting**

## Model Architecture

### Graph Neural Network (GCN)

The GCN processes graph data using:

$$
H_1 = \sigma(A X W_1)
$$

$$
H_2 = A H_1 W_2
$$

$$
z = \frac{1}{n} \sum_{i=1}^{n} H_2[i]
$$

Where:

* (A) = adjacency matrix
* (X) = node feature matrix
* (z) = graph-level embedding


### Classifier

The graph embedding is passed to a feedforward network:

$$
z \rightarrow \text{MLP} \rightarrow \hat{y}
$$


## Baseline Model

A simple **MLP model** was used as a baseline by aggregating graph features into statistical vectors.

## Prediction Visualization

The model predictions are visualized using:

* Sample IP flows
* Graph structure
* Predicted probabilities
* Actual vs predicted labels

<p align="center">
<img src="plots/SamplePrediction.png" height =500 width="1000">
</p>


## Results and Conclusion

### Baseline (MLP)

* Achieved **high accuracy (~100%)**
* Failed to detect attacks:

  * Attack precision, recall, F1 = **0**
* Learned to predict only the majority class (Normal)

---

### Graph-Based Model (GCN)

* Captures **relationships between IPs**
* Learns **structural patterns in network traffic**
* Better suited for detecting **rare and complex attack behavior**

## Future Work

* Use richer node and edge features
* Apply temporal graph models
* Improve handling of class imbalance
* Deploy for real-time intrusion detection