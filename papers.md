# Papers I am reading

## Multi agent trading systems

- TradingAgents: Multi-Agents LLM Financial Trading Framework, Xiao et al., arXiv:2412.20138. LLM agents in firm like roles, analysts, bull and bear researchers, trader, risk team. Note to self: backtest window is short, check Sharpe claims carefully.
- HedgeAgents: A Balanced-aware Multi-agent Financial Trading System, Li et al., arXiv:2502.13165, WWW Companion 2025. Central fund manager plus hedging experts per asset class. Claims are large, so evaluation method matters more than headline return.
- A Multimodal Foundation Agent for Financial Trading, Zhang et al., arXiv:2402.18485. Tool augmented trading agent.

## Financial language models

- FinGPT: Open-Source Financial Large Language Models, Yang et al., arXiv:2306.06031.
- FinRobot: An Open-Source AI Agent Platform for Financial Applications using Large Language Models, Yang et al., arXiv:2405.14767.

## Reinforcement learning

- FinRL: Deep Reinforcement Learning Framework to Automate Trading in Quantitative Finance, Liu et al., arXiv:2111.09395, ICAIF 2021.
- FinRL-DeepSeek: LLM-Infused Risk-Sensitive Reinforcement Learning for Trading Agents, arXiv:2502.07393. LLM news signals inside risk sensitive RL.

## How I read each paper

1. What problem, in one line
2. What is actually new
3. Data and backtest setup
4. Costs, slippage and look ahead bias handled or not
5. What would break in a real fund
6. One experiment I can reproduce
