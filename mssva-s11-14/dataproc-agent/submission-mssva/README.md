# MSSVA Day 4 — Design-Aware Security Investigation

## Target System
**dataproc-agent**

An internal batch data preprocessing service used for ingesting records from proprietary binary input files.

## Objective
This submission presents a design-aware security investigation of the dataproc-agent system, conducted from the perspective of an internal security researcher. The goal was to analyze system behavior under realistic and abnormal conditions, add instrumentation where visibility was missing, and identify security-relevant design and implementation weaknesses.

This investigation is not a CTF and does not involve exploit development.

## Methodology
The investigation combined:
- Static analysis of source code
- Dynamic execution with malformed and boundary inputs
- Instrumentation through logging and assertions
- Memory analysis using AddressSanitizer
- Fuzzing-style input generation

Instrumentation was used strictly to observe and reveal behavior. No vulnerabilities were fixed or removed.

## Findings Summary
Exactly five security-relevant findings were identified, corresponding to the
required flags:

1. Design Assumption Broken  
2. Telemetry Gap Identified  
3. Memory Ownership Violation  
4. Silent Failure Detected  
5. Fuzzer-Only Bug Explained  

Each finding includes root-cause analysis, impact assessment, and reproducible evidence.

## Evidence
Supporting evidence is provided under the `evidence/` directory, including:
- Static code excerpts
- Deterministic runtime logs
- AddressSanitizer error output
- Fuzzer-style execution results

## Notes
This investigation focuses on understanding internal behavior, reasoning about failure modes, and communicating security risk. It does not include exploitation, patching, or remediation work.
