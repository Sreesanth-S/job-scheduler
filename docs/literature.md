# Literature

Papers and datasets for the literature review, and what each one means for our project.

**Before citing a paper, read it.** The notes below come from abstracts and summaries, not from full readings. Replace them with your own notes, then change the status to "Read".

Do not commit PDFs. Many cannot be redistributed. Link to them instead.

## Start with these

| Order | Paper | Why first |
|---|---|---|
| 1 | Tsafrir 2007 [1] | Closest to our main question: how good is a simple prediction? |
| 2 | Gaussier 2015 [2] | Closest to our method: machine learning predicts runtime, and a scheduler uses it |
| 3 | Frachtenberg 2005 [6] | Mistakes to avoid in our experiments |

## Runtime prediction for scheduling

| # | Paper | Main point | Use in our report | Status |
|---|---|---|---|---|
| 1 | D. Tsafrir, Y. Etsion, D. G. Feitelson. "Backfilling Using System-Generated Predictions Rather than User Runtime Estimates." IEEE TPDS 18(6), 789-803, 2007. [DOI](https://doi.org/10.1109/TPDS.2007.70606), [PDF](https://www.cse.huji.ac.il/~feit/papers/Pred07TPDS.pdf) | The average of a user's last two runtimes is already a useful predictor | Supports testing ML against a simple rule (`median-driven`) | To read |
| 2 | E. Gaussier, D. Glesser, V. Reis, D. Trystram. "Improving Backfilling by Using Machine Learning to Predict Running Times." SC 2015. [DOI](https://doi.org/10.1145/2807591.2807646), [HAL](https://hal.archives-ouvertes.fr/hal-01221186) | Reports 28% better average bounded slowdown than EASY backfilling | Closest related work. It uses backfilling and we do not, so the numbers are not comparable | To read |
| 3 | J. W. Park, A. Tumanov, A. Jiang, M. A. Kozuch, G. R. Ganger. "3Sigma: Distribution-Based Cluster Scheduling for Runtime Uncertainty." EuroSys 2018. [DOI](https://doi.org/10.1145/3190508.3190515), [PDF](https://www.pdl.cmu.edu/PDL-FTP/CloudComputing/eurosys18-final49.pdf) | One predicted number per job is fragile when predictions are wrong; uses the whole runtime history | A limit of our method, and future work. Also compares with a perfect predictor, like our `true-runtime` | To read |
| 4 | M. Mitzenmacher. "Scheduling with Predictions and the Price of Misprediction." ITCS 2020, 14:1-14:18. [DOI](https://doi.org/10.4230/LIPIcs.ITCS.2020.14), [arXiv](https://arxiv.org/abs/1902.00732) | Theory for the cost of ordering jobs by predicted instead of real runtime | Explains the gap between `ml-driven` and `true-runtime` | To read |

## Measuring schedulers fairly

| # | Paper | Main point | Use in our report | Status |
|---|---|---|---|---|
| 5 | D. G. Feitelson, L. Rudolph. "Metrics and Benchmarking for Parallel Job Scheduling." JSSPP 1998, 1-24. [DOI](https://doi.org/10.1007/BFb0053978), [PDF](https://www.cse.huji.ac.il/~feit/parsched/jsspp98/p-98-1.pdf) | Discusses which measures suit scheduler comparisons, and problems with slowdown | Justifies our choice of measures | To read |
| 6 | E. Frachtenberg, D. G. Feitelson. "Pitfalls in Parallel Job Scheduling Evaluation." JSSPP 2005. [PDF](https://www.cse.huji.ac.il/~feit/parsched/jsspp05/p-05-13.pdf) | Common mistakes in workload, load, measures and warm-up | Justifies our method. See "What paper 6 changed in our experiments" | To read |

## Other ways to use ML

| # | Paper | Main point | Use in our report | Status |
|---|---|---|---|---|
| 7 | H. Mao, M. Schwarzkopf, S. B. Venkatakrishnan, Z. Meng, M. Alizadeh. "Learning Scheduling Algorithms for Data Processing Clusters." SIGCOMM 2019. [DOI](https://doi.org/10.1145/3341302.3342080), [arXiv](https://arxiv.org/abs/1810.01963) | Decima learns the whole scheduling policy with reinforcement learning | The alternative we did not choose. We predict runtime, which is simpler to explain and test | To read |

## Cluster managers and Kubernetes

| # | Paper | Main point | Use in our report | Status |
|---|---|---|---|---|
| 8 | A. Verma, L. Pedrosa, M. Korupolu, D. Oppenheimer, E. Tune, J. Wilkes. "Large-Scale Cluster Management at Google with Borg." EuroSys 2015. [Page](https://research.google/pubs/pub43438/) | How a very large production cluster manager works | Background | To read |
| 9 | K. Senjab, S. Abbas, N. Ahmed, A. ur R. Khan. "A Survey of Kubernetes Scheduling Algorithms." Journal of Cloud Computing 12, 87, 2023. [DOI, open access](https://doi.org/10.1186/s13677-023-00471-1) | Groups Kubernetes schedulers, including AI-based ones | Shows where our work fits | To read |
| 10 | Z. Rejiba, J. Chamanara. "Custom Scheduling in Kubernetes: A Survey on Common Problems and Solution Approaches." ACM Computing Surveys, 2022. [DOI](https://doi.org/10.1145/3544788) | Why people replace the default Kubernetes scheduler | Supports building our own scheduler | To read |

## Datasets

The comparison of datasets and our recommendation are in [dataset.md](dataset.md). Cite the paper that describes the one we choose:

| # | Paper | Describes |
|---|---|---|
| 11 | M. Tirmazi et al. "Borg: the Next Generation." EuroSys 2020. [DOI](https://doi.org/10.1145/3342195.3387517) | Google ClusterData2019 |
| 12 | Q. Weng et al. "MLaaS in the Wild: Workload Analysis and Scheduling in Large-Scale Heterogeneous GPU Clusters." NSDI 2022. [Page](https://www.usenix.org/conference/nsdi22/presentation/weng) | Alibaba cluster-trace-gpu-v2020 |

## What paper 6 changed in our experiments

`docs/experiments.md` now has three rules based on this paper: report overload separately, leave out the warm-up, and check the run length. The AI owner should read the paper and confirm them before the loads are fixed. The 10% warm-up is our own starting value, not the paper's.

It also supports our warning that utilization, throughput and makespan mostly show the load, not the quality of the scheduler.

## The gap we address

Draft, to check against the full papers:

> Earlier work shows that predicted runtimes can improve scheduling, and that simple predictors can do well. We measure, on identical workloads, how much an ML model adds over a simple median rule, and how far both are from perfect predictions.

Do not claim that nobody has done this before. Claim only what the review supports.

## Adding a paper

Add a row with authors, title, venue, year and a DOI or official link. Open the link to check that the paper exists, especially if an AI tool suggested it.
