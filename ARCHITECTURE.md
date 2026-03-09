# Architecture Overview

Market Data
    ↓
Core Simulator
    ↓
Environment Wrapper
    ↓
RL Agent

## Layers

### Core Simulator
Handles:
- basket generation
- account state
- leverage ladder
- taxes
- transaction costs

### Environment Wrappers
Gym wrapper first.
OpenEnv wrapper later.

### Agents
PPO training and evaluation.

### Brokers
Paper broker and IBKR adapter.
