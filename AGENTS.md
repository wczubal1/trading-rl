# AGENTS.md

This file provides guidance for AI coding agents working in this repository.

## Project Purpose

Build a reinforcement learning trading simulator to study tax-aware portfolio control.

## Core Rules

1. Core trading logic must live in `src/trading_rl/core/`.
2. Core simulator must not depend on Gym, OpenEnv, or brokers.
3. Environment wrappers belong in `envs/`.
4. Broker integrations belong in `brokers/`.
5. RL algorithms belong in `agents/`.

## Environment Assumptions

- One environment step = one hour.
- Dow 30 split randomly into two baskets of 15.
- Agent controls leverage ladder actions.

## Ladder Rules

notional = N0 * 2^k

Actions:
KEEP
UP
DOWN
RESET
STOP

## Reward

after_tax_wealth_change
- transaction_cost
- risk_penalty
