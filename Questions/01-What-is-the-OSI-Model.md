# 01. What is the OSI Model?

## 📖 Definition

The **OSI (Open Systems Interconnection) Model** is a conceptual framework developed by the **International Organization for Standardization (ISO)** to standardize network communication. It describes how data travels between devices through seven distinct layers, each responsible for specific networking functions.

The OSI Model helps network engineers understand, design, troubleshoot, and maintain computer networks efficiently.

---

## 📚 The 7 Layers of the OSI Model

| Layer | Name | Data Unit | Primary Function |
|-------:|------|-----------|------------------|
| 7 | Application | Data | Provides network services to end-user applications |
| 6 | Presentation | Data | Data formatting, encryption, and compression |
| 5 | Session | Data | Establishes, manages, and terminates communication sessions |
| 4 | Transport | Segment | Reliable data delivery, segmentation, and flow control |
| 3 | Network | Packet | Logical addressing and routing (IP) |
| 2 | Data Link | Frame | Physical addressing (MAC) and error detection |
| 1 | Physical | Bits | Transmits raw bits through cables or wireless media |

---

## 🎯 Why is the OSI Model Important?

- Standardizes network communication.
- Makes troubleshooting easier by isolating problems to specific layers.
- Ensures compatibility between different networking vendors.
- Provides a common language for network engineers.
- Helps in designing scalable and reliable networks.

---

## 🌍 Real-World Example

When you open **https://github.com**:

- **Application Layer** → Your web browser sends an HTTPS request.
- **Presentation Layer** → Data is encrypted using TLS.
- **Session Layer** → Manages the communication session.
- **Transport Layer** → TCP ensures reliable delivery.
- **Network Layer** → IP routes packets to GitHub's server.
- **Data Link Layer** → Ethernet or Wi-Fi frames are created.
- **Physical Layer** → Bits travel through cables or wireless signals.

---

## 💡 Interview Tip

A common interview question is:

> **"Can you explain the OSI Model with an example?"**

Instead of simply listing the seven layers, explain the role of each layer and relate it to a real-world activity such as browsing a website or sending an email.

---

## 📝 Key Points to Remember

- The OSI Model has **7 layers**.
- It is a **reference model**, not a networking protocol.
- Each layer performs a specific function.
- It is widely used for learning, troubleshooting, and network design.
- Data Unit:
  - Layers 7–5 → **Data**
  - Layer 4 → **Segment**
  - Layer 3 → **Packet**
  - Layer 2 → **Frame**
  - Layer 1 → **Bits**

---

## ⭐ Quick Revision

| Layer | Keyword |
|--------|---------|
| Application | User Services |
| Presentation | Encryption |
| Session | Communication |
| Transport | Reliability |
| Network | Routing |
| Data Link | MAC Address |
| Physical | Cables & Signals |

---

## 📌 Next Question

➡️ **02. What is the Difference Between TCP and UDP?**

---

⭐ If you find this repository helpful, consider giving it a **Star** and follow for daily Network Engineer interview questions.
