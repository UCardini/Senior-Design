# Test Plan: Steganography on JPEG vs. PNG

## Scope

### In Scope

* Preparing 50 JPEG (Q=85) and 50 PNG carrier images using Pillow (C1).
* Embedding payload.txt (256 bytes) into carriers using external embedding tool E1 (C2).
* Executing detection scans on all stego images using external detection tool E2 to produce detection scores from 0 to 100 (C3).
* Generating side-by-side JPEG vs. PNG statistical comparison reports containing total image counts, detected counts (threshold 50.0), and mean scores (C4).
* Handling corrupt images by skipping and listing as ERROR without halting execution.

### Out of Scope

* Testing multiple JPEG quality factors beyond Q=85.
* Testing additional steganography embedding or detection tools.
* Graphical user interface (GUI) or web application development.
* Database setup or cloud hosting integration.

## Verification and Validation

* **Verification Strategy:** Automated CLI testing using pytest scripts to evaluate pipeline (C1–C4) against functional requirements (REQ-01 to REQ-06) and non-functional performance targets (NFR-01). Inspection of generated log files, CSVs, and JSON output files to ensure zero leakage (NFR-02).
* **Validation Strategy:** Demonstration of workflow execution via README on a workstation environment (NFR-03) and handling of corrupt inputs (NFR-04).

## Measurable Success

| ID | Metric | Target Threshold | Measurement |
| :--- | :--- | :--- | :--- |
| MS-01 | Carrier Generation Rate | 100% of valid source images converted to JPEG (Q=85) and PNG | Automated count check |
| MS-02 | Embedding Rate | 100% of capable carrier images embedded with payload | Manifest verification |
| MS-03 | Detection Score Range | 100% of scores in the {0.0, 100.0} range | CSV column validation |
| MS-04 | Side-by-side Metrics | Total, detected count, and mean score output per format | JSON schema inspection |
| MS-05 | Fault Tolerance | 100% completion with up to 10% corrupt images (5/5 runs) | Batch error logs check |
| MS-06 | Execution Time | <= 30 minutes for 100 images | Pipeline wall-clock timer |
| MS-07 | Data Privacy / Security | 0 occurrences of payload text in logs, CSV, JSON, or console | Automated string search |

## Test Cases

| ID | Description | Steps | Expected | Status |
| :--- | :--- | :--- | :--- | :--- |
| TC-01 | Make JPEG/PNG carriers (REQ-01) | Execute C1 with 50 source images (>=64x64 px). | Generates 50 JPEG (Q=85) and 50 PNG carrier images in out-dir. | Planned |
| TC-02 | Embed payload with E1 (REQ-02, CON-01) | Execute C2 passing carrier images and 256-byte payload.txt. | Payload embedded into 100% of carriers with sufficient capacity. | Planned |
| TC-03 | Score every stego image (REQ-03) | Execute C3 to scan generated stego images with E2. | Record continuous score (0-100) for every stego image in CSV. | Planned |
| TC-04 | Side-by-side summary (REQ-04) | Execute C4 passing results CSV from C3. | Outputs side-by-side total, detected count, and mean score per format in JSON. | Planned |
| TC-05 | Skip unreadable images (REQ-05) | Provide corrupt image file in input batch to C3. | Skips file, marks status ERROR, logs filename, and completes run. | Planned |
| TC-06 | Single-format report (REQ-06) | Run C4 with CSV containing only JPEG images. | Reports JPEG statistics and flags PNG format as N/A. | Planned |
| TC-07 | 100 images in 30 min (NFR-01) | Execute full pipeline on 100 images with 30s timeouts. | Total execution completes in <= 30 minutes on standard workstation. | Planned |
| TC-08 | No payload in outputs (NFR-02, CON-02) | Inspect all audit logs, CSV, JSON, and stdout outputs. | Zero occurrences of secret payload text found. | Planned |
| TC-09 | One-command run (NFR-03, CON-03) | Execute single master command as documented in README. | Full pipeline finishes successfully in under 10 minutes on first attempt. | Planned |
| TC-10 | Survive 10% bad images (NFR-04) | Inject 10% corrupt images across 5 independent batch runs. | Pipeline successfully completes and produces summary in 5 of 5 runs. | Planned |

## Test Environment

* **Hardware:** Standard 4-core, 8 GB RAM workstation.
* **Software Stack:** Python 3.11 runtime, Pillow image processing library, pandas & numpy data analysis libraries, cryptography library, standard library subprocess with 30s timeouts.
* **External Dependencies:** Steganography Embedding Tool (E1) and Detection Tool (E2) binaries accessible on the system PATH.
* **Execution Context:** Zero-cost, local execution environment with local storage for CSV and JSON outputs.

## Pass/Fail Criteria

* **Pass Criteria:** All test cases pass verification; all functional requirements and non-functional requirements are fulfilled; 0 payload string occurrences found in log/output files; pipeline handles 10% corrupt inputs without crashing in 5/5 trials.
* **Fail Criteria:** Any exception not handled causing batch execution halt; score outputs outside {0.0, 100.0}; missing side-by-side format statistics; total runtime exceeding 30 minutes for 100 images; any payload leakage detected in outputs.

## Testing Milestones

| Milestone | Test Activity | Owner | Evidence |
| :--- | :--- | :--- | :--- |
| M10 | Test plan draft finalized | Carter / Alex | Document approval |
| M15 | Tools E1/E2 and source images verified | Carter / Alex | Tool test run & image count check |
| M16 | C1 (Image Prep) and C3 (Detection) unit testing | Carter / Alex | Successful run on sample images |
| M17 | C2 (Embedding) and C4 (Comparison) unit testing | Carter / Alex | Sample JPEG vs PNG summary output |
| M18 | Full pipeline integration testing (T5 & T9) | Carter / Alex | Complete batch run & summary.json |

## Definition of Done

The testing phase is complete when all test cases pass, the full 100-image pipeline run completes with JPEG vs. PNG metrics produced, 10% corrupt input fault tolerance is demonstrated in 5/5 runs, and review confirms no instances of payload text leakage in logs or outputs.
