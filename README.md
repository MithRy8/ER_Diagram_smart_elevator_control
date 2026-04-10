#  LiftGrid Systems: Intelligent Elevator Control Platform

LiftGrid is a high-performance infrastructure technology designed to manage complex elevator ecosystems in corporate towers, airports, malls, and high-rise residential complexes. This database schema is architected to handle multi-building configurations while ensuring real-time movement efficiency and safety compliance.

---

##  The "Smart" Logic
Unlike basic standalone lifts, a smart elevator system must coordinate multiple units across various zones. This design addresses three critical operational challenges:

1. **Flexible Routing:** Utilizing a junction table for floor access, the system can easily configure "Express Lifts" (skipping floors) or "Service Lifts" (accessing basements/utility levels).
2. **Performance Analytics:** By decoupling a **Request** (the passenger's intent) from a **Ride Log** (the system's execution), operators can accurately measure wait times and system responsiveness.
3. **Operational Transparency:** Dedicated maintenance logs ensure a permanent audit trail, separating historical health data from real-time status monitoring.

---

##  Database Architecture

### 1. Physical Infrastructure
* **Buildings & Floors:** Defines the structural layout of the managed property.
* **Elevator Shafts:** Maps the physical vertical paths within the building.
* **Elevators:** Tracks the specific units, including their model, weight capacity, and real-time status (Idle, Moving, Maintenance).

### 2. Operational Flow
* **Floor Requests:** Captures every user interaction from the hallway panels, including origin and destination.
* **Ride Logs:** Records the completed trip, including start/end timestamps and energy consumption for analytics.

### 3. Safety & Maintenance
* **Maintenance Records:** A historical ledger of technician visits, parts replaced, and inspections performed to ensure building safety.

---

##  Key Technical Features
* **N:M Relationship Handling:** The `elevator_floor_access` table manages the many-to-many relationship between elevators and the floors they serve.
* **State vs. History:** Real-time operational states (like current floor) are isolated from historical logs to keep the system fast and responsive.
* **Time-Series Ready:** Timestamps across requests and logs allow for deep-dive analytics into peak traffic hours and energy efficiency patterns.

---
