![Aditya Narayan • Machine learning evaluation and quantum computing • ShiftLab replay of 1,008,259 predictions](./shiftlab.svg)

I’m a final-year B.Tech Computer Science student at IIIT Bhopal working on **machine learning and quantum computing**. I study when a model’s reported accuracy is enough to make a decision. Two things I check are which labels are still missing and how well the competing models were tuned.

**Seeking a research internship from January 2027** · Remote or in India · [Email](mailto:aditya454760@gmail.com) · [LinkedIn](https://linkedin.com/in/aditya-narayan-910a5a292)

## Machine learning projects

### [ShiftLab Monitor](https://github.com/aditya454760/shiftlab-monitor) · ML monitoring

**Can we certify 80% accuracy with 201,651 labels still missing?** In a replay of 1,008,259 predictions, the possible range was **61.41% to 81.41%**. The target was still undecided. Once all labels were available, accuracy was **76.76%**.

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

## Research

I’ve written **two first-author manuscripts** on ML-based monitoring of quantum key distribution links, covering decoy-state BB84 and entanglement-based BBM92 over 100 km. [Read an earlier preprint on Research Square](https://doi.org/10.21203/rs.3.rs-10789136/v1).

## Project milestones

| 2026 | What changed |
|:--|:--|
| Dec 19 | Released [ShiftLab Monitor v0.1.2](https://github.com/aditya454760/shiftlab-monitor/commit/6cd3a7bd837ad2d02fafc08e3fa097c5270cdfbd) and [verified the browser tests in CI](https://github.com/aditya454760/shiftlab-monitor/commit/ffaf16a814cef0beb0e261e75dcdbda073d61e0d). |
| Dec 14–15 | Released [qmlarena](https://github.com/aditya454760/qmlarena/commit/56cd63ca0e4ac0e874f81669810f22307566d056) and extended the benchmark with a [quantum communication study](https://github.com/aditya454760/qmlarena/commit/9f2a953c45bc0d986be42203429b640c77083a51). |
| Oct 5–29 | Built [Prepkram](https://aditya454760.github.io/Abhyashify/) for my GATE DA preparation. Added [sync and merge tests](https://github.com/aditya454760/Abhyashify/commit/71e49ab65e001505c6837ca6024e757733c59fb6), [Hindi and English support](https://github.com/aditya454760/Abhyashify/commit/33ad34c346e8822193e63d3379eb852889ffb108) and [automatic fallback when a model is overloaded](https://github.com/aditya454760/Abhyashify/commit/994a43e1bbde83b4a0e5a81d4a8d56036118a9be). The planner now covers 17 exam families. |
| Jul 22 | Built [Modern Munim](https://github.com/aditya454760/Modern-Munim/commit/3a1036f397148b74aae1dd46742d99601ad619bf), a Flask prototype with routes for adding, editing and deleting expenses. |

## Tools I use

- **Machine learning** · Python, scikit-learn, PyTorch, JAX
- **Quantum computing** · PennyLane, Qiskit Aer
- **Software and testing** · Flask, JavaScript, Node.js, Playwright, GitHub Actions
