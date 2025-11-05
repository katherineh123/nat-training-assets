<!--
SPDX-FileCopyrightText: Copyright (c) 2025, NVIDIA CORPORATION & AFFILIATES. All rights reserved.
SPDX-License-Identifier: Apache-2.0

Licensed under the Apache License, Version 2.0 (the "License");
you may not use this file except in compliance with the License.
You may obtain a copy of the License at

http://www.apache.org/licenses/LICENSE-2.0

Unless required by applicable law or agreed to in writing, software
distributed under the License is distributed on an "AS IS" BASIS,
WITHOUT WARRANTIES OR CONDITIONS OF ANY KIND, either express or implied.
See the License for the specific language governing permissions and
limitations under the License.
-->


# Evaluation, Profiling, and Optimizing Agents with the NeMo Agent Toolkit

## Table of Contents

- [Key Features](#key-features)
- [Installation and Setup](#installation-and-setup)


## Key Features

This directory contains a comprehensive example of building, evaluating, profiling, and optimizing a multi-tool agent workflow using the NeMo Agent Toolkit. The example focuses on detecting phishing attempts in text inputs.

- **Multi-Tool Phishing Pipeline:** The workflow now uses multiple tools orchestrated by a `react_agent` to extract signals and aggregate a final decision:
  - `sensitive_info_detector` (LLM): Detects requests for passwords, OTPs, account/routing numbers, and other sensitive data.
  - `intent_classifier` (LLM): Classifies attacker objective (credential theft, financial fraud, malware delivery, account recovery scam, other) with confidence.
  - `link_and_domain_analyzer` (no external API): Extracts links and flags suspicious domains via heuristics (punycode, IP hosts, suspicious TLDs, auth-like paths).
  - `phishing_risk_aggregator` (LLM): Combines signals into a single JSON result: `{is_likely_phishing, risk_score, explanation, factors}`.
- **ReAct Agent Integration:** The agent reasons about which tools to call and then uses the aggregator to produce the final JSON.
- **Evaluator and Profiler Ready:** Includes a custom `phishing_accuracy` evaluator and profiling knobs in config. Optimizer is wired to tune LLM params, thresholds, and weights.
- **NVIDIA-Only Key:** Requires only `NVIDIA_API_KEY` to run (no other keys).


## Installation and Setup

Install the required packages:

```bash
uv sync --prerelease=allow
```

Run Jupyter Notebook:

```bash
jupyter lab
```

Then, open any notebook in this directory to get started! 