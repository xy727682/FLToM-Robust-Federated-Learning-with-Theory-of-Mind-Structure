# FLToM: Robust Federated Learning with Theory-of-Mind Structure

Official implementation of **FLToM**, a robust federated learning framework with Theory-of-Mind structure.

## Overview

Federated Learning (FL) is vulnerable to malicious clients that perform model poisoning, data poisoning, belief poisoning, or blended attacks. Existing robust aggregation methods often rely on fixed similarity metrics, which can be unreliable under heterogeneous and coordinated attacks.

FLToM introduces a Theory-of-Mind-inspired defense framework for federated learning. Instead of only comparing client updates, FLToM learns to infer client intentions from their behaviors and beliefs. It performs client-level reasoning through communication-based, history-based, and proxy-based signals, enabling both malicious client detection and fine-grained attack classification.

## Key Features

- **Theory-of-Mind structured federated learning**
  - Models clients through observations, beliefs, intentions, and actions.

- **Robust malicious client detection**
  - Filters suspicious clients before aggregation to reduce adversarial influence.

- **Attack-aware reasoning**
  - Classifies different types of malicious behaviors, supporting adaptive defense strategies.

- **Multi-source intention modeling**
  - Combines communication-based reasoning, historical client behavior, and proxy-dataset validation.

- **Compatible with different aggregators**
  - Can be integrated with FedAvg, NNM, FedKNN, and other FL aggregation strategies.

## Code Release

The code, training scripts, and experimental configurations will be released after the conference.

Please stay tuned.
