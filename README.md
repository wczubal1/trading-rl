# Trading RL System

This repository implements a **reinforcement learning system for tax-aware trading research**.

The goal is to train an RL agent that learns **position sizing and trading participation rules** for random baskets of Dow 30 stocks while accounting for taxes, transaction costs, and leverage risk.

The project focuses on **portfolio control**, not stock selection.

## Core Idea

At every time step (typically one hour):

1. The environment randomly splits the Dow 30 stocks into **two baskets of 15 stocks**.
2. Both baskets are traded long-only.
3. The agent decides leverage level and reset behavior.
4. The system updates accounts, taxes, and transaction costs.

Reward = **after-tax wealth growth**.

## Technologies

- Python
- Gymnasium
- Stable-Baselines3
- Pandas / NumPy
- yfinance
