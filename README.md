# Quantum-Safe-Cockpit: A Post-Quantum Cryptography Flight Simulator

**An educational, military-style jet flight simulation I built to explore post-quantum cryptography in a simulated avionics cybersecurity scenario.**

Watch Video Demo [To be Attached]
---

## 🎯 What Is This?

I started this project wondering: if planes can be hijacked, can they be *hacked*? What would actually happen if someone compromised a simulated avionics system during flight?

So I built a simulation. You run a flight mission as the pilot, and during the mission you can activate an interactive simulated cyberattack. The simulation shows:

* **What the attack looks like** — simulated display alerts, a spoofed telemetry message, and changing UI security states
* **ML-KEM-768 in a security demo** — a lattice-based, post-quantum key-encapsulation mechanism
* **Post-engagement review** — an audit interface that summarizes recorded simulation telemetry
* **Flight-log integrity support** — CSV exports include a SHA-256 digest for later checking; (the app does not re-verify edited or imported files)

---

## 🎓 Why I Built This

I was watching a Hindi series about the Kandahar hijacking and thought: planes get hijacked, but what about hacked? Can someone actually compromise an avionics system during flight?

That question stuck with me. I started researching ARINC protocols, how aircraft systems authenticate data, and how cybersecurity considerations apply to avionics environments. I also became interested in post-quantum cryptography and how emerging cryptographic standards could eventually affect long-lived systems.

Much of what I found was highly theoretical or spread across different papers, standards, and technical resources. I wanted to build something that could bring some of those concepts together in an interactive simulation.

So I built one. I wanted to understand: How might a simulated flight system behave under a cyberattack? What does a cryptographic security layer look like when it is running inside a simulation? How can telemetry be analyzed after an incident? This project was my way of exploring those questions hands on instead of only reading about them.

**Important:** This project is an educational simulation. It is not an aviation-certified flight-control system, avionics system, operational QKD system, or validated model of real-world aircraft cybersecurity. The flight dynamics, attack scenario, security response, and satellite link are simulated for experimentation and learning.

---

## 🚀 Features

### **Window 1: The Flight Deck (Real-Time Simulation)**

* **Live primary flight display (PFD)** showing altitude, airspeed, and vertical velocity
* **Flight physics engine** using RK4 integration for altitude, airspeed, and pitch, written in Rust
* **ARINC-429 telemetry simulation** using 32-bit word formatting inspired by the avionics communication standard
* **Security lattice visualizer** — animated lattice points that change state during the simulated attack
* **Quantum Key Distribution (QKD) link** to a simulated satellite — models metrics such as key rate and quantum bit error rate (QBER)
* **Mission timeline** with multiple simulated flight phases
* **Interactive simulated cyberattack** offered during the engagement phase; accepting the prompt injects a spoofed altitude into the outgoing telemetry stream
* **Flight data recorder (FDR)** — captures telemetry at regular intervals and exports CSV with a SHA-256 digest

### **Window 2: Forensic Auditor (Post-Attack Analysis)**

* **Python HTTP backend** that receives a batch of in-memory flight-recorder records from the main flight deck via `/upload`
* **C++ analysis engine** that computes record count, peak latency, maximum altitude, and maximum airspeed
* **Telemetry dashboard** that displays those metrics and a demo verdict based on whether records were received; it does not independently evaluate the lattice defense
* **Flight recorder stream** that renders recent records from the received buffer for review

---

## 🏗️ Architecture

```text
Browser (JavaScript)                     Backend (Python + C++)
┌─────────────────────────────┐         ┌────────────────────────┐
│  main.js (Flight Loop)      │         │  app.py (HTTP Server)  │
│  ├─ UI Rendering            │────────→│  └─ JSON telemetry     │
│  ├─ Physics Worker Thread   │         │                        │
│  └─ Security State Manager  │         │bridge.cpp(C API)      │
│                             │         │  └─ C++ Analysis Engine│
│  Rust/WASM                  │         │                        │
│  ├─ ML-KEM-768 Demo         │         │  auditor-engine.cpp    │
│  ├─ Per-instance atomics    │         │  └─ Summary Metrics    │
│  └─ WASM memory view        │         └────────────────────────┘
└─────────────────────────────┘
```

### **Why I Built It This Way**

1. **Rust + WebAssembly for Physics & Crypto**

   * I wanted predictable numerical behavior in the core simulation
   * RK4 flight stages use `f64`; results are quantized through `Fixed32` conversion at the WASM boundary
   * ML-KEM-768 encapsulation as a post-quantum cryptography demonstration; telemetry is not encrypted end-to-end
   * `AtomicU32` telemetry storage within each WASM instance; worker-to-main telemetry uses message passing

2. **Web Workers for Physics**

   * Keeps the UI responsive while flight physics runs in a background thread
   * Separates physics computation from the main rendering loop
   * Data flows between threads through message passing

3. **ARINC-429 Protocol Simulation**

   * Implements bit-packing into 32-bit words
   * Models fields such as label, SDI, data/status information, and parity
   * Used ARINC-429 documentation as a reference for the implementation

4. **Python + C++ for the Backend**

   * Python for HTTP server and JSON handling
   * C++ for compiled telemetry analysis
   * Uses a native bridge between Python and the C++ analysis component

---

## 🎖️ Development Timeline

I worked on this project over several months, keeping a development log throughout the process.

The project progressed through several stages:

* **Early development:** Built the cockpit UI and physics engine
* **Simulation development:** Studied ARINC-429 and added the simulated satellite QKD link
* **Security development:** Studied ML-KEM and the underlying lattice-based cryptography
* **Forensic development:** Built the auditor interface and telemetry analysis system
* **Integration:** Connected the browser simulation, Rust/WASM security layer, Python backend, and C++ analysis engine

Development notes are documented in [docs/LOGBOOK.md](docs/LOGBOOK.md).

---

## 📋 How to Run

**For detailed setup and execution instructions, see [SETUP_GUIDE.txt](SETUP_GUIDE.txt).**

---

## 🧠 What I Built (and Learned)

### **Core Simulation**

* **Flight physics:** Uses RK4 numerical integration for altitude, airspeed, and pitch, with atmospheric drag modeled in the simplified flight dynamics. The model is not calibrated to a specific aircraft.
* **Real-time rendering:** Built canvas-based altitude and airspeed "tapes" inspired by modern flight displays; vertical-speed readings are smoothed in the worker.
* **Threading:** Separated physics computation from UI rendering using Web Workers so intensive calculations do not have to run on the main rendering thread.
* **Data formatting:** Implemented ARINC-429-style bit packing to explore how structured avionics telemetry can be represented.

### **Security Layer**

* **Post-quantum cryptography:** Studied the NIST FIPS 203 specification and CRYSTALS-Kyber research to understand lattice-based cryptography, Ring Learning With Errors (RLWE), and related mathematical concepts.
* **Rust telemetry store:** Uses `AtomicU32` fields within each WASM instance; the main thread and worker have separate instances.
* **QKD satellite simulation:** Modeled concepts associated with quantum key distribution, including attenuation, quantum bit error rate (QBER), and signal transmittance. The satellite link is a simulation rather than an operational QKD system.

### **Forensic Analysis**

* **Python-C++ bridge:** Used Python's C API to connect the Python server with compiled C++ telemetry-analysis code.
* **Window 2 monitoring flow:** The auditor receives the in-memory recorder buffer, calculates basic summary metrics, and displays the most recent records without requiring a separate CSV import. The records contain simulated flight values and phase labels, not the spoofed ARINC word.
* **Flight-log digest:** CSV export includes a SHA-256 digest of the CSV header and data rows. The app does not provide a later file-verification workflow.

---


## 📁 Project Structure

```text
quantum-safe-cockpit/
├── index.html                          # Main flight deck interface
├── style.css                           # PFD styling
├── README.md                           # Project overview
├── SETUP_GUIDE.txt                     # Local execution instructions
├── COPYRIGHT.txt                       # Copyright notice
├── src/
│   ├── main.js                         # Mission coordinator & UI loop
│   ├── physics/
│   │   ├── physics-worker.js           # Background thread for flight dynamics
│   │   ├── aerodynamics.js             # Flight controls and RK4 integration call
│   │   └── quantum-atmosphere.js       # Atmospheric attenuation modeling
│   └── security/
│       ├── lattice-engine.js           # Security visualization
│       └── qkd-satellite-link.js       # QKD simulation metrics
├── deterministic-engine/               # Rust/WASM flight-physics and cryptography engine
│   ├── Cargo.toml
│   └── src/
│       ├── lib.rs                      # RK4 flight model, SecurityEngine & telemetry store
│       └── crypto.rs                   # ML-KEM-768 implementation
├── forensic-auditor/                   # Post-attack analysis ("Window 2")
│   ├── app.py                          # Python HTTP server
│   ├── auditor-engine.cpp/hpp          # C++ telemetry analysis
│   ├── bridge.cpp                      # Python C API wrapper
│   └── CMakeLists.txt                  # Build configuration
└── docs/
    └── LOGBOOK.md                      # Development diary
```

---

## 📚 Resources I Used

* **NIST FIPS 203** — ML-KEM specification
* **CRYSTALS-Kyber Papers** — lattice-based cryptography, Ring Learning With Errors, and NTT-related concepts
* **ARINC 429 Specifications** — avionics communication protocol
* **Rust and WebAssembly documentation** — FFI and memory management
* **Python C API Documentation** — connecting Python with native code
* **AI use** — code review, documentation feedback, and essay refinement

---

## 📝 Copyright

Copyright © 2026. All rights reserved.

See [COPYRIGHT.txt](COPYRIGHT.txt) for details.

---
