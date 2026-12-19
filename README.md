![Aditya Narayan • Machine learning evaluation and quantum computing • ShiftLab replay of 1,008,259 predictions](./shiftlab.svg)

I work on **machine learning** and **quantum computing** as a final-year B.Tech Computer Science student at IIIT Bhopal. I build tools to evaluate models when labels arrive late and to compare quantum classifiers with carefully tuned classical baselines.

**Seeking a research internship from January 2027** · Remote or in India · [Email](mailto:aditya454760@gmail.com) · [LinkedIn](https://linkedin.com/in/aditya-narayan-910a5a292)

## Selected projects

### [ShiftLab Monitor](https://github.com/aditya454760/shiftlab-monitor) · ML monitoring

With **201,651 labels pending**, the accuracy of a million predictions could fall anywhere from **61.41% to 81.41%**. Was the 80% target met? Only after revealing the held-out labels in this replay could I settle the question. The batch scored **76.76%**.

I built a browser app, Node.js CLI and JavaScript library to calculate those bounds and sample cases for manual review.

[Reproduce the replay](https://github.com/aditya454760/shiftlab-monitor#readme) · [Inspect the final report](https://github.com/aditya454760/shiftlab-monitor/blob/main/examples/million-resolved-report.json)

### [qmlarena](https://github.com/aditya454760/qmlarena) · Quantum machine learning

**140 runs** across 7 models, 4 datasets and 5 random seeds. I compared tuned classical classifiers with quantum models and reported the variation across seeds.

| Mean test accuracy | Breast cancer | Hidden manifold | Linearly separable | Two moons |
|:--|--:|--:|--:|--:|
| Best classical | **95.0%** | **98.7%** | **100%** | 98.3% |
| Best quantum | 92.0% | 98.3% | **100%** | **98.7%** |

On two moons, the quantum model led by **0.4 percentage points**. That gap was smaller than the seed-to-seed standard deviation of either leading model.

[See all scores and deviations](https://github.com/aditya454760/qmlarena/blob/main/results/flagship/report.md) · [Explore noise experiments](https://github.com/aditya454760/qmlarena/blob/main/results/noise/report.md)

### [Prepkram](https://aditya454760.github.io/Abhyashify/) · Study planning

I built this for my own GATE DA preparation. It turns an exam date into a daily schedule and compares planned study time with actual work each week. It now covers **17 exam families** in English and Hindi. [View source](https://github.com/aditya454760/Abhyashify)

## Research

I’ve written **two first-author manuscripts** on ML-based monitoring of quantum key distribution links, covering decoy-state BB84 and entanglement-based BBM92 over 100 km. [Read an earlier preprint on Research Square](https://doi.org/10.21203/rs.3.rs-10789136/v1).

## Tools I use

- **Machine learning** · Python, scikit-learn, PyTorch, JAX
- **Quantum computing** · PennyLane, Qiskit Aer
- **Software and testing** · JavaScript, Node.js, Playwright, GitHub Actions
