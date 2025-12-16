# Design-Aware Security Findings — Two-Layer Explanation

This document explains all five identified security findings using two layers:

1. **Professional / real-world security terminology**
2. **Simplified explanation**, mapped directly to the real terminology for easy recall

The goal is to demonstrate both **technical depth** and **clear understanding**.

---

## 🔐 Overall Summary (One Line)

> The system trusts unvalidated input, hides failures due to missing telemetry, mishandles memory ownership, reports success despite incorrect behavior, and exposes additional bugs only under fuzzed or extreme inputs.

---

## 🟢 Flag 1 — Design Assumption Broken

### Professional Explanation

The application assumes that metadata parsed from the input header, specifically the `record_count` field, is valid and trustworthy. This assumption is not validated against file size or structural consistency, allowing malformed or arbitrary input to directly influence parsing logic and control flow.

### Simplified Explanation (Mapped)

**Real term:** *Design Assumption*  
**Easy meaning:**  
The program blindly believes what the file says.

**Comparison:**
- File says: “I have 28,000 records”
- Program says: “Okay, I trust you”
- Program never checks whether those records actually exist

👉 **Design assumption broken = trusting input without verification**

---

## 🟡 Flag 2 — Telemetry Gap Identified

### Professional Explanation

Record validation failures occur without sufficient telemetry. Invalid records are silently skipped without logging, metrics, or alerts, resulting in a lack of operational visibility and preventing effective monitoring or investigation.

### Simplified Explanation (Mapped)

**Real term:** *Telemetry Gap*  
**Easy meaning:**  
Something goes wrong, but the system doesn’t tell anyone.

**Comparison:**
- Records fail validation ❌
- Program quietly ignores them
- No logs, no counters, no alerts

👉 **Telemetry gap = failures happen, but monitoring cannot see them**

---

## 🔴 Flag 3 — Memory Ownership Violation

### Professional Explanation

The `process_record()` function allocates heap memory but does not define ownership semantics. The caller conditionally frees the returned pointer, leading to inconsistent memory lifetime management and confirmed heap memory leaks detected by AddressSanitizer.

### Simplified Explanation (Mapped)

**Real term:** *Memory Ownership Violation*  
**Easy meaning:**  
Nobody knows who is responsible for cleaning up memory.

**Comparison:**
- `process_record()` allocates memory
- Sometimes `main()` frees it
- Sometimes it does not
- Result → memory keeps accumulating

👉 **Ownership violation = “Who should free this?” is unclear**

---

## 🔵 Flag 4 — Silent Failure Detected

### Professional Explanation

Despite widespread validation failures, the application completes execution and reports successful processing statistics. Internal failure conditions are not reflected in the final output, resulting in silent correctness failure.

### Simplified Explanation (Mapped)

**Real term:** *Silent Failure*  
**Easy meaning:**  
The program fails but pretends everything is fine.

**Comparison:**
- Many records fail validation ❌
- Final report says:
