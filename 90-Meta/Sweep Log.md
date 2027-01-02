---
type: meta
tags: [meta, ingestion, log]
created: 2026-11-12
---

# Sweep Log

The master list of papers and ideas: every paper any sweep or import has staged, one row each, newest last. Rows are added once a paper's abstract is available (298 catalogue stubs with no abstract are not listed yet). **Idea** is the paper's core claim in one line — what it would add to the vault — not the abstract. The full stub (abstract, links, relevance) is in `00-Inbox/` until reviewed.

## Papers

| Date | Paper | Idea |
|---|---|---|
| 2026-11-03 | Chávez Casillas & Gan — [Optimal Order Placement under a State-Dependent Hawkes LOB](https://arxiv.org/abs/2610.37324) | Market-making quotes when market-order arrivals follow a state-dependent Hawkes process instead of Poisson. |
| 2026-11-03 | Cheridito & Weiss — [Multi-Level Market Making with RL](https://arxiv.org/abs/2608.18195) | RL market maker quoting across several book levels, with queue position in the state. |
| 2026-11-03 | Moret & Lillo — [Robust Market Making under Regime-Switching Order Flow](https://arxiv.org/abs/2609.11614) | Classic MM rules lose money under directional flow regimes; change-point detection on flow bias restores PnL. |
| 2026-11-03 | Yang & Xu — [Adversarial RL MM with Hawkes Flow and Impact](https://arxiv.org/abs/2609.22785) | Adversarial training makes RL market makers robust to self-exciting flow and price impact. |
| 2026-11-03 | Wang et al. — [FlowLOB](https://arxiv.org/abs/2608.13096) | Flow-matching generator for realistic LOB paths that transfers to unseen instruments. |
| 2026-11-03 | Noble, Rosenbaum & Souilmi — [Bridging the Reality Gap in LOB Simulation](https://arxiv.org/abs/2603.24137) | Large-tick LOB simulator on spread + imbalance state that reproduces realistic execution costs and latency races. |
| 2026-11-03 | Prakash et al. — [FOMO: FLEX Options and Market Outcomes](https://arxiv.org/abs/2610.13044) | Customised FLEX option trades spill into listed-option open interest; unsigned gamma doesn't predict IV. |
| 2026-11-03 | Deng & Zhang — [Lead-Lag Clustering Comparison](https://arxiv.org/abs/2608.24703) | Benchmarks clustering methods for finding leader/lagger groups across a universe; KShape beats DTW. |
| 2026-11-03 | Barzykin, Boyce, Neuman & Tuschmann — [Optimal Execution with Passive Market Impact](https://arxiv.org/abs/2607.28323) | Executing with limit orders has its own impact; optimal passive schedule sits nearer TWAP under transient impact. |
| 2026-11-12 | Abbade & Costa — [Realistic Market Impact Modeling for RL Trading Environments](https://arxiv.org/abs/2603.29086) | RL trading environments with square-root and Almgren-Chriss impact built in, so agents stop learning strategies that only work at zero cost. |
| 2026-11-12 | Aldridge — [Evolution of Market Microstructure in the Age of AI](https://arxiv.org/abs/2609.33058) | Survey: each market-design shift (floor, LOB, HFT, batch auctions, AMMs, AI agents) moved the binding constraint on efficient allocation. |
| 2026-11-12 | Ananova et al. — [Model-free Analysis of Dynamic Trading Strategies](https://arxiv.org/abs/2011.02870) | Decompose any signal path into δ-excursions to get model-free risk and return of mean-reversion and pairs strategies. |
| 2026-11-12 | Bayraktar et al. — [Goal-based Portfolio Selection with Fixed Transaction Costs](https://arxiv.org/abs/2510.21650) | Fixed trading costs create complex no-trade regions in multi-goal investing. Peripheral to the vault. |
| 2026-11-12 | Bhatia — [High-Frequency Options Trading with Portfolio Optimization](https://arxiv.org/abs/2408.08866) | Five-minute SPY option strategies selected by IV and Greeks, then portfolio-optimised; one month of data only. |
| 2026-11-12 | Bilokon & Gunduz — [C++ Design Patterns for Low-latency Applications](https://arxiv.org/abs/2309.04259) | Benchmarked low-latency C++ patterns (incl. Disruptor) applied to a pairs-trading strategy; engineering, not alpha. |
| 2026-11-12 | Briola et al. — [Deep RL for Active High Frequency Trading](https://arxiv.org/abs/2101.07107) | PPO agent trading one unit of INTC from LOB data, trained only on samples with the largest price moves to raise signal-to-noise. |
| 2026-11-12 | Byrd et al. — [The Importance of Low Latency to Order Book Imbalance Trading Strategies](https://arxiv.org/abs/2006.08682) | Agent-based simulation quantifies how profit of an order-book-imbalance strategy decays as latency rises. |
| 2026-11-12 | Cartea et al. — [Decentralised Finance and Automated Market Making](https://arxiv.org/abs/2307.03499) | Execution cost in constant-product AMMs equals the convexity of the trading function; optimal execution and stat-arb follow from it. |
| 2026-11-12 | Chen et al. — [Learning About Latent Dynamic Trading Demand](https://arxiv.org/abs/2105.13401) | Equilibrium where traders filter child-order flow to infer the hidden parent order imbalance and its future price pressure. |
| 2026-11-12 | Chen et al. — [Probabilistic Intraday Electricity Price Forecasting](https://arxiv.org/abs/2506.00044) | Generative path forecasts for German intraday power prices used to time fixed-volume trades. Off-asset-class. |
| 2026-11-12 | Chomei — [LOB Modeling for Nikkei 225 Stocks with Cox-type Intensities](https://arxiv.org/abs/2302.01668) | Cox-type order-intensity models with added covariates predict trade sign across 222 Tokyo stocks. |
| 2026-11-12 | Chriss — [Position Building in Competition Is a Game with Incomplete Information](https://arxiv.org/abs/2501.01241) | Optimal position building when rivals' target sizes and impact models are unknown, solved as a Bayesian game. |
| 2026-11-12 | Cont et al. — [Fast and Slow Optimal Trading with Exogenous Information](https://arxiv.org/abs/2210.01901) | Stochastic game between a slow institution and an HFT sharing price impact; solves each side's optimal use of a common signal. |
| 2026-11-12 | Cucuringu et al. — [Forecasting Intraday Volume in Equity Markets with ML](https://arxiv.org/abs/2505.08180) | Intraday stock volume is highly predictable with ML and cross-stock commonality; better forecasts improve VWAP execution. |
| 2026-11-12 | Das et al. — [Optimal Round-Trip Pairs Trading Under Geometric Brownian Motions](https://arxiv.org/abs/2310.15803) | Optimal open/close thresholds for a pairs trade when both prices are GBMs, with no mean-reversion assumption. |
| 2026-11-12 | Fang & Feng — [Design of HFT Algorithm Based on Machine Learning](https://arxiv.org/abs/1912.10343) | Combines VPIN, GARCH and SVM on order-book data for a market-making return model. |
| 2026-11-12 | Fukasawa — [Loss-versus-rebalancing with External Transaction Costs](https://arxiv.org/abs/2610.21057) | AMM liquidity providers' loss versus rebalancing vanishes once the external market has a bid-ask spread. |
| 2026-11-12 | Goldblum et al. — [Adversarial Attacks on ML Systems for HFT](https://arxiv.org/abs/2002.09565) | Small, cheap order-book perturbations can fool deep price-prediction models; a robustness test for LOB models. |
| 2026-11-12 | Goluža et al. — [Deep RL with Positional Context for Intraday Trading](https://arxiv.org/abs/2406.08013) | Adding the strategy's own position state to an RL agent's features improves intraday trading. |
| 2026-11-12 | Guo et al. — [FutureQuant Transformer for Futures Markets](https://arxiv.org/abs/2505.05595) | Transformer on futures LOB data forecasts the price range and volatility, not a point price. |
| 2026-11-12 | Hanifan et al. — [Time Matters: Urgency and Reaction Speed in Automated Traders](https://arxiv.org/abs/2103.00600) | Simulated LOB market shows reaction speed and deadline urgency change which trading agent wins. |
| 2026-11-12 | Holý & Černý — [Bertram's Pairs Trading Strategy with Bounded Risk](https://arxiv.org/abs/2102.04160) | Optimal OU entry/exit thresholds that maximise profit per unit time under a cap on profit volatility. |
| 2026-11-12 | Hsieh — [Robustness of Double Linear Trading with Transaction Costs](https://arxiv.org/abs/2209.12383) | A 'robust positive expected gain' trading rule loses that property once transaction costs are included; gives the conditions that keep it. |
| 2026-11-12 | Ibikunle et al. — [Data-driven Measures of High-frequency Trading](https://arxiv.org/abs/2405.08101) | ML maps public intraday data to proprietary Nasdaq HFT labels, giving daily liquidity-supplying vs demanding HFT measures for all US stocks. |
| 2026-11-12 | Jafree et al. — [When AI Trading Agents Compete: Adverse Selection of Meta-Orders](https://arxiv.org/abs/2510.27334) | RL market maker in a Hawkes LOB learns to adversely select medium-frequency metaorders. |
| 2026-11-12 | Kang — [Optimal Signal Extraction from Order Flow: A Matched Filter Perspective](https://arxiv.org/abs/2512.18648) | Normalise order flow by the scale that matches who generates it: market cap for institutions, traded value for VWAP-style flow. |
| 2026-11-12 | Karpe — [Key Problems in Algorithmic Trading and Recent Progress](https://arxiv.org/abs/2006.05515) | Short survey of optimal execution, order placement and price impact, and ML approaches to each. |
| 2026-11-12 | Khapko & Zoican — [Do Speed Bumps Curb Low-latency Trading?](https://arxiv.org/abs/1910.03068) | Lab market: asymmetric speed bumps cut investment in speed by only about 20%; symmetric ones do nothing. |
| 2026-11-12 | Khubiev & Semenov — [Deep Learning Models Meet Financial Data Modalities](https://arxiv.org/abs/2504.13521) | How to feed candles, order statistics, LOB and news into deep models for trading signals. |
| 2026-11-12 | Krause & Calliess — [End-to-End Policy Learning of a Statistical Arbitrage Autoencoder](https://arxiv.org/abs/2402.08233) | Autoencoder replaces PCA for building the stat-arb residual and is trained end to end on the trading policy. |
| 2026-11-12 | Lalor & Swishchuk — [Algorithmic and HFT Problems for Semi-Markov and Hawkes Jump-Diffusion Models](https://arxiv.org/abs/2409.12776) | Optimal acquisition, liquidation and market making under non-Markovian (semi-Markov, Hawkes) jump-diffusion price models. |
| 2026-11-12 | Li & Tourin — [Optimal Pairs Trading with Time-Varying Volatility](https://arxiv.org/abs/2111.02834) | Pairs-trading weights by stochastic control when the spread has CEV-type volatility. |
| 2026-11-12 | Monga — [Automated Market Making and Decentralized Finance](https://arxiv.org/abs/2407.16885) | Thesis: liquidity-taking and liquidity-provision strategies for concentrated-liquidity AMMs. |
| 2026-11-12 | Naga et al. — [Decision Trees for Intuitive Intraday Trading Strategies](https://arxiv.org/abs/2405.13959) | Per-stock decision trees over technical indicators for NIFTY50 intraday rules. Low priority. |
| 2026-11-12 | Nagy et al. — [Asynchronous Deep Double Duelling Q-Learning for Signal Execution in LOB Markets](https://arxiv.org/abs/2301.08688) | RL agent in ABIDES turns a high-frequency alpha signal into individual limit-order placements, beating a naive execution. |
| 2026-11-12 | Neufeld et al. — [Robust Statistical Arbitrage with Deep Neural Networks](https://arxiv.org/abs/2203.03179) | Neural nets find stat-arb strategies that stay profitable under model ambiguity, without needing cointegrated pairs. |
| 2026-11-12 | Ning & Lee — [Advanced Statistical Arbitrage with Reinforcement Learning](https://arxiv.org/abs/2403.12180) | Build spreads by minimising an empirical mean-reversion time, then trade them with model-free RL. |
| 2026-11-12 | Ntakaris et al. — [Optimum Output LSTM Cell for HFT Forecasting](https://arxiv.org/abs/2304.09840) | LSTM variant that picks its best internal gate/state as output, tested on LOB mid-price forecasting. |
| 2026-11-12 | Rahman & Upadhye — [Hybrid VAR and Neural Network Model for OFI Prediction](https://arxiv.org/abs/2411.08382) | Forecast order flow imbalance itself: VAR for the linear part, a neural net on the residuals. |
| 2026-11-12 | Schaurecker et al. — [Maximizing Battery Storage Profits via High-Frequency Intraday Trading](https://arxiv.org/abs/2504.06932) | Rolling-intrinsic battery trading on the intraday power LOB. Off-asset-class. |
| 2026-11-12 | Spears et al. — [Investment Sizing with Deep Learning Prediction Uncertainties (Eurodollar Futures)](https://arxiv.org/abs/2007.15982) | Size each trade by the model's own prediction uncertainty; improves Sharpe in high-frequency Eurodollar futures. |
| 2026-11-12 | Suchato et al. — [An Application of the OU Process to Pairs Trading](https://arxiv.org/abs/2412.12458) | OU-based pairs signals underperform a naive rolling z-score on risk-adjusted terms, likely from non-stationary pairs. |
| 2026-11-12 | Wang et al. — [Intraday Trading Strategy for the Chinese Stock Market](https://arxiv.org/abs/2103.13507) | Markowitz weights plus MLP price prediction under China's T+1 rule. Low priority. |
| 2026-11-12 | Xing — [Singular Stochastic Control for Optimal Pairs Trading with Proportional Costs](https://arxiv.org/abs/1911.10450) | Jointly optimal trade times and sizes for a cointegrated pair under proportional transaction costs. |
| 2026-11-12 | Xu & Cheng — [Are Large Traders Harmed by Front-running HFTs?](https://arxiv.org/abs/2211.06046) | An HFT that predicts a large trader's flow always front-runs, yet the large trader gains when noise trading is high or the prediction is vague. |
| 2026-11-12 | Yagi et al. — [Trading Strategies of a Leveraged ETF in a Continuous Double Auction Market](https://arxiv.org/abs/2010.13036) | Agent-based test of how a leveraged ETF should execute its rebalancing to add the least volatility to the underlying. |
| 2026-11-12 | Yang & Malik — [Reinforcement Learning Pair Trading: A Dynamic Scaling Approach](https://arxiv.org/abs/2407.16103) | RL sizes pair-trade positions dynamically; tested on crypto. |
| 2026-11-12 | Zhang — [Pairs Trading with Nonlinear and Non-Gaussian State Space Models](https://arxiv.org/abs/2005.09794) | Treat the spread as a latent state with nonlinear mean reversion and heteroskedastic shocks; trade on the filtered spread. |
| 2026-11-12 | Zhang et al. — [ClusterLOB: Clustering Orders in Limit Order Books](https://arxiv.org/abs/2504.20349) | Cluster market-by-order events into directional, opportunistic and market-making flow; per-cluster OFI gives better signals. |
| 2026-11-12 | Zhao et al. — [Label Unbalance in High-frequency Trading](https://arxiv.org/abs/2503.09988) | After costs, profitable HFT labels are rare; imbalance-aware training improves deep return prediction. |
| 2026-11-12 | Zhou et al. — [High-Frequency Trading on Decentralized On-Chain Exchanges](https://arxiv.org/abs/2009.14021) | Formalises and measures sandwich attacks (front- plus back-running) on AMM exchanges. Crypto-only. |
| 2026-11-12 | Zhou — [Application of Black-Litterman Bayesian in Statistical Arbitrage](https://arxiv.org/abs/2406.06706) | Feed pairs-trading signals in as Black-Litterman views to get a portfolio that holds up in stressed markets. |
| 2026-11-12 | Zhuang et al. — [Quantum Quantitative Trading: High-Frequency Statistical Arbitrage](https://arxiv.org/abs/2104.14214) | Quantum algorithm for stat-arb cointegration tests with claimed speed-up. Not actionable. |
| 2026-11-15 | Bayraktar et al. — [Price-impact Martingale optimal transport](https://arxiv.org/abs/2611.17247) | — |
| 2026-11-15 | Hirsch et al. — [Improving Algorithmic Trading for BESS on Intraday Electricity Markets through Distributional Price Forecasts](https://arxiv.org/abs/2611.17170) | — |
| 2026-11-15 | Gamrani & Pham — [Media Trading with Censored Auction Prices: A Stochastic Control and Reinforcement Learning Approach](https://arxiv.org/abs/2611.16992) | — |
| 2026-11-15 | Fabi & Leloup — [Verifiable Settlement and Pricing for Local Energy Markets: Architecture and Deployment on Hyperledger Besu](https://arxiv.org/abs/2611.16495) | — |
| 2026-11-15 | Mensah et al. — [Dynamic Scenario-Based Portfolio Optimization for Multi-Asset ETFs](https://arxiv.org/abs/2611.16540) | — |
| 2026-11-15 | Huang — [TAPES: Terminal Adjoint-Propagated Error Scheduling for Financial Diffusion Samplers](https://arxiv.org/abs/2611.16484) | — |
| 2026-11-15 | Choulli & Elazkany — [Novel Esscher concepts for informational risks and valuation in market models under random horizon](https://arxiv.org/abs/2611.16129) | — |
| 2026-11-16 | Bayer et al. — [Local Stochastic Volatility Iterations](https://arxiv.org/abs/2611.18214) | — |
| 2026-11-16 | Yang et al. — [Who Should Be on the Panel? Task-Conditioned Persona Selection for LLM Trading Agents](https://arxiv.org/abs/2611.18150) | — |
| 2026-11-16 | Prado et al. — [DECODE: Decomposable Environments for COntrolled Sequential-Decision Evaluation](https://arxiv.org/abs/2611.18367) | — |
| 2026-11-16 | Chassagneux et al. — [Well-Posedness of Semimartingale Optimal Transport with Partial Marginal Constraints for Model Calibration](https://arxiv.org/abs/2611.17902) | — |
| 2026-11-17 | Caglar et al. — [Stochastic Modelling of High-frequency (HF) Crypto Limit Order Book (LOB) with General Compound Marked Hawkes Process](https://arxiv.org/abs/2611.20839) | — |
| 2026-11-17 | Supriadi — [Dynamic Spatio-Temporal Graph Attention Networks with Nested Clustered Optimization for Multi-Asset Portfolios](https://arxiv.org/abs/2611.19903) | — |
| 2026-11-17 | Borrageiro — [Markets for Compute and Inference: Structure, Financing, and Risk Transfer](https://arxiv.org/abs/2611.20242) | — |
| 2026-11-17 | Wang et al. — [AllocFlow: End-to-End Portfolio Trading Action Generation from Raw Market Data](https://arxiv.org/abs/2611.19937) | — |
| 2026-11-17 | Adachi & Hara — [Toward an Admissibility Theory of Aharonov--Bohm Arbitrage](https://arxiv.org/abs/2611.19870) | — |
| 2026-11-17 | Bansal et al. — [PIRanNN: Random-Feature Pricing and Calibration under Jump-Diffusion and Stochastic-Volatility Models](https://arxiv.org/abs/2611.19792) | — |
| 2026-11-17 | Kaissi — [Strategic Repayment and Latent Fragility in Financial Networks: Why Banks Withhold Payable Liquidity](https://arxiv.org/abs/2611.21262) | — |
| 2026-11-17 | Dominguez — [A Second Order Transport Scheme for Dynamic Portfolio Subspaces under a Varying Risk Metric](https://arxiv.org/abs/2611.20911) | — |
| 2026-11-17 | Hu et al. — [Beyond Marginal Risk: ESG and Multidimensional Fragility in Equity Markets](https://arxiv.org/abs/2611.20589) | — |
| 2026-11-17 | Zhang — [Mollification Regularization and Asymptotic Correction for Analytical Expansion of BSDEs with Non-Smooth Terminal Conditions. I. Theory](https://arxiv.org/abs/2611.20550) | — |
| 2026-11-17 | Kim & Zhou — [EWMA Principal Eigenportfolios of Equity Returns: Market Representation and Beta-Hedging Performance](https://arxiv.org/abs/2611.20363) | — |
| 2026-11-18 | Afroz et al. — [Revisiting Equity-Bond Diversification under Tail Risk and Structural Market Change: Evidence from Global ETFs and Model-Implied Option Prices](https://arxiv.org/abs/2611.21897) | — |
| 2026-11-18 | Chalvatzis — [Which Past Matters? Training History and Multi-Forecast Horizon in Equity Transformers](https://arxiv.org/abs/2611.23126) | — |
| 2026-11-18 | Chen et al. — [Beyond Strike Remapping: Conditional-Gamma Pricing of Leveraged ETF Options under Local Volatility](https://arxiv.org/abs/2611.22604) | — |
| 2026-11-19 | Ramachandran — [Algorithmic Market Making Can Lead to Rough Volatility Through the Order Book](https://arxiv.org/abs/2611.24028) | — |
| 2026-11-19 | Itkin & Muravey — [Spectral Pricing of Corridor Products under Layered Local Volatility](https://arxiv.org/abs/2611.23587) | — |
| 2026-11-19 | Glasserman et al. — [Total Positivity Properties of American Options](https://arxiv.org/abs/2611.23495) | — |
| 2026-11-19 | Larsen — [Stock bubbles in limited participation models with power utilities](https://arxiv.org/abs/2611.24912) | — |
| 2026-11-19 | Wu et al. — [Vibe-Trading: Towards Agent-Native Trading](https://arxiv.org/abs/2611.24845) | — |
| 2026-11-19 | Kozlova & Yeomans — [Sensitivity analysis in real options studies: systematic review and recommendations](https://arxiv.org/abs/2611.24266) | — |
| 2026-11-19 | Chen et al. — [When Price Charts Rhyme: Historical Visual Retrieval for Stock Return Prediction](https://arxiv.org/abs/2611.23723) | — |
| 2026-11-20 | Qureshi — [Trading Before a Committed Rebalance](https://arxiv.org/abs/2611.25762) | — |
| 2026-11-20 | Grasselli et al. — [A joint framework for SPX, VIX and VXX](https://arxiv.org/abs/2611.25047) | — |
| 2026-11-20 | Kozhevnikov — [Optimal Control in Pairs Trading with Negative-Power Utility](https://arxiv.org/abs/2611.26568) | — |
| 2026-11-20 | Schlegel & Mamageishvili — [Path-Independent Deleveraging Rules](https://arxiv.org/abs/2611.26623) | — |
| 2026-11-20 | Qadi et al. — [A Three-Factor Hull-White Scenario Generator for Macro-Financial Stress Forecasting](https://arxiv.org/abs/2611.26200) | — |
| 2026-11-20 | Daya et al. — [Feasible sub-replicating portfolios for basket options via the block rearrangement algorithm](https://arxiv.org/abs/2611.26119) | — |
| 2026-11-20 | Laloux & Srinivasan — [Neckpinches in a Positively Curved Market: Ricci Flow with Surgery on the Nikkei-225](https://arxiv.org/abs/2611.25860) | — |
| 2026-11-20 | Cai et al. — [Auto-Alpha: A Framework for Autonomous Factor Research](https://arxiv.org/abs/2611.25732) | — |
| 2026-11-20 | Hoshisashi — [Quantum Calibration of Local-Volatility Surfaces from Sparse Option Quotes](https://arxiv.org/abs/2611.25344) | — |
| 2026-11-23 | Ranco — [Do Econophysics-Inspired Inputs Improve Neural Covariance Forecasting? A Leakage-Free Walk-Forward Study of Intraday DJIA Data](https://arxiv.org/abs/2611.27616) | — |
| 2026-11-23 | Kratsios et al. — [Reconstructing risk preferences from data](https://arxiv.org/abs/2611.27692) | — |
| 2026-11-23 | Miao et al. — [Risk sharing for background risk models with infinite mean](https://arxiv.org/abs/2611.27485) | — |
| 2026-11-23 | Ruelloux et al. — [Nonlinear Shrinkage for Higher Moments Estimation in Large Portfolios](https://arxiv.org/abs/2611.27274) | — |
| 2026-11-24 | Wang et al. — [Marked INAR model and the rough Hawkes--Heston limit](https://arxiv.org/abs/2611.29565) | — |
| 2026-11-24 | Chen et al. — [Modeling Joint Tail Risk and Dependence for Cryptocurrencies via a Copula-Based Semiparametric Framework](https://arxiv.org/abs/2611.28524) | — |
| 2026-11-24 | Singh et al. — [Know When to Abstain: Conformal Confidence Estimation for Text-to-SQL](https://arxiv.org/abs/2611.31190) | — |
| 2026-11-24 | Zhao et al. — [Design an Algorithmic Stablecoin based on a Predictive PID Controller](https://arxiv.org/abs/2611.30982) | — |
| 2026-11-24 | Xu — [Robust bounds for American fixed-strike lookback puts](https://arxiv.org/abs/2611.30980) | — |
| 2026-11-24 | Valeyre — [Cleaning correlation matrices with external information: the Maximum Variance estimat](https://arxiv.org/abs/2611.30843) | — |
| 2026-11-24 | Gawronsky — [CCFinance: Reconstructing Financial News Samples from Web Archives](https://arxiv.org/abs/2611.30737) | — |
| 2026-11-24 | Liu & Zheng — [Do Candlestick Charts Suffice? The Incremental Economic Value of Technical Indicators in Stock Return Prediction](https://arxiv.org/abs/2611.30584) | — |
| 2026-11-24 | Chen — [Wasserstein Penalisation as an Endogenous Breadth Constraint in Penalised Mean-Variance Portfolio Selection](https://arxiv.org/abs/2611.30046) | — |
| 2026-11-25 | Colombi et al. — [Delta-Vega Hedging with Deep Reinforcement Learning: From Simulation to Reality](https://arxiv.org/abs/2611.32790) | — |
| 2026-11-25 | Filipovic & Tissot-Daguette — [A Kernel Framework for Linear Operator Equations](https://arxiv.org/abs/2611.31626) | — |
| 2026-11-25 | Gawronsky — [Pretrained Tabular Features and the Measurement of Financial Proximity](https://arxiv.org/abs/2611.31491) | — |
| 2026-11-25 | Sepp & Rakhmonov — [Rough log-normal stochastic volatility with quadratic drift: second-moment stability and the martingale property under positive correlation](https://arxiv.org/abs/2611.32791) | — |
| 2026-11-25 | Cesarone et al. — [Semivariance and Semivolatility in Portfolio Selection: A Unified Framework for Downside-Risk Portfolio Models](https://arxiv.org/abs/2611.32638) | — |
| 2026-11-25 | Wang et al. — [Dynamic stochastic multi-attribute group decision-making based on fractional-order stochastic dominance criteria](https://arxiv.org/abs/2611.32488) | — |
| 2026-11-26 | Jacquier et al. — [Large deviations for integrated exponentials of Gaussian Volterra processes - application to variance options](https://arxiv.org/abs/2611.34567) | — |
| 2026-11-26 | Zhu et al. — [Graph-Informed Deep Factor Model for Statistical Arbitrage](https://arxiv.org/abs/2611.34209) | — |
| 2026-11-26 | He — [The Information Content of News Embeddings](https://arxiv.org/abs/2611.33458) | — |
| 2026-11-26 | Liao & Agarwal — [Modelling and Calibration of Climate-Related Credit Risk Under the Emissions Trading System](https://arxiv.org/abs/2611.34771) | — |
| 2026-11-26 | Lessard et al. — [Distance from the Truth: Why Fragmented Merchant Underwriting Misses Risk, and What Source-Attributable Evidence Changes](https://arxiv.org/abs/2611.34696) | — |
| 2026-11-26 | Cerqueti et al. — [Rank-size analysis of optimal portfolio weights with a reverse-engineering application](https://arxiv.org/abs/2611.34171) | — |
| 2026-11-30 | Meister — [Generalised Market Impact for Equities and Derivatives](https://arxiv.org/abs/2611.37685) | — |
| 2026-11-30 | Bencsik et al. — [LLM Agent Performance on Obfuscated Financial Data](https://arxiv.org/abs/2611.37177) | — |
| 2026-11-30 | Giri & Zheng — [Expected Shortfall under the Asymmetric Laplace Working Likelihood in Bayesian Quantile Regression](https://arxiv.org/abs/2611.36770) | — |
| 2026-12-01 | Dubach — [Earnings Price Discovery Outside Regular Hours: Evidence from S&P 1500 Releases, 2016-2026](https://arxiv.org/abs/2611.39750) | — |
| 2026-12-01 | Onofri et al. — [High-Frequency Financial Data for Public Randomness](https://arxiv.org/abs/2611.38999) | — |
| 2026-12-01 | Chaouch & Bouchentouf — [Conditional Extreme Market Risk Forecasting from Intraday Return Curves](https://arxiv.org/abs/2611.38974) | — |
| 2026-12-01 | Khalil & Leung — [Model Order Selection for Overparameterized Hidden Markov Models](https://arxiv.org/abs/2611.38469) | — |
| 2026-12-01 | Ataei et al. — [Two Faces of Financial Chaos](https://arxiv.org/abs/2611.41833) | — |
| 2026-12-01 | Li et al. — [A Portfolio Underwriting AMM for Tail Liquidity in Rare-Event Prediction Markets](https://arxiv.org/abs/2611.41626) | — |
| 2026-12-01 | Li & Xu — [The Pairing Bias: Pricing and Liquidity Distortions in Graph-Structured Markets](https://arxiv.org/abs/2611.41622) | — |
| 2026-12-01 | Barski et al. — [An Explicit Distributional Representation for the SABR Model via Explosive Diffusions](https://arxiv.org/abs/2611.40813) | — |
| 2026-12-01 | Mandal — [Does News Sentiment Add to Return Forecasts? A Leakage-Controlled Walk-Forward Evaluation with Market-Aligned Labels](https://arxiv.org/abs/2611.40394) | — |
| 2026-12-01 | Renani & Sevcovic — [Adaptive Time Stepping and Dynamic Penalty for American Put Options under the Bates Model](https://arxiv.org/abs/2611.39031) | — |
| 2026-12-01 | Misirpashayev — [Constructive Model-Free Lower Bound for Bermudan Options](https://arxiv.org/abs/2611.38922) | — |
| 2026-12-01 | Zhang — [Unanimously Bullish: Correlated Bias Among Independent LLM Trading Signals, and Why Per-Call and Portfolio Scoring Disagree](https://arxiv.org/abs/2611.38503) | — |
| 2026-12-01 | Lin et al. — [Optimal transport and risk measurement for order statistics](https://arxiv.org/abs/2611.39372) | — |
| 2026-12-01 | He & Rachev — [When Does Learning Improve Correlation Mixtures for Value-at-Risk and Expected Shortfall?](https://arxiv.org/abs/2611.39301) | — |
| 2026-12-01 | Chan & Lee — [QuantCortex: Auditing Financial ML Backtests with Evaluation Contracts and Executable Checks](https://arxiv.org/abs/2611.39297) | — |
| 2026-12-01 | Han & Qu — [FinRegimeBench: Evaluation Protocols Change Conclusions in Self-Supervised Market Regime Identification](https://arxiv.org/abs/2611.39172) | — |
| 2026-12-01 | Foley et al. — [NoLBERT Calls It: What Managers Will Say, and When the Market Knows It](https://arxiv.org/abs/2611.41813) | — |
| 2026-12-01 | Lim & Zhang — [Random Basket Quotes: Minimax Distributional Recovery and Price Estimation](https://arxiv.org/abs/2611.41688) | — |
| 2026-12-01 | Li & Xu — [When the Peg Breaks: Modeling and Measuring Stablecoin Depeg Losses across DeFi](https://arxiv.org/abs/2611.41377) | — |
| 2026-12-03 | Deep & Rachev — [The critical transaction cost in market impact games: a proof for convex decay kernels, and counterexamples](https://arxiv.org/abs/2612.01403) | — |
| 2026-12-03 | Nechepurenko — [Settlement Observability under CFTC Section 16.03: Part I: What the Disclosure Record Can Identify](https://arxiv.org/abs/2612.01108) | — |
| 2026-12-03 | Liu — [Volatility of volatility and leverage under infinite-variation jumps: a square-root law](https://arxiv.org/abs/2612.00542) | — |
| 2026-12-03 | Zhang — [Options Flow in Spot Crypto ETFs Does Not Predict the Weekend: A Pre-Specified Null, a Contrarian Lead, and a Frozen Forward Test](https://arxiv.org/abs/2612.02319) | — |
| 2026-12-03 | Zhang — [Testing the Premises Behind Popular Technical-Analysis Scripts under Pre-Registration](https://arxiv.org/abs/2612.02302) | — |
| 2026-12-03 | Zhang — [Exact finite superhedging on conditional return supports under trading constraints](https://arxiv.org/abs/2612.01659) | — |
| 2026-12-03 | Nakajima — [A Note on Geometric Spot Response and Smile Transport](https://arxiv.org/abs/2612.01555) | — |
| 2026-12-03 | Becherer et al. — [Super- and Quadratic-Hedging Mean-Field Games as Risk Aversion Limits of Portfolio Games](https://arxiv.org/abs/2612.00558) | — |
| 2026-12-03 | Hamad et al. — [Does End-to-End Portfolio Optimization Always Need Constrained Decision-Focused Learning?](https://arxiv.org/abs/2612.02021) | — |
| 2026-12-03 | Scheuch & Voigt — [The construction premium](https://arxiv.org/abs/2612.01559) | — |
| 2026-12-03 | Huber — [Pathwise Non-Uniqueness of the Rough CIR and the Rough Heston Model](https://arxiv.org/abs/2612.01310) | — |
| 2026-12-03 | Li et al. — [Uniform Estimation of Portfolio Fourth Moments in a Basis of Sign Symmetry](https://arxiv.org/abs/2612.01061) | — |
| 2026-12-04 | Che et al. — [Observable-Augmented Martingale Optimal Transport for Robust Pricing and Hedging of Multi-Asset Exotics](https://arxiv.org/abs/2612.02887) | — |
| 2026-12-04 | Valeyre — [Diffusion of the correlation matrix of stock returns: empirical patterns and a model driven by the volatility of risk factors](https://arxiv.org/abs/2612.04096) | — |
| 2026-12-04 | Gupta — [Contract Rolls Change the Persistence Benchmark for Commodity Futures Forecasts](https://arxiv.org/abs/2612.04031) | — |
| 2026-12-04 | Dhan & Natarajan — [VolSDEFactor: Learning Symbolic Factors for Stochastic Volatility Forecasting](https://arxiv.org/abs/2612.03947) | — |
| 2026-12-04 | Yadav & Petrat — [Geometry-Adapted Spectral Pricing of Two-Asset Knockout Options](https://arxiv.org/abs/2612.03885) | — |
| 2026-12-04 | Wołyniak & Ślepaczuk — [From Forecast Error to Trading Outcomes: A Chronological Decision-Layer Evaluation of Frozen Models in Hourly Bitcoin](https://arxiv.org/abs/2612.03609) | — |
| 2026-12-04 | Chen et al. — [Modeling and Forecasting Financial Tail Risk with Scale-Mixture Skew-t Innovations](https://arxiv.org/abs/2612.02999) | — |
| 2026-12-04 | Dhana et al. — [Mean-Reverting Neural Controlled Stochastic Differential Equations for Financial Volatility Forecasting](https://arxiv.org/abs/2612.05357) | — |
| 2026-12-05 | Yang — [The Consensus Trap: LLM-Driven Algorithmic Trading, Crowding, and Fragility in Digital Asset Markets](https://arxiv.org/abs/2612.05866) | — |
| 2026-12-05 | Backhoff et al. — [On propagation of (strong-)convexity by real martingale diffusions](https://arxiv.org/abs/2612.05905) | — |
| 2026-12-05 | Liu — [Do Large Language Models Chase Trends? Evidence from Look-Ahead-Free Daily Forecasts of the Nasdaq-100](https://arxiv.org/abs/2612.04972) | — |
| 2026-12-07 | Chen et al. — [BATTLE: Belief-Augmented Two-Timescale Learning Algorithm for General-Sum Stochastic Games and its Application in Algorithmic Collusion](https://arxiv.org/abs/2612.07868) | — |
| 2026-12-07 | Lucic — [(Convex) order restored: Gatheral conjecture in uncorrelated models](https://arxiv.org/abs/2612.07824) | — |
| 2026-12-07 | Fairbanks — [Perpetual Preferred Equity Against Bitcoin: A Closed-Form Structural Credit Model](https://arxiv.org/abs/2612.07739) | — |
| 2026-12-07 | Backer et al. — [Beyond classical diffusion: Do quantum walks improve the characterization of option prices?](https://arxiv.org/abs/2612.07502) | — |
| 2026-12-07 | Itkin — [Nonlinear range accruals under time-dependent local volatility](https://arxiv.org/abs/2612.06837) | — |
| 2026-12-08 | Tiwari — [One Order, One Vote: How GRPO's Reward Normalization Reweights an Execution Desk, Measured Exactly](https://arxiv.org/abs/2612.09851) | — |
| 2026-12-08 | Deschatre et al. — [Common shock multivariate Hawkes processes and multiscale statistical calibration](https://arxiv.org/abs/2612.11615) | — |
| 2026-12-08 | Gonchar et al. — [Context Trading in the G20 Context](https://arxiv.org/abs/2612.08823) | — |
| 2026-12-08 | Nunes & Teigão — [Option Pricing and Market Calibration of Merton-Garman Stochastic Volatility via Feynman Path Integrals and Neural Surrogates](https://arxiv.org/abs/2612.09638) | — |
| 2026-12-08 | Qureshi & Blanchet — [Forecasting Index Rebalancing with Private Inventories](https://arxiv.org/abs/2612.11507) | — |
| 2026-12-08 | Dhiman & Thakur — [Cost-aware inventory control in RFQ markets](https://arxiv.org/abs/2612.10372) | — |
| 2026-12-08 | Nechepurenko — [Bounds on Trading Exposure in Event Contracts: Position Limits, Accountability Levels, and Incentives to Influence Outcomes](https://arxiv.org/abs/2612.10349) | — |
| 2026-12-08 | Renani & Sevcovic — [A High-Order Compact ADI--IMEX Penalty Method for American Put Option Pricing under the Bates Stochastic Volatility Jump-Diffusion Model](https://arxiv.org/abs/2612.10106) | — |
| 2026-12-08 | Itkin — [Spectral pricing of Parisian options under piecewise-constant local volatility](https://arxiv.org/abs/2612.09863) | — |
| 2026-12-08 | Juszczuk et al. — [Environmental, Social, and Governance-aware portfolio investing in the presence of the risk-free asset and cardinality constraint](https://arxiv.org/abs/2612.09652) | — |
| 2026-12-08 | Hu et al. — [Structural Attention and Sentiment](https://arxiv.org/abs/2612.09376) | — |
| 2026-12-08 | Bai et al. — [Beyond the Final IC: Recording and Benchmarking the Process of LLM Alpha Mining with QBX](https://arxiv.org/abs/2612.10760) | — |
| 2026-12-09 | Cheung et al. — [Adverse Selection and Fill Timing in Limit Orders: A Dynamic Competing-Risks Framework](https://arxiv.org/abs/2612.12087) | — |
| 2026-12-09 | Lorig — [Optimal Minting and Redemption of the Ethena Yield-Bearing Stablecoin](https://arxiv.org/abs/2612.11941) | — |
| 2026-12-09 | Scholl & Paulusch — [The Fundamental Matrix: Diversification, the Square-Root Formula, and Manifolds of Constant Risk](https://arxiv.org/abs/2612.13479) | — |
| 2026-12-09 | Ozimek — [Performance as a Path: Function-on-Scalar and Scalar-on-Function Regression for Comparing Trading-Strategy Backtest Paths](https://arxiv.org/abs/2612.13072) | — |
| 2026-12-09 | Wang et al. — [Learning tilt intensity and direction in end-to-end portfolio optimization with dual-space governance](https://arxiv.org/abs/2612.12578) | — |
| 2026-12-10 | Luchetti & Cerqueti — [Semantic Dispersion in Earnings Conference Calls and Stock Market Reactions](https://arxiv.org/abs/2612.14020) | — |
| 2026-12-10 | Lange & Ralph — [Poisson optimal stopping and its high-intensity limit](https://arxiv.org/abs/2612.14872) | — |
| 2026-12-10 | Gupta — [When Does Hindsight Supervision Help Commodity Futures Forecasting? Evidence from Matched Neural Controls, Latent Factor Audits, and Signal-to-Noise Transitions](https://arxiv.org/abs/2612.14486) | — |
| 2026-12-10 | Xiang et al. — [Understanding Stablecoin Depegging through Role-Aware Fund Flow Analysis](https://arxiv.org/abs/2612.14298) | — |
| 2026-12-11 | Mafrur et al. — [Screening and Monitoring AI Agents in a Permissionless Market: Evidence from Two Snapshots of ERC-8004 on 13 Blockchains](https://arxiv.org/abs/2612.15892) | — |
| 2026-12-11 | Mijatović et al. — [Optimal time to sell a stock in the presence of gap, default and volatility risks](https://arxiv.org/abs/2612.16306) | — |
| 2026-12-11 | Kim & Wong — [Robust Stochastic Optimization in Diffusion Markets](https://arxiv.org/abs/2612.16151) | — |
| 2026-12-11 | Zhao et al. — [Asymmetric Information-Based Stock Trading Statistical Modeling and Data Analysis: An Information Transmission Approach](https://arxiv.org/abs/2612.16128) | — |
| 2026-12-11 | Gao & Wang — [Exact Simulation of the SABR Model: The General Case](https://arxiv.org/abs/2612.15979) | — |
| 2026-12-14 | Cartea et al. — [Market Making and Informed Trading: Leakage of Information and Adverse Selection](https://arxiv.org/abs/2612.18365) | — |
| 2026-12-14 | Balter — [A Base-Anchored Representation of Fitted Loss Models](https://arxiv.org/abs/2612.18974) | — |
| 2026-12-14 | Suwanphibun et al. — [What Can Machine Learning Learn About Bitcoin's Next-Day Direction?](https://arxiv.org/abs/2612.18797) | — |
| 2026-12-14 | Djehiche & Löfdahl — [Feynman-Kac forward-backward interference for quantum option pricing](https://arxiv.org/abs/2612.18482) | — |
| 2026-12-14 | Deng et al. — [Back-running in the continuous-time Kyle-Back model: equilibrium breakdown and recovery](https://arxiv.org/abs/2612.18024) | — |
| 2026-12-14 | Chen et al. — [Expected Returns and Large Language Models](https://arxiv.org/abs/2612.17923) | — |
| 2026-12-15 | Sun et al. — [Passive-Action Residual Flow Matching for Agent-Responsive Limit Order Book Simulation](https://arxiv.org/abs/2612.19711) | — |
| 2026-12-15 | Zhang et al. — [Probabilistic mid-price forecasting with relative order book representations](https://arxiv.org/abs/2612.21695) | — |
| 2026-12-15 | Rolloos — [An Analytical Smile-Based Approximation to Volatility Swaps under Local Volatility](https://arxiv.org/abs/2612.21867) | — |
| 2026-12-15 | Yeo et al. — [Implied Volatility Surface Forecasting Under Earnings-Driven Distribution Shift: Transfer from Ordinary Trading Days](https://arxiv.org/abs/2612.21344) | — |
| 2026-12-15 | Jeon et al. — [Optimal consumption and trading with CRRA utility and proportional costs on two stocks](https://arxiv.org/abs/2612.21309) | — |
| 2026-12-15 | Xu et al. — [Factor-splitting tensor trains for high-accuracy pricing of worst-of autocallables](https://arxiv.org/abs/2612.20293) | — |
| 2026-12-15 | Galkin — [The CDS-Bond Basis in Mature Markets and Implications for Russia](https://arxiv.org/abs/2612.20291) | — |
| 2026-12-15 | Galkin — [Hyperbolic Geometry of Correlation](https://arxiv.org/abs/2612.20289) | — |
| 2026-12-15 | Marinelli — [On some approximations of measures and of option prices](https://arxiv.org/abs/2612.20166) | — |
| 2026-12-15 | Neuman — [Quantum Estimation of Feynman-Kac Functionals](https://arxiv.org/abs/2612.20143) | — |
| 2026-12-15 | Supriadi — [Multi-Period Portfolio Optimization via Spatio-Temporal Graph Attention Networks for Tactical Wealth Accumulation](https://arxiv.org/abs/2612.19974) | — |
| 2026-12-15 | Itkin & Muravey — [Spectral pricing of Asian options under tiled local volatility](https://arxiv.org/abs/2612.19691) | — |
| 2026-12-15 | Fan et al. — [Epstein--Zin utility maximization over a finite horizon in unbounded financial markets](https://arxiv.org/abs/2612.19662) | — |
| 2026-12-16 | Kim et al. — [LEXICON: Making Factors Talk with Language-Grounded Anchors in Stock Return Prediction](https://arxiv.org/abs/2612.23417) | — |
| 2026-12-16 | Tokaeva & Shatilovich — [A Prediction Market Model with Continuous-Time Forecasts](https://arxiv.org/abs/2612.23296) | — |
| 2026-12-16 | Ma & Chen — [Can a Fund Deliver a Forecast?](https://arxiv.org/abs/2612.23261) | — |
| 2026-12-16 | Molent — [Real options with endogenous technical expiry: a hybrid numerical approach to LPG conversion](https://arxiv.org/abs/2612.24839) | — |
| 2026-12-16 | Chouhan & D — [Inefficiency and Redistribution in a Partial-Information Relative-Performance Portfolio Game](https://arxiv.org/abs/2612.24148) | — |
| 2026-12-17 | Kim et al. — [Oligopolistic Kyle Models: Discrete-Time Limits and Continuous-Time Admissibility](https://arxiv.org/abs/2612.25661) | — |
| 2026-12-17 | Coz et al. — [Field theory and intrinsic metric of the implied volatility surface](https://arxiv.org/abs/2612.25552) | — |
| 2026-12-17 | Pandey — [TickSSM 3: Nested Multi-Horizon Order-Flow Forecasting with Fused Continuous-Time Scans](https://arxiv.org/abs/2612.26164) | — |
| 2026-12-17 | Jeannerod et al. — [On the Geometry of Signal-Driven Allocations: Between Mean-Variance and Isotropy](https://arxiv.org/abs/2612.26674) | — |
| 2026-12-17 | Zhang — [Robust hedging of variance-budget claims with fixed-date variance options](https://arxiv.org/abs/2612.26659) | — |
| 2026-12-17 | Karbach — [Sharp upper bounds for Bermudan puts from European option smiles](https://arxiv.org/abs/2612.26498) | — |
| 2026-12-17 | García-Azpeitia — [Equilibrium Prices in Heterogeneous Financial Markets: A Free Energy Approach](https://arxiv.org/abs/2612.26053) | — |
| 2026-12-18 | Chartier & Ehrhardt — [AFPA: Alternating FBSDE--PINN Algorithm for Structural Carbon Allowance Pricing](https://arxiv.org/abs/2612.29093) | — |
| 2026-12-18 | Fan & Xu — [Optimal Insurance Design with an Intractable Claim under Dependence Ambiguity](https://arxiv.org/abs/2612.28862) | — |
| 2026-12-18 | Oda & Izumi — [Undated but Datable: Masked Bond-Market News and the Limits of LLM Backtests](https://arxiv.org/abs/2612.28838) | — |
| 2026-12-18 | Chernonog & Goldberg — [Conic Reformulations and Lagrangian Decomposition for the Multiproduct Newsvendor Problem with a Fixed-Cost Budget Constraint](https://arxiv.org/abs/2612.28446) | — |
| 2026-12-18 | Cheng et al. — [Calibrating Local Rough Volatility Models: A Lifted Optimal-Transport Formulation Solved by Neural Operators](https://arxiv.org/abs/2612.28139) | — |
| 2026-12-21 | Muralidharan — [Beyond DeepLOB: Novel Deep Learning Architectures for Mid-Price Prediction of Limit Order Book](https://arxiv.org/abs/2612.31148) | — |
| 2026-12-21 | Armilio et al. — [A Kyle-Back mean-field model with a large population of insiders](https://arxiv.org/abs/2612.30973) | — |
| 2026-12-21 | Zhong et al. — [FNUG: Factor-Neutral Update Gating for Anchored Option Hedging](https://arxiv.org/abs/2612.30542) | — |
| 2026-12-21 | Zhong — [When Shared Inputs Prevent Heavy Tails from Slowing Model Selection: A Minimax Separation](https://arxiv.org/abs/2612.30107) | — |
| 2026-12-22 | Husain & Jaimungal — [Learning to Filter and Control: A Deep FBSDE Approach to Partial Information](https://arxiv.org/abs/2612.32551) | — |
| 2026-12-22 | Floc'h — [Arbitrage-free Bachelier SSVI surfaces and their connection to Normal SABR](https://arxiv.org/abs/2612.34912) | — |
| 2026-12-22 | Li & Zhang — [What Maker Rebates Buy: Trading Volume, Inventory Risk, and the Price of Participation](https://arxiv.org/abs/2612.34895) | — |
| 2026-12-22 | Huang et al. — [Monge maps for the Gromov-Wasserstein problem with a focus on elliptical marginals](https://arxiv.org/abs/2612.32627) | — |
| 2026-12-22 | Chauhan et al. — [Do Large Return Movements Strengthen Global Equity Connectedness? Evidence from Developed Markets and India](https://arxiv.org/abs/2612.32135) | — |
| 2026-12-22 | Cao — [How Much Do You Earn as a Stock Trader? Investment Performance, Trading Costs, and the Implicit Wage of Individual Investors](https://arxiv.org/abs/2612.31948) | — |
| 2026-12-22 | Chen & Xu — [Rank-dependent utility maximization under a variance constraint](https://arxiv.org/abs/2612.31908) | — |
| 2026-12-22 | Didier et al. — [Parameter Selection for Topological Data Analysis of Financial Market Instabilities](https://arxiv.org/abs/2612.31824) | — |
| 2026-12-22 | Gawronsky & Huang — [Beyond Sentiment: Common Risk Factors from Language-Model Representations](https://arxiv.org/abs/2612.33508) | — |
| 2026-12-22 | Tanaka — [Boundary Layer Limits for Markovian Approximations of the Volterra Square-Root Process](https://arxiv.org/abs/2612.34446) | — |
| 2026-12-22 | Gueye — [Smooth finite-dimensional Gaussian approximations of option prices under no-arbitrage constraints: recovering risk-neutral distributions](https://arxiv.org/abs/2612.34317) | — |
| 2026-12-22 | Luzzi et al. — [Optimal Variance Swaps](https://arxiv.org/abs/2612.33918) | — |
| 2026-12-23 | Firoozye & Treleaven — [Online Queue-Position Estimation from Level-2 Order Books Using Level-3 Supervision](https://arxiv.org/abs/2612.36065) | — |
| 2026-12-23 | Achitouv & Farmachidi — [Financial Contagion Dynamics: An Effective-Network Susceptible-Infected Model](https://arxiv.org/abs/2612.35397) | — |
| 2026-12-23 | Wiedemann et al. — [Neural De-Americanisation for Implied Volatility](https://arxiv.org/abs/2612.37692) | — |
| 2026-12-23 | Li — [Spread Comparative Statics in Finite-Horizon Portfolio Choice with Constant Relative Risk Aversion and Consumption](https://arxiv.org/abs/2612.37101) | — |
| 2026-12-23 | Floc'h — [Taming SANOS: Calibration by Discrete Local Volatility](https://arxiv.org/abs/2612.36993) | — |
| 2026-12-23 | Onofri et al. — [Entropy and Randomness of Financial Time Series: Models, Tests, Applications](https://arxiv.org/abs/2612.36754) | — |
| 2026-12-23 | Bednorz & Łochowski — [Lenglart domination, Hilbert-valued BDG inequalities, and quantitative truncated variation under instant enforcement](https://arxiv.org/abs/2612.35867) | — |
| 2026-12-23 | Fortuna & Szwabiński — [Concealed instability in an extended Ornstein-Uhlenbeck process](https://arxiv.org/abs/2612.37585) | — |
| 2026-12-23 | Azzone et al. — [Additive Mixtures for Fast S&P 500/VIX Joint Calibration](https://arxiv.org/abs/2612.37581) | — |
| 2026-12-23 | Tanaka — [Brownian Information and Numerical Complexity of Markovian Approximations of the Volterra Square-Root Process](https://arxiv.org/abs/2612.37253) | — |
| 2026-12-23 | Sepp & Rakhmonov — [What is a robust stochastic volatility model? Measure changes, martingality and a common pricing method](https://arxiv.org/abs/2612.36323) | — |
| 2026-12-24 | Paolo et al. — [Loss-Versus-Rebalancing for Proprietary AMMs: A Local-Time Comparison with Constant-Function Market Makers](https://arxiv.org/abs/2612.39489) | — |
| 2026-12-24 | Jouanne et al. — [Online portfolio selection with regret $O(d \log T)$ in memory and time per round independent of $T$](https://arxiv.org/abs/2612.38058) | — |
| 2026-12-24 | Ma et al. — [SHARP: Structured Hierarchical Agentic Reasoning for Corporate Bond Pricing](https://arxiv.org/abs/2612.37911) | — |
| 2026-12-24 | Karasan & Weber — [Distance to Drift for Financial Boundary Monitoring](https://arxiv.org/abs/2612.39067) | — |
| 2026-12-25 | Gillen et al. — [Store of Value or Settlement Asset? Stablecoin Use Among Highly Active Ethereum Wallets](https://arxiv.org/abs/2612.39882) | — |
| 2026-12-25 | Beney & Filipovic — [Kernel conditional factor models](https://arxiv.org/abs/2612.39817) | — |
| 2026-12-25 | Kailasam et al. — [Collective Dynamics and Transitions of Market States in Eigen-Entropy Space](https://arxiv.org/abs/2612.41379) | — |
| 2026-12-25 | Lakhani & Lakhani — [Similar Returns, Similar Holdings? A Partial Membership Approach to Comparing Mutual Funds](https://arxiv.org/abs/2612.41277) | — |
| 2026-12-25 | Anchuri — [How Fair Can Auto-Deleveraging Be Without Increasing Risk?](https://arxiv.org/abs/2612.40535) | — |
| 2026-12-25 | Sonntag — [The Price of Being Right: A Quantitative Theory of the Limits of Market Efficiency](https://arxiv.org/abs/2612.40434) | — |
| 2026-12-25 | He & Rachev — [Which Covariance Errors Matter for Interest Rate Hedging? Evidence from Yield Curve Reconstruction](https://arxiv.org/abs/2612.40368) | — |
| 2026-12-29 | Zhang et al. — [When Backtests Lie: Execution Assumptions in Learned Market Making](https://arxiv.org/abs/2612.42444) | — |
| 2026-12-29 | Sisodiya — [How Much Does the Fill Model Matter? Fill Realism, Volume Matching and Placebo Tests in Market-Making Simulations on Binance Perpetuals](https://arxiv.org/abs/2612.43433) | — |
| 2026-12-29 | Sepp — [A Sign-Guided Lasso for Multi-Response Regression with Correlated Predictors](https://arxiv.org/abs/2612.42943) | — |
| 2026-12-29 | Dominguez — [When Every Bank Falls at Once: Common Shocks, Training Seeds, and Graph Attention in Bank-Stock Panels](https://arxiv.org/abs/2612.42836) | — |
| 2026-12-29 | Pardhi & Deo — [Minimising Portfolio Tail Risk via Extreme-Value Distributionally Robust Optimisation](https://arxiv.org/abs/2612.42477) | — |
| 2026-12-29 | Acciaio et al. — [Model-free fundamental theorems with European and American options](https://arxiv.org/abs/2612.43699) | — |
| 2026-12-29 | Molnár — [What Backtests Cannot See](https://arxiv.org/abs/2612.43535) | — |
| 2026-12-29 | Tiwari — [Who Watches the Trader? A Control Architecture and Factorial Simulation for LLM/Agentic AI Safety in Financial Decision-Making](https://arxiv.org/abs/2612.43316) | — |
| 2026-12-29 | Molchanov & Schmutz — [Hüsler--Reiss meet Black--Scholes](https://arxiv.org/abs/2612.44673) | — |
| 2026-12-29 | Bu & Cai — [Moment Characterizations and Nonparametric Testing for Stochastic Orders](https://arxiv.org/abs/2612.44373) | — |
| 2026-12-29 | Chen & Miao — [Conditional mean risk sharing for independent risks with infinite mean](https://arxiv.org/abs/2612.44187) | — |
| 2026-12-30 | Pandey — [TickSSM 4: Bounded-Drive Oscillatory State Space Models for Full Limit Order Book Microstructure Forecasting](https://arxiv.org/abs/2612.47039) | — |
| 2026-12-30 | Klages-Mundt & Yang — [PropAMMs: Liquidity Innovation and the Reincarnation of the Sandwich Attack](https://arxiv.org/abs/2612.46032) | — |
| 2026-12-30 | Arandjelović — [Émery generative adversarial networks](https://arxiv.org/abs/2612.44938) | — |
| 2026-12-30 | Kratsios et al. — [Stochastic control without dynamic programming: direct optimization over combinations of path features](https://arxiv.org/abs/2612.47177) | — |
| 2026-12-30 | Dominguez & Alonso — [Apparent predictability and hidden dynamics of imperfectly observed valuation gaps](https://arxiv.org/abs/2612.46849) | — |
| 2026-12-30 | Erhardt — [CompanySim: Beyond Industry Taxonomies with Open Embeddings for Comparable-Company Retrieval](https://arxiv.org/abs/2612.46667) | — |
| 2026-12-30 | Vaghela & Tiwari — [Multibranch Multifractal Spectra in Heterogeneous Time Series: A Cumulant-Based Analysis](https://arxiv.org/abs/2612.46322) | — |
| 2026-12-30 | Zhao & Chen — [Real Returns, Misleading Lessons: Experience Mirage in Financial LLM Agents](https://arxiv.org/abs/2612.45911) | — |
| 2026-12-31 | Arora et al. — [What the Trading Desk Knows: Knowledge and Practice Gaps in LLM Option Valuation](https://arxiv.org/abs/2612.47398) | — |
| 2026-12-31 | Doersek — [A Hilbert space perspective on the virtue of complexity in return prediction](https://arxiv.org/abs/2612.47386) | — |
| 2026-12-31 | Polimenis — [Tail Weight Beyond Volatility:The Lepto Ratio of U.S. Daily Stock Returns, 1926-2026](https://arxiv.org/abs/2612.48842) | — |
| 2026-12-31 | Sudjianto & Zhang — [Gaussian Process Covariances for the Prediction Error of Boosted Trees](https://arxiv.org/abs/2612.48777) | — |
| 2026-12-31 | Regragui et al. — [Swing options under waiting constraints](https://arxiv.org/abs/2612.48194) | — |
| 2026-12-31 | Filipovic et al. — [Interest-rate sensitivities of extrapolated discount curves](https://arxiv.org/abs/2612.47514) | — |
| 2027-01-01 | Campbell et al. — [Optimal Execution Games with Power-Law Transient Impact](https://arxiv.org/abs/2612.50826) | — |
| 2027-01-01 | Bayraktar et al. — [A coupled Brenier--Strassen Theorem for martingale transport with price impact](https://arxiv.org/abs/2612.50578) | — |
| 2027-01-01 | Novotny — [Asymmetric Zumbach Feedback in Quadratic Hawkes Processes: Stationarity and Crash Barriers](https://arxiv.org/abs/2612.49985) | — |
| 2027-01-01 | Wang — [Certifying Backup Quality in Solver Auctions: Optimal Nested Calibration Paths](https://arxiv.org/abs/2612.50316) | — |
| 2027-01-01 | Shevchenko & Yanovich — [Priority Fees and Hedge Design in Cross-Venue Arbitrage between Centralized and Decentralized Exchanges](https://arxiv.org/abs/2612.50312) | — |
| 2027-01-01 | Deng et al. — [Continuous-time informed trading with a back-runner: transaction costs restore Nash](https://arxiv.org/abs/2612.50130) | — |
| 2027-01-01 | Lee & Park — [Volatility Drag in Short-Maturity Options on Leveraged Exchange-Traded Funds](https://arxiv.org/abs/2612.49610) | — |
| 2027-01-01 | Verma & Barkam — [The Cost of Waiting When Mean Reversion Fails to Pay What Investors Capture after Execution and Costs](https://arxiv.org/abs/2612.49486) | — |
| 2027-01-01 | Bourgey et al. — [Social Cost of Carbon in a Deterministic Climate-Economy Equilibrium Model](https://arxiv.org/abs/2612.51177) | — |
| 2027-01-01 | Birungi & Hyndman — [Optimal Retirement and Annuitization via Stochastic Vitality](https://arxiv.org/abs/2612.49526) | — |

## Runs

| Date | Lookback | Staged | Sites (direct / search fallback / unreachable) | Notes |
|---|---|---|---|---|
| 2026-11-03 | ~2026-08-05 → 2026-11-03 | 9 | arXiv: search fallback | Manual dry run, strict filter. arxiv.org blocked by network policy; no PDFs. 5 borderline papers skipped. |
| 2026-11-12 | n/a (catalogue import) | 352 (h/m/l: 58/261/33) | baobach/hft_papers CSV, 2,302 rows | Keyword-triaged, not read; stubs in `00-Inbox/baobach-catalogue/`. Per-paper rows omitted from the Papers table (no ideas available without abstracts). See [[baobach HFT Papers Catalogue]]. |
| 2026-11-15 | 2026-11-12 → 2026-11-15 | 7 (h/m/l: 0/4/3) | arXiv: direct (API) | Script sweep, 300 listed. Ideas not yet written. |
| 2026-11-15 | 2026-11-12 → 2026-11-15 | 0 (h/m/l: 0/0/0) | arXiv: direct (API) | Script sweep, 300 listed. Ideas not yet written. |
| 2026-11-16 | 2026-11-13 → 2026-11-16 | 4 (h/m/l: 0/2/2) | arXiv: direct (API) | Script sweep, 300 listed. Ideas not yet written. |
| 2026-11-17 | 2026-11-14 → 2026-11-17 | 11 (h/m/l: 1/1/9) | arXiv: direct (API) | Script sweep, 300 listed. Ideas not yet written. |
| 2026-11-18 | 2026-11-15 → 2026-11-18 | 3 (h/m/l: 0/3/0) | arXiv: direct (API) | Script sweep, 300 listed. Ideas not yet written. |
| 2026-11-19 | 2026-11-16 → 2026-11-19 | 7 (h/m/l: 1/0/6) | arXiv: direct (API) | Script sweep, 300 listed. Ideas not yet written. |
| 2026-11-20 | 2026-11-17 → 2026-11-20 | 9 (h/m/l: 1/2/6) | arXiv: direct (API) | Script sweep, 300 listed. Ideas not yet written. |
| 2026-11-21 | 2026-11-18 → 2026-11-21 | 0 (h/m/l: 0/0/0) | arXiv: direct (API) | Script sweep, 300 listed. Ideas not yet written. |
| 2026-11-22 | 2026-11-19 → 2026-11-22 | 0 (h/m/l: 0/0/0) | arXiv: direct (API) | Script sweep, 300 listed. Ideas not yet written. |
| 2026-11-23 | 2026-11-20 → 2026-11-23 | 4 (h/m/l: 0/1/3) | arXiv: direct (API) | Script sweep, 300 listed. Ideas not yet written. |
| 2026-11-24 | 2026-11-21 → 2026-11-24 | 9 (h/m/l: 1/0/8) | arXiv: direct (API) | Script sweep, 300 listed. Ideas not yet written. |
| 2026-11-25 | 2026-11-22 → 2026-11-25 | 6 (h/m/l: 0/1/5) | arXiv: direct (API) | Script sweep, 300 listed. Ideas not yet written. |
| 2026-11-26 | 2026-11-23 → 2026-11-26 | 6 (h/m/l: 0/2/4) | arXiv: direct (API) | Script sweep, 300 listed. Ideas not yet written. |
| 2026-11-27 | 2026-11-24 → 2026-11-27 | 0 (h/m/l: 0/0/0) | arXiv: direct (API) | Script sweep, 300 listed. Ideas not yet written. |
| 2026-11-28 | 2026-11-25 → 2026-11-28 | 0 (h/m/l: 0/0/0) | arXiv: direct (API) | Script sweep, 300 listed. Ideas not yet written. |
| 2026-11-29 | 2026-11-26 → 2026-11-29 | 0 (h/m/l: 0/0/0) | arXiv: direct (API) | Script sweep, 300 listed. Ideas not yet written. |
| 2026-11-30 | 2026-11-27 → 2026-11-30 | 3 (h/m/l: 1/0/2) | arXiv: direct (API) | Script sweep, 300 listed. Ideas not yet written. |
| 2026-12-01 | 2026-11-28 → 2026-12-01 | 19 (h/m/l: 1/8/10) | arXiv: direct (API) | Script sweep, 300 listed. Ideas not yet written. |
| 2026-12-03 | 2026-11-30 → 2026-12-03 | 12 (h/m/l: 2/5/5) | arXiv: direct (API) | Script sweep, 300 listed. Ideas not yet written. |
| 2026-12-04 | 2026-12-01 → 2026-12-04 | 8 (h/m/l: 0/0/8) | arXiv: direct (API) | Script sweep, 300 listed. Ideas not yet written. |
| 2026-12-05 | 2026-12-02 → 2026-12-05 | 3 (h/m/l: 0/1/2) | arXiv: direct (API) | Script sweep, 300 listed. Ideas not yet written. |
| 2026-12-06 | 2026-12-03 → 2026-12-06 | 0 (h/m/l: 0/0/0) | arXiv: direct (API) | Script sweep, 300 listed. Ideas not yet written. |
| 2026-12-07 | 2026-12-04 → 2026-12-07 | 5 (h/m/l: 0/2/3) | arXiv: direct (API) | Script sweep, 300 listed. Ideas not yet written. |
| 2026-12-08 | 2026-12-05 → 2026-12-08 | 12 (h/m/l: 2/5/5) | arXiv: direct (API) | Script sweep, 300 listed. Ideas not yet written. |
| 2026-12-09 | 2026-12-06 → 2026-12-09 | 5 (h/m/l: 1/1/3) | arXiv: direct (API) | Script sweep, 300 listed. Ideas not yet written. |
| 2026-12-10 | 2026-12-07 → 2026-12-10 | 4 (h/m/l: 0/0/4) | arXiv: direct (API) | Script sweep, 300 listed. Ideas not yet written. |
| 2026-12-11 | 2026-12-08 → 2026-12-11 | 5 (h/m/l: 0/0/5) | arXiv: direct (API) | Script sweep, 300 listed. Ideas not yet written. |
| 2026-12-12 | 2026-12-09 → 2026-12-12 | 0 (h/m/l: 0/0/0) | arXiv: direct (API) | Script sweep, 300 listed. Ideas not yet written. |
| 2026-12-13 | 2026-12-10 → 2026-12-13 | 0 (h/m/l: 0/0/0) | arXiv: direct (API) | Script sweep, 300 listed. Ideas not yet written. |
| 2026-12-14 | 2026-12-11 → 2026-12-14 | 6 (h/m/l: 1/0/5) | arXiv: direct (API) | Script sweep, 300 listed. Ideas not yet written. |
| 2026-12-15 | 2026-12-12 → 2026-12-15 | 13 (h/m/l: 2/3/8) | arXiv: direct (API) | Script sweep, 300 listed. Ideas not yet written. |
| 2026-12-16 | 2026-12-13 → 2026-12-16 | 5 (h/m/l: 0/0/5) | arXiv: direct (API) | Script sweep, 300 listed. Ideas not yet written. |
| 2026-12-17 | 2026-12-14 → 2026-12-17 | 7 (h/m/l: 1/2/4) | arXiv: direct (API) | Script sweep, 300 listed. Ideas not yet written. |
| 2026-12-18 | 2026-12-15 → 2026-12-18 | 5 (h/m/l: 0/0/5) | arXiv: direct (API) | Script sweep, 300 listed. Ideas not yet written. |
| 2026-12-19 | 2026-12-16 → 2026-12-19 | 0 (h/m/l: 0/0/0) | arXiv: direct (API) | Script sweep, 300 listed. Ideas not yet written. |
| 2026-12-20 | 2026-12-17 → 2026-12-20 | 0 (h/m/l: 0/0/0) | arXiv: direct (API) | Script sweep, 300 listed. Ideas not yet written. |
| 2026-12-21 | 2026-12-18 → 2026-12-21 | 4 (h/m/l: 1/2/1) | arXiv: direct (API) | Script sweep, 300 listed. Ideas not yet written. |
| 2026-12-22 | 2026-12-19 → 2026-12-22 | 12 (h/m/l: 0/3/9) | arXiv: direct (API) | Script sweep, 300 listed. Ideas not yet written. |
| 2026-12-23 | 2026-12-20 → 2026-12-23 | 11 (h/m/l: 1/5/5) | arXiv: direct (API) | Script sweep, 300 listed. Ideas not yet written. |
| 2026-12-24 | 2026-12-21 → 2026-12-24 | 4 (h/m/l: 1/0/3) | arXiv: direct (API) | Script sweep, 300 listed. Ideas not yet written. |
| 2026-12-25 | 2026-12-22 → 2026-12-25 | 7 (h/m/l: 0/0/7) | arXiv: direct (API) | Script sweep, 300 listed. Ideas not yet written. |
| 2026-12-26 | 2026-12-23 → 2026-12-26 | 0 (h/m/l: 0/0/0) | arXiv: direct (API) | Script sweep, 300 listed. Ideas not yet written. |
| 2026-12-27 | 2026-12-24 → 2026-12-27 | 0 (h/m/l: 0/0/0) | arXiv: direct (API) | Script sweep, 300 listed. Ideas not yet written. |
| 2026-12-28 | 2026-12-25 → 2026-12-28 | 0 (h/m/l: 0/0/0) | arXiv: direct (API) | Script sweep, 300 listed. Ideas not yet written. |
| 2026-12-29 | 2026-12-26 → 2026-12-29 | 11 (h/m/l: 2/0/9) | arXiv: direct (API) | Script sweep, 300 listed. Ideas not yet written. |
| 2026-12-30 | 2026-12-27 → 2026-12-30 | 8 (h/m/l: 2/0/6) | arXiv: direct (API) | Script sweep, 300 listed. Ideas not yet written. |
| 2026-12-31 | 2026-12-28 → 2026-12-31 | 6 (h/m/l: 0/0/6) | arXiv: direct (API) | Script sweep, 300 listed. Ideas not yet written. |
| 2027-01-01 | 2026-12-29 → 2027-01-01 | 10 (h/m/l: 3/4/3) | arXiv: direct (API) | Script sweep, 300 listed. Ideas not yet written. |
| 2027-01-02 | 2026-12-30 → 2027-01-02 | 0 (h/m/l: 0/0/0) | arXiv: direct (API) | Script sweep, 300 listed. Ideas not yet written. |
