# SIH26150 - Development of a Multi-Vendor DVR/NVR Forensic Analysis Tool for Standardized Acquisition, Recovery, and Analysis of Surveillance Evidence.

[![Smart India Hackathon 2026](https://img.shields.io/badge/SIH-2026-blue.svg)](https://sih.gov.in)
[![Category](https://img.shields.io/badge/Category-Software-emerald.svg)](https://sih.gov.in)
[![Ministry / Org](https://img.shields.io/badge/Organization-National%20Technical%20Research%20Organisation%20(NTRO)-indigo.svg)]()
[![Theme](https://img.shields.io/badge/Theme-Blockchain%20&amp;%20Cybersecurity-purple.svg)]()
[![Domain](https://img.shields.io/badge/Domain-Landslide%20&%20Slope%20Stability%20GIS-orange.svg)]()

---

## 🎯 Problem Statement Overview
- **Problem Statement ID:** `SIH26150`
- **Title:** Development of a Multi-Vendor DVR/NVR Forensic Analysis Tool for Standardized Acquisition, Recovery, and Analysis of Surveillance Evidence.
- **Sponsoring Organization:** National Technical Research Organisation (NTRO)
- **Department:** National Technical Research Organisation (NTRO)
- **Category:** Software
- **Theme:** Blockchain & Cybersecurity

### 📖 Official Description
• Background Digital/Network Video Recorders (DVR/NVRs) are widely used for surveillance in government agencies, law enforcement, critical infrastructure, businesses, and residential environments. Major DVR/NVR manufacturers such as Dahua Technology, CP Plus, Honeywell Security, TP-Link, Godrej, Uniview, HIKVISON, and Matrix use proprietary storage formats, file systems, metadata structures, and video encoding mechanisms. During forensic investigations, surveillance footage serves as crucial digital evidence; however, the lack of standardization across DVR/NVR vendors makes acquisition, recovery, analysis, and validation difficult. Investigators often rely on multiple vendor-specific tools, resulting in increased investigation time, inconsistent results, timestamp synchronization issues, challenges in deleted footage recovery, and difficulties in maintaining evidence integrity. Therefore, a unified vendor-agnostic DVR/NVR forensic analysis platform is required to provide standardized workflows for evidence acquisition, recovery, analysis, validation, and reporting.• Description The proposed solution aims to overcome challenges such as non-standard forensic acquisition methods, proprietary file systems and video formats, difficulty in recovering deleted or damaged recordings, inconsistent timestamps, limited event correlation across cameras, challenges in maintaining chain of custody, dependence on multiple tools, lack of standardized reporting, and limited use of intelligent video analytics. The tool should support major DVR/NVR OEMs including Dahua Technology, CP Plus, Honeywell Security, HIKVISON, TP-Link, Godrej, Uniview, Matrix, and other commonly used platforms. It should automatically identify DVR models, parse proprietary file systems, create forensic images, extract videos and metadata, decode proprietary formats, recover deleted footage, normalize timestamps, generate cryptographic hashes (MD5 and SHA-256), correlate events across cameras, maintain chain-of-custody records, generate reports, and perform AI-based analytics such as face, object, and motion detection. Key modules include Device Identification, Acquisition, File System & Format Parsing, Recovery, Timeline Analysis, Reporting, and Machine Learning.• Expected Solution The expected outcome is a software-based forensic platform capable of performing standardized acquisition, recovery, analysis, validation, and reporting of surveillance evidence across multiple DVR/NVR vendors. The solution should support at least five to six major DVR/NVR OEMs (Dahua Technology, CP Plus, Honeywell Security, TP-Link, Godrej, Uniview, HIKVISON and Matrix), provide a unified forensic workflow, reduce dependency on vendor-specific tools, automate evidence acquisition and analysis, improve deleted video recovery, ensure evidence integrity and admissibility, and generate comprehensive forensic reports. Deliverables include a comparative analysis of major DVR/NVR OEMs (Dahua Technology, CP Plus, Honeywell Security, TP-Link, Godrej, Uniview, and Matrix), DVR/NVR forensic Image, system architecture documentation, a functional prototype, Standard Operating Procedures (SOPs), validation reports, user manuals, and a final project report. The tool should successfully parse proprietary file systems, decode video formats, recover deleted recordings,verify evidence integrity through cryptographic hashing, generate standardized reports, reduce analysis time, and produce reliable and legally defensible forensic results.

---

## 💡 Proposed Solution Architecture
Our team has engineered a comprehensive, production-ready solution tailored specifically for **National Technical Research Organisation (NTRO)**:
1. **Interactive Mission Control Dashboard (`project/index.html`):** Glassmorphic dark-mode web application featuring real-time Chart.js telemetry, interactive parameter tuning, automated simulation triggers, and exportable audit logs.
2. **FastAPI Microservice Engine (`project/app.py`):** High-throughput Python REST backend with Pydantic v2 validation, domain-specific AI anomaly scoring, cryptographic audit logs, and OpenAPI Swagger documentation.
3. **Comprehensive Technical Whitepaper (`project/solution.md`):** Complete architectural breakdown, mathematical formulations, PostgreSQL + PostGIS DDL schemas, and deployment topologies.
4. **Automated Test Suite (`project/test_app.py`):** Built-in unit and integration tests verifying all REST endpoints.
5. **Turnkey Containerization (`project/Dockerfile` & `project/docker-compose.yml`):** Ready for one-command deployment on Docker / Kubernetes.

---

## 🚀 Quick Start Guide

### Option 1: Instant Browser Demo (Zero Setup)
Simply open `project/index.html` in any modern web browser or serve it locally:
```bash
cd "SIH26150 - Development of a Multi-Vendor DVR NVR Forensic Analysis Tool for/project"
python -m http.server 8080
```
Open [http://localhost:8080](http://localhost:8080) to access the command center.

### Option 2: Run Full Python FastAPI Microservice
```bash
cd "SIH26150 - Development of a Multi-Vendor DVR NVR Forensic Analysis Tool for/project"
pip install -r requirements.txt
python app.py
```
- API Server: [http://127.0.0.1:8000](http://127.0.0.1:8000)
- Interactive OpenAPI Docs: [http://127.0.0.1:8000/docs](http://127.0.0.1:8000/docs)

### Option 3: Run Automated Tests
```bash
cd "SIH26150 - Development of a Multi-Vendor DVR NVR Forensic Analysis Tool for/project"
pytest test_app.py -v
```

---

## 📂 Project Repository Structure
```plaintext
SIH26150 - Development of a Multi-Vendor DVR NVR Forensic Analysis Tool for/
├── README.md                           # Main problem statement pitch & guide
├── problem_statement.json              # Official SIH 2026 metadata
└── project/
    ├── index.html                      # Interactive Dark-Mode Glassmorphism Web App
    ├── app.py                          # FastAPI REST API Microservice
    ├── test_app.py                     # Pytest automated test suite
    ├── solution.md                     # Deep-dive 8-section technical whitepaper
    ├── requirements.txt                # Python backend dependencies
    ├── Dockerfile                      # Production Docker container definition
    ├── docker-compose.yml              # Multi-container orchestration
    └── README.md                       # Project execution manual
```
