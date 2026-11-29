# Finance ML Projects

Two machine-learning projects on financial market prediction, completed at the Department of Computer Engineering, Yıldız Technical University. Each one comes with a full report and a shorter summary.

| Project | Full report | Short version |
| --- | --- | --- |
| **Bachelor's Thesis:** Price Prediction on Borsa Istanbul with Transformers Models (Jan 2025) | [Report (EN, 31 pp.)](bachelors-thesis-transformers/transformers-bist-thesis-report.pdf) | [Poster (EN/TR, A1)](bachelors-thesis-transformers/transformers-bist-thesis-poster.pdf) |
| **Engineering Project:** Prediction-Based Trading Robot in Financial Markets (Jun 2024) | [Report (TR, 37 pp.)](engineering-project-lstm/lstm-crypto-trading-report-tr.pdf) | [Paper (EN, 5 pp.)](engineering-project-lstm/lstm-crypto-trading-paper.pdf) |

The PDFs are also attached to the [latest release](../../releases/latest).

---

## Bachelor's Thesis: Price Prediction on Borsa Istanbul with Transformers Models

*Onur Eray Bölük, Atahan Uz. Advisor: Prof. Dr. Mehmet Fatih Amasyalı. January 2025.*

This thesis asks whether fine-tuned large language models can predict the next-day direction (UP or DOWN) of Borsa Istanbul stocks better than an LSTM baseline. It covers six stocks from the banking, retail and industrial sectors: ISCTR, AKBNK, MGROS, BIMAS, EREGL and ARCLK.

- **Data:** 25 years of daily OHLCV data from Yahoo Finance (6,363 days per stock). The model trains on 6,163 days (May 2000 to 2023) and is tested on the last 200 days.
- **Models:** Meta-Llama-3-8B-Instruct, Meta-Llama-3.1-8B-Instruct and Gemma-2-9B-it. Each one was fine-tuned on the price history written as text prompts. An LSTM was trained on the same data as the baseline.
- **Profitability threshold:** a simulation that includes broker commission and BSMV tax puts the break-even directional accuracy at **52%**.
- **Results:** Llama-3.1-8B-Instruct trained for 5 epochs reached **54.8%** average accuracy, beating Gemma-2 (53.8%) and the LSTM (52.7%). Five of the six stocks cleared 52%. Stable, large-cap stocks were the easiest to predict: ISCTR scored 56.0% and ARCLK 56.5%. The speculative stock EREGL stayed at about 50%. Accuracy fell when training ran longer than 5 epochs (53.7% at 10 epochs, 51.4% at 15) because the models overfit.

## Engineering Project: Prediction-Based Trading Robot in Financial Markets

*Atahan Uz. Advisor: Dr. Ahmet Elbir. June 2024.*

This project is an end-to-end automated trading system for Bitcoin and Ethereum. It aims to replace emotional, discretionary trading with systematic decisions.

- **Data:** five years of BTC and ETH price history from the Binance API, stored in PostgreSQL.
- **Strategies:**
  1. A rule-based **MACD indicator** strategy (12/26-day EMAs with a 9-day signal line).
  2. An **LSTM** model trained on the price history to predict the next day's direction.
- **Execution:** a Flask web interface where the user picks a coin and a strategy, and a Selenium web engine that places the orders on Binance. The system uses AES encryption for security.
- **Results** over a 200-day test window, starting with $1,000:

| Strategy | Accuracy | Final capital | Buy & hold |
| --- | --- | --- | --- |
| BTC: indicator | 50.5% | $1,480 | $1,780 |
| BTC: LSTM | 60.0% | $4,170 | $1,780 |
| ETH: indicator | 51.1% | $1,100 | $1,620 |
| ETH: LSTM | 64.0% | $6,160 | $1,620 |

The LSTM strategy beat buy-and-hold on both coins. The indicator strategy made a profit but did worse than simply holding the coin.

---

*These are academic projects. Nothing here is investment advice.*
