# Traceability Matrix

| Req ID | Description | Design Component (D0/D1/D2) | Status | Test Case |
| :--- | :--- | :--- | :--- | :--- |
| REQ-01 | Make JPEG/PNG carriers | D2: C1 `image_prep.py` | Designed | TC-01 |
| REQ-02 | Embed payload with E1 | D2: C2 `embedding_runner.py`, I2 | Designed | TC-02 |
| REQ-03 | Score every stego image | D1: C3 `detection_runner.py`, I4 | Designed | TC-03 |
| REQ-04 | Side-by-side summary | D1: C4 `comparison_analyzer.py` | Designed | TC-04 |
| REQ-05 | Skip unreadable images | D2: EC-C3-03 | Designed | TC-05 |
| REQ-06 | Single-format report | D2: EC-C4-01 | Designed | TC-06 |
| NFR-01 | 100 images in 30 min | D2: I2/I4 timeouts | Designed | TC-07 |
| NFR-02 | No payload in outputs | D2: G2 logging | Planned | TC-08 |
| NFR-03 | One-command run | D2: G1 configuration | Planned | TC-09 |
| NFR-04 | Survive 10% bad images | D2: Fig D2.2 error paths | Designed | TC-10 |
| CON-01 | Use existing tools | D0: E1, E2 | In progress | TC-02 |
| CON-02 | Dual-use handling | D2: G2 logging | Planned | TC-08 |
| CON-03 | Local, Python, zero cost | D0: pipeline pattern | Designed | TC-09 |
