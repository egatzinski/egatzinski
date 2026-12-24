### Evgeni Gatsinski

I'm a quant developer. I build trading systems, backtesting engines and research pipelines in Python, with tests and CI on every project. Predictive models are evaluated out of sample, and I publish the result whether or not the idea works.

| Project | Question or problem | Result |
|---|---|---|
| [**trading-framework**](https://github.com/egatzinski/trading-framework) | One engine for live data, replay and backtests | Replaying a recorded run reproduces its orders and equity curve exactly, checked by a test. Orders are simulated. |
| [**momentum-crash-timing**](https://github.com/egatzinski/momentum-crash-timing) | Can machine learning time momentum crashes? | No: average out-of-sample AUC of 0.50 across 45 configurations. Simple volatility-scaling beat plain momentum's Sharpe ratio at all 5 lookbacks, clearly at the two longest. |
| [**cinema-booking-concurrency**](https://github.com/egatzinski/cinema-booking-concurrency) | A real double-booking race condition | Double-booked in 263 of 2,000 unsafe runs, and in none with the thread-safe or asyncio fix. |
| [**tweet-activity-stock-returns**](https://github.com/egatzinski/tweet-activity-stock-returns) | Do tweets predict short-term stock returns? | No: across 85,176 tweets on 100 companies, tweet features added at most about 2 percentage points of accuracy over a simple baseline. |
| [**handwritten-digit-recognition**](https://github.com/egatzinski/handwritten-digit-recognition) | Turn a photo of handwritten numbers into a CSV table | Read 97.4% of numbers exactly on 100 unseen generated pages, against 78.4% for an MNIST CNN baseline. Not yet measured on real notebooks. Rebuilt from my MSc dissertation. |

**Volatility-scaling against plain momentum and the ML timing rules, 2000–2026**

[![Growth and drawdown of plain momentum, two ML timing rules and volatility-scaled momentum](https://raw.githubusercontent.com/egatzinski/momentum-crash-timing/main/docs/figures/performance.png)](https://github.com/egatzinski/momentum-crash-timing#results)

<sub>12-month momentum on 49 US industries, before transaction costs. `always_on` is plain momentum, `pause` and `flip` follow the ML signal, and `vol_scaled` uses no model.</sub>

[LinkedIn](https://www.linkedin.com/in/evgenigatsinski/)
