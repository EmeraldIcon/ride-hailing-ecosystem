# Multi-Tier Ride-Hailing & Public Safety Ecosystem

### **Project Overview**
This repository serves as a **technical architectural overview** of a production-ready ride-hailing platform. The system is engineered to handle real-time transportation logistics while integrating a first-of-its-kind **Security Interface for Law Enforcement** to ensure passenger and driver safety.

> **Note:** The core source code is proprietary. This documentation outlines the system design, tech stack, and engineering challenges solved during development.

---

### **The Triple-App Architecture**
The ecosystem consists of three distinct client applications communicating with a central real-time server:
1. **Passenger App:** Real-time booking, fare estimation, and secure payments via Paystack.
2. **Driver App:** Navigation via Mapbox, earnings tracking, and trip management.
3. **Law Enforcement Portal:** A specialized security interface for monitoring "Panic" signals and high-risk trip telemetry.

---

### **Core Tech Stack**
* **Backend:** Node.js (Express) - Scalable event-driven architecture.
* **Mobile:** React Native - Cross-platform deployment for iOS and Android.
* **Real-Time Comms:** **Agora SDK** (Audio) & **Socket.io** (Data).
* **Geospatial:** **Mapbox** & **Google Maps API** for precision routing.
* **DevOps:** Docker, Cloudflare, and Dokploy for CI/CD.

---

### **Engineering Highlights**
* **Low-Latency Geo-Tracking:** Optimized Socket.io streams to balance location accuracy with mobile battery life.
* **The "Security Bridge":** An instantaneous interrupt system linking passenger panic triggers to a secure Law Enforcement dashboard.
* **In-App VoIP:** Encrypted audio calls using Agora RTC to protect user privacy.
