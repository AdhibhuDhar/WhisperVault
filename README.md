# WhisperVault — Air-Gapped Edge PII Redaction Engine

**An offline, on-device speech-to-text and reversible PII redaction pipeline engineered for Snapdragon NPUs—powered by Qualcomm AI Hub's Whisper model via ONNX Runtime's QNN Execution Provider, backed by an encrypted local vault and a 38-test automated suite.**

[![Python](https://shields.io)](https://python.org)
[![ONNX Runtime](https://shields.io)](https://onnxruntime.ai)
[![Qualcomm AI Hub](https://shields.io)](https://qualcomm.com)
[![Tests](https://shields.io)](#verification--testing-38-tests)

---

## Overview

Cloud-based transcription and redaction tools expose sensitive audio (healthcare consultations, financial calls, legal recordings) to external servers. **WhisperVault** keeps 100% of audio, inference, and sensitive identifiers air-gapped on-device:

1. **NPU-Accelerated Speech-to-Text:** Runs Qualcomm AI Hub's quantized Whisper model locally on Snapdragon NPUs via **ONNX Runtime (`QNNExecutionProvider`)**—with graceful CPU fallback for non-NPU environments.
2. **Hybrid Entity-Detection Engine:** Combines **regex pattern matching**, **spoken-number recognition**, and **Named Entity Recognition (NER)** to detect and redact sensitive PII, medical, and financial identifiers.
3. **Chunk-Boundary Preservation:** Uses **overlapping-window audio stitching** and **static-shape NER windowing** so entities split across inference chunks aren't missed or corrupted.
4. **Encrypted Reversible Vault:** Replaces sensitive spans with deterministic pseudonyms while storing original values in an encrypted local vault protected by **Windows DPAPI** or **passphrase-based AES-GCM**.

---

## Architecture & Pipeline

```text
[Raw Audio Stream]
       │
       ▼  Overlapping-Window Audio Stitching
[ONNX Whisper (Qualcomm AI Hub / QNN NPU)]
       │
       ▼  Transcript Chunks
[Hybrid Detection: Regex + Spoken-Number Normalization + Static-Shape NER]
       │
       ├──► [Redacted / Pseudonymized Transcript]  (Safe to share/store)
       └──► [Encrypted Local Vault (Windows DPAPI / AES-GCM)]  (Authorized re-hydration)
```

---

## Key Technical Highlights

* **Static-Shape NPU Execution:** Quantized and exported models (`export_onnx.py`) with fixed input tensor shapes required for deterministic NPU acceleration on Snapdragon hardware.
* **Boundary-Safe Windowing:** Spoken numbers and multi-token entities (e.g., credit cards, SSNs, phone numbers) frequently span window boundaries; overlapping audio stitching and context-aware NER windowing eliminate edge truncation errors.
* **Zero-Trust Local Cryptography:** Supports OS-level key protection via **Windows DPAPI** as well as portable **passphrase-derived AES-GCM** encryption—ensuring redacted PII can only be restored locally by authorized users.

---

## Repository Structure

```text
├── whispervault/                        # Core package: QNN/ONNX inference, hybrid PII detector, encrypted vault & test suite
├── export_onnx.py                       # Script for exporting & preparing ONNX models for QNN / edge execution
├── WhisperVault_Project_Description.pdf # Detailed technical architecture & design documentation
├── WhisperVault_Pitch_Presentation.pdf  # Hackathon pitch deck & system overview
└── WhisperVault_Proposal (3).docx       # Original Qualcomm AI-Lab Hackathon proposal
```

---

## Verification & Testing (`38 Tests`)

Validated with an automated **38-test suite** covering critical edge-AI failure modes:
* **Chunk-Boundary Invariants:** Verifies that entities split across overlapping audio and NER windows are accurately stitched and flagged without duplication.
* **Hybrid Detection Coverage:** Tests regex rules, spoken-number parsing (e.g., *"four two four two..."*), and NER entity extraction across PII, medical, and financial formats.
* **Vault Encryption & Round-Trip Integrity:** Validates AES-GCM / Windows DPAPI encryption, wrong-passphrase rejection, and lossless pseudonym reversal.

---

## Quickstart

```bash
# 1. Clone the repository
git clone https://github.com
cd WhisperVault

# 2. Install dependencies
pip install -r requirements.txt

# 3. Export / prepare ONNX model artifacts (if not already present)
python export_onnx.py

# 4. Run the 38-test automated verification suite
pytest -v
```
*(Note: If running on Windows with a Snapdragon NPU, ensure `onnxruntime-qnn` is installed; on standard x86/ARM CPUs, the pipeline falls back to standard `onnxruntime`).*

---

## Author

**Adhibhu Dhar** — B.Tech in Computer Science, KIIT *(Expected 2027)*  
* **GitHub:** [github.com/AdhibhuDhar](https://github.com/AdhibhuDhar)  
* **LinkedIn:** [://linkedin.com](https://://linkedin.com)  
* **Email:** dhar.adhibhu@gmail.com  
