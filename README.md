# GENIE6 research artifacts

These three supplements contain the recorded data and Python scripts for the GENIE6 studies below. Open a paper's folder for the download, reproduction instructions and SHA-256 checksum.

| Paper | Study | Evidence |
| --- | --- | --- |
| 1 | [Can Language Models Cite the Right RFC Section?](paper1/) | 420 questions and 5,040 scored attempts |
| 2 | [Clarification Delivery and Semantic Fidelity in LLM-Based Network Configuration Assistants](paper2/) | 294 paired statements and 33 policy cases |
| 3 | [Which IPv6 Configuration Changes Did the Operator Authorize?](paper3/) | 168 sessions across seven IPv6 changes and a separate test of 126 authorization decisions |

## Running the checks

Each analysis runs offline using the Python standard library. Python 3.10 or later works for all three. Extract the selected ZIP and follow its README. The checks use saved records and require no API keys, running models or lab equipment.

## Version

Papers 1 and 2 use [version 1.0](https://github.com/peyman-t/genie6-artifacts/tree/v1.0). Paper 3 uses [version 1.1](https://github.com/peyman-t/genie6-artifacts/tree/v1.1/paper3), which adds a retrospective software test, model behavior counts, the system prompt, and the action schemas. The recorded sessions are unchanged. Each folder lists the SHA-256 digest of its ZIP.
