# Can Reinforcement Learning Beat Classic Task Schedulers?

A comparison of a Deep Q-Network (DQN) scheduler against four classic scheduling rules (FCFS, Round Robin, SJF, EDF) in a simulated single-processor system, across four workload types and three random seeds. **Result: the learned scheduler didn't beat the baselines. It ended up performing almost exactly like first-come-first-served, while the simple Shortest Job First rule won on waiting time and missed deadlines in every workload.**

> Part of my portfolio: [see all projects](https://github.com/IslaHaoues)

---

## The question

Reinforcement learning is often presented as a way to replace hand-written rules with learned behavior. Before trusting a learned system, it has to beat strong, simple baselines under the same conditions. This project runs that test.

## What we built

- **A discrete-time simulator** of one processor receiving tasks with arrival times, processing times and deadlines ([`src/sim_env.py`](src/sim_env.py), [`src/config.py`](src/config.py)).
- **Four workload types:** uniform (steady arrivals), bursty (arrivals in bursts), heavy-tailed (a mix of short and very long tasks) and deadline-constrained (tight deadlines), each generated with three seeds for training and evaluation.
- **Four classic schedulers:** First-Come First-Served (FCFS), Round Robin (quantum = 1), Shortest Job First (SJF) and Earliest Deadline First (EDF).
- **A DQN scheduler** trained in the simulator, then evaluated on the same held-out workloads as the baselines.
- **Three metrics:** average waiting time, deadline miss rate and throughput.

## Results

Average over three seeds. Waiting time is in simulation time steps; lower is better for both waiting time and miss rate.

| Workload | Best average wait | DQN average wait | Best miss rate | DQN miss rate |
| --- | --- | --- | --- | --- |
| Uniform | **SJF: 1,900** | 3,121 | **SJF: 47.8%** | 99.3% |
| Bursty | **SJF: 3,570** | 5,435 | **SJF: 70.4%** | 99.7% |
| Heavy-tailed | **SJF: 787** | 1,927 | **SJF: 33.5%** | 99.0% |
| Deadline-constrained | **SJF: 2,532** | 3,946 | **SJF: 65.1%** | 99.8% |

Full table: [`report/results_table.tex`](report/results_table.tex) and [`results/results_summary.csv`](results/results_summary.csv).

| Average waiting time | Deadline miss rate |
| --- | --- |
| ![Waiting time by scheduler](results/results_waiting.png) | ![Miss rate by scheduler](results/results_missrate.png) |

## What the results say

- **SJF wins clearly.** It cut average waiting time by 35% to 59% compared with FCFS, and it was the only rule that met a meaningful share of deadlines. That's expected: when processing times are known exactly, SJF is close to optimal for average waiting time.
- **The DQN learned FCFS.** In every workload its numbers are within 0.1% of FCFS or EDF, which perform almost identically here. It found a stable policy, but not a better one.
- **Throughput is the same for every scheduler.** The processor is busy almost all the time in these workloads, so the order of tasks changes who waits, not how much work gets done.
- **The workloads are very demanding.** Most schedulers miss over 95% of deadlines, which leaves little room for any policy to stand out on that metric.

## Lessons

1. **Always compare against strong baselines.** Without SJF in the comparison, the DQN would have looked fine next to FCFS and Round Robin.
2. **The reward must match the goal.** The DQN optimizes its reward, not average waiting time directly. If they don't line up, it won't discover SJF's behavior on its own.
3. **Report negative results honestly.** "The learned method matched FCFS" is a useful, reproducible finding.

## What we would try next

- Reward shaping aligned with waiting time and deadlines, such as penalties per waiting task per time step.
- State features that include each task's remaining processing time and time to deadline.
- Less saturated workloads, where scheduling choices change the miss rate more.

## Repository structure

```text
├── src/            # Simulator and configuration
├── notebooks/      # 00 setup → 01 simulator → 02 baselines → 03 workloads → 04 DQN training → 05 experiments
├── data/           # Generated workloads (4 types × 3 seeds, train and eval)
├── models/dqn.pt   # Trained DQN
├── results/        # Figures and CSV summaries
├── outputs/        # Training config and auto-generated discussion notes
└── report/         # IEEE-style report (PDF) and LaTeX results table
```

## How to run

Open the notebooks in `notebooks/` in Google Colab and run them in order, 00 to 05. Python packages: `numpy`, `pandas`, `matplotlib`, `torch`, `tqdm` (see `requirements.txt`).

## Authors

Islah (Isla) Haoues and Baker Huseyin, Department of Computer Engineering, Bahçeşehir University. Full write-up: [the report](report/Reinforcement%20Learning%20Task%20Scheduling%20Report.pdf).
