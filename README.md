### Nick Greenquist

Senior Software Engineer at Google on Play Store Personalization, based in New York. I work on recommender systems: candidate generation, ranking, and the serving and measurement infrastructure around them. My best work there follows one pattern: solve a problem for one surface, then build it so other teams adopt it instead of rebuilding it. Four of those became shared platforms: real-time impression demotion, search quality and safety guardrails, experiment-analysis tooling, and language-profile targeting.

Launches covered in the press: Play Store [Trending Searches](https://tech.yahoo.com/general/articles/google-play-stores-trending-searches-223006856.html) (which I led), [Search Home](https://www.androidpolice.com/play-store-search-bar-gone/), and [Google Kids Space](https://techcrunch.com/2020/08/31/google-launches-google-kids-space-a-kids-mode-feature-for-android-initially-on-lenovo-tablets/).

Everything below is personal work on public data. Each project is trained, evaluated on held-out data, and shipped as something you can run or check.

#### Reinforcement learning

- **[MissingNo.Zero](https://github.com/nickgreenquist/missingno-zero)**: a self-play PPO agent that reached #1 on Pokémon Showdown's public random-battle ladders in six generations. No human data, about 3M parameters, about $2k of rented GPU. [Write-up](https://nickgreenquist.com/blog/projects/2026/11/02/missingno-zero-self-play-pokemon-showdown/)
- **[deep-rl-from-scratch](https://github.com/nickgreenquist/deep-rl-from-scratch)**: DQN, PPO and SAC written from scratch on one training and evaluation harness. Reproduces published MinAtar and MuJoCo baselines.

#### Recommender systems

| Project | What it is | Result | Demo |
|---|---|---|---|
| [Steam](https://github.com/nickgreenquist/Game-Recommender-System-PyTorch-TwoTower-Model) | Two-tower retrieval, then a Wide & Deep ranker | +16% NDCG@10 over retrieval alone | [live](https://game-recommender-system-two-tower-model.streamlit.app/) |
| [Amazon Games](https://github.com/nickgreenquist/Amazon-Video-Game-Recommender-System-PyTorch-Transformer-Model) | SASRec rebuilt as a three-stage ablation | Sampled NDCG@10 0.519 (published: 0.536) | [live](https://amazon-video-game-recommender-system-pytorch-transformer-model.streamlit.app/) |
| [Movies](https://github.com/nickgreenquist/Movie-Recommender-System-PyTorch-TwoTower-Model) | Two-tower retrieval on MovieLens 32M with an LLM query front-end | Hit@10 21.7% over 9.4k movies | [live](https://movie-recommender-system-two-tower-model.streamlit.app/) |
| [Books](https://github.com/nickgreenquist/Book-Recommender-System-PyTorch-TwoTower-Model) | Two-tower retrieval on Goodreads | Hit@10 16.0% over 14.7k books | [live](https://book-recommender-system-two-tower-model.streamlit.app/) |

#### Research

- GPU Accelerated Matrix Factorization for Recommender Systems, ICBDA 2021. Code: [cu2rec](https://github.com/nickgreenquist/cu2rec)
- Pyrorank: A Novel Nature-Inspired Algorithm to Promote Diversity in Recommender Systems, ICSI 2023
- GKB: A Predictive Analytics Framework to Generate Online Product Recommendations, ICBDA 2019

[nickgreenquist.com](https://nickgreenquist.com) · [LinkedIn](https://www.linkedin.com/in/nickgreenquist/) · [Google Scholar](https://scholar.google.com/citations?user=28QAvAcAAAAJ)

<sub>Personal projects. Not affiliated with my employer; views are my own.</sub>
