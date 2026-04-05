---

```markdown
# Wireshark Network Analysis & Troubleshooting Project

## 📌 Overview
This project demonstrates practical network analysis and troubleshooting using Wireshark. The focus is on understanding real network behavior, identifying performance issues, and analyzing traffic patterns rather than offensive security techniques.

---

## 🎯 Objectives
- Capture and analyze live network traffic
- Understand how devices communicate over a network
- Identify performance issues and connectivity problems
- Demonstrate core networking knowledge for portfolio use

---

## 🛠️ Tools Used
- Wireshark
- Windows Command Prompt (ipconfig)

---

## 🔍 Key Skills Demonstrated
- Packet capture and filtering
- DNS traffic analysis
- HTTP vs HTTPS/TLS inspection
- TCP stream reconstruction
- Endpoint-specific traffic filtering
- Network performance analysis (IO Graphs)
- Conversation and endpoint analysis
- Troubleshooting connectivity and latency issues

---

## 📸 Project Walkthrough

### Step 1 — Capture Traffic
Captured live packets using the active network interface.


---

### Step 2 — Generate Traffic
Simulated real-world activity by browsing websites to create packet flow.


---

### Step 3 — DNS Analysis
Filtered DNS traffic using:
```

dns

```
Observed domain name resolution (queries and responses).
`

---

### Step 4 — HTTP/HTTPS & TLS Analysis
Filtered web traffic using:
```

http || tls

```
Analyzed secure communication and TLS handshake (Client Hello / Server Hello).



---

### Step 5 — Filter Traffic to Local Device
Used:
```

ip.addr == YOUR_IP

```
Focused analysis on traffic from a single endpoint.

---

### Step 6 — Follow TCP Stream
Reconstructed full client-server conversations using:
```

Follow → TCP Stream

```
Analyzed full session data flow.
`

---

### Step 7 — Conversation Analysis
Used:
```

Statistics → Conversations

```
Identified:
- Most active IPs
- Largest data transfers


---

### Step 8 — Network Performance (IO Graph)
Used:
```

Statistics → IO Graph

```
Visualized traffic spikes and bandwidth usage over time.

`

---

## 🧪 Troubleshooting Scenarios

### 🔥 Scenario 1 — Slow Website
Checked for:
- DNS delays
- TCP retransmissions

Filters used:
```

dns
tcp.analysis.retransmission

```

---

### 🔥 Scenario 2 — Connectivity Issue
Used:
```

icmp

```
Verified connectivity via echo request/reply (ping).

--

### 🔥 Scenario 3 — Top Talker Identification
Used:
```

Statistics → Endpoints

```
Identified the most active device on the network.


---

## 🧠 What This Project Demonstrates
This project highlights the ability to:
- Analyze real network traffic at multiple layers (DNS, TCP, TLS, ICMP)
- Troubleshoot performance and connectivity issues
- Interpret packet-level data and translate it into meaningful insights
- Use Wireshark effectively in a real-world networking scenario

---

## 🚀 Why This Matters
This project reflects practical, job-relevant networking skills used in:
- Network Engineering
- IT Support / Troubleshooting
- Cybersecurity & Threat Hunting
- SOC Analysis

---

