# The-graduation-attack-defense-server
This project implements a practical Artificial Intelligence–based defense system against Distributed Denial of Service (DDoS) attacks. It is the implementation phase of a graduation project that explored anomaly-based DDoS detection from a theoretical perspective, with a focus on unsupervised machine learning.

A custom Python server was developed to act as the protected service. Incoming network traffic is captured and analyzed at the IP level, where packet-level records are aggregated into behavioral features such as packet count, average packet size, and session duration. These features are processed using an unsupervised Isolation Forest model, enabling detection of abnormal traffic patterns without relying on predefined attack signatures or labeled datasets.

When suspicious behavior is detected, the system automatically applies a controlled mitigation strategy by temporarily blocking anomalous IP addresses. Blocked IPs are stored in a persistent JSON file with a fixed expiration period, allowing the system to recover automatically and avoiding permanent disruption to legitimate clients.

The system is evaluated using both synthetic traffic and real network captures collected during controlled attack scenarios against the server. Experimental results demonstrate that the approach consistently highlights high-rate and bursty traffic sources that deviate from normal behavior. Overall, the project shows that a lightweight, unsupervised AI model can be effectively integrated into a realistic server-side DDoS defense workflow.
