# Job Release and Runtime Correction on Apple M4

A Matched Study with Streaming Speech Inference

Chandan N · PES University, CSE (AIML)

**[Read the full paper (PDF)](OS_Project_IEEE_Report_Apple_M4.pdf)** · [Experiment protocol](m4study/release_protocol.md) · [Results](results/m4/release/policy_summary.csv) · [Reproduction guide](REPRODUCTION.md)

## Why did speech frames miss their deadlines?

Each frame had 10 milliseconds to finish. In the first speech experiment with exponential smoothing, **25,805 of the 25,952 missed frames were already late when the worker started them**. Even instant processing would have missed those deadlines.

That observation led us to ask two questions. Could a separate thread deliver work on time? And if it did, **would we choose a different way to predict how long each job takes?**

## How we tested it

We ran 2,304 trials on one MacBook Air M4, recording 1,037,952 jobs. We replayed recorded speech through RNNoise, a neural network that removes background noise, and ran controlled CPU workloads. Each of 48 matched blocks per workload per date tested six policies under both ways of releasing jobs.

| Release method | Who puts the job in the queue? |
| --- | --- |
| Self-release | The worker wakes up to queue its own work. It may be running at background priority. |
| Independent producer | A separate thread requests a fixed user-initiated priority and queues each job when due. |

The worker takes the queued job with the earliest deadline. We recorded when each job was due for release, when it entered the queue, when processing began and when it finished. These timestamps let us separate a late wake-up from waiting in the queue or slow processing.

Our main comparison was between **EWMA** (exponentially weighted moving average), which adjusts the runtime estimate after every completion, and **Batch 20**, which updates it after every 20 completions. The worker uses the estimate to request a priority from macOS. macOS controls core placement and clock speed.

## What changed?

The table shows the percentage of jobs that missed their deadline with EWMA. Lower is better.

| Workload | Date | Self-release | Independent producer |
| --- | --- | ---: | ---: |
| Speech | 29 Nov | 66.26% | 0.10% |
| Speech | 2 Dec | 73.59% | 0.04% |
| CPU kernels | 29 Nov | 44.41% | 7.55% |
| CPU kernels | 2 Dec | 38.90% | 2.33% |

**Speech.** Both controllers benefited. On both dates, the change in the gap between EWMA and Batch 20 stayed within our five-percentage-point threshold, including the 97.5% confidence intervals. We chose that threshold before testing because it represents one missed deadline in 20.

**CPU kernels.** On 2 December, EWMA missed 5.54 percentage points more deadlines than Batch 20 with self-release. With the producer, it missed 4.19 points fewer. The preferred controller switched on that date. The first date was inconclusive.

**Practical takeaway.** Check how much time a job has left when it reaches the worker before tuning the runtime predictor. In the speech replay, changing who queued the frames made a much larger difference than changing how often the predictor updated.

We changed power conditions and background activity between dates, so we cannot isolate the effect of battery power. The main experiment measures timing on one machine. The energy estimates in the appendices come from a separate experiment.

## Abstract

In a speech replay on a MacBook Air M4, frames sometimes reached the worker's queue after their deadlines. We asked whether giving job release to a separate thread would also change which runtime controller met more deadlines. Across 2,304 native trials, we compared self-release with a producer that used a fixed quality-of-service request. We tested controlled CPU kernels and an RNNoise speech replay, with 48 matched blocks per workload on each date. With a 10-ms speech deadline, the producer cut misses under exponential smoothing from 66.26% to 0.10% on external power and from 73.59% to 0.04% on battery. The comparison with Batch 20, which updates every twenty completions, changed little. On both dates, the 97.5% interval for the change in their speech miss-rate difference lay within our prespecified five-point margin. For the CPU kernels, the first-date interval was inconclusive. On the battery date the difference shifted by −9.73 percentage points, with a 97.5% interval of [−14.22, −5.34], and exponential smoothing went from missing more deadlines than Batch 20 to missing fewer.

## Paper and evidence

- [Final IEEE manuscript](report_ieee/OS_Project_IEEE_Report_Apple_M4.pdf) and [LaTeX source](report_ieee/main.tex)
- [Release timing protocol](m4study/release_protocol.md), [summary with paired comparisons](results/m4/release/summary.json), and [policy results by date and workload](results/m4/release/policy_summary.csv)
- [Per-trial timing results](results/m4/release/trials.csv) and [raw RNNoise and kernel logs](results/m4/release/raw), including calibration and the [battery-run checkpoints](results/m4/release/raw/day2_power_conditions.jsonl)
- [Earlier transfer-study trials](results/m4/native_trials.csv), [power and job logs](results/m4/raw), [analysis summary](results/m4/summary.json), and [public measurement sources](m4study/source_data.json)
- [Companion literature review](literature_review/Energy_Aware_Scheduling_Review.pdf)

The release experiment includes four sessions on 29 November 2026 on external power with Low Power Mode on and four on 2 December 2026 on battery with Low Power Mode off. The paper's appendices report the earlier transfer experiment and its CPU-domain energy estimates.

## Reproduce the results

~~~sh
python3 -m pip install -r requirements.txt
python3 -m unittest discover
python3 reproduce.py
~~~

See the [reproduction guide](REPRODUCTION.md) to rebuild the plots and report from the released data or acquire a new native dataset.

## Earlier releases

- [Initial M4 transfer study, demo, and presentation](https://github.com/chandan3108/OS_M4_study/tree/2b47b5ee8b95f3d9ab174f3256c6f3e2e48f3301)
- [Original four-state simulation study](https://github.com/chandan3108/OS_M4_study/tree/59a4d5c)
