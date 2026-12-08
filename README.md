<div align="center">

# 🐾 Woof-to-Word

### The Canine Rosetta Stone
**How Far Are We from Translating What Dogs Say?**

*A survey of cross-species communication decoding in the age of foundation models.*

[![Paper](https://img.shields.io/badge/paper-41%20pages-E8A87C?style=flat-square)](paper/main.pdf)
[![References](https://img.shields.io/badge/references-285%20cited-8FB996?style=flat-square)](paper/sections/12_bibliography.tex)
[![License](https://img.shields.io/badge/license-MIT-8FB996?style=flat-square)](LICENSE)
[![Page](https://img.shields.io/badge/site-cute%20%F0%9F%90%B6-9CC5E8?style=flat-square)](https://mcxiaoxiao.github.io/woof2word/)
[![PRs Welcome](https://img.shields.io/badge/PRs-welcome-E7A6B0?style=flat-square)](#contributing--参与)

**English** · [中文](#中文)

</div>

---

## The question · 问题

> Can a machine turn a bark into a sentence? Consumer apps already claim
> ">80% accuracy." Landmark projects decode whales, dolphins, and finches.
> So — **how far are we, really, from translating what a dog says?**

This repository surveys canine communication research and defines evidence and evaluation criteria for five distinct capabilities.

## The translation ladder · 翻译阶梯

The survey examines five capabilities: signal detection, affect classification, intent and context inference, referential semantics, and open-ended dialogue. Its central finding:
**current systems concentrate on Rungs 1–2. Controlled soundboard studies are
exploring Rung 3 through choices among trained, human-designed symbols.** The
upper rungs give the field clear questions about reference, sequence
structure, and evaluation.

| Rung | Capability | Status |
|:---:|---|---|
| 1 | **Signal** — detection & segmentation | ✅ established tasks |
| 2 | **Affect** — emotion / arousal class | ✅ current focus |
| 3 | **Intent** — goal + context inference | 🌱 under exploration (trained-symbol choices) |
| 4 | **Reference** — symbol → object | ❓ unproven |
| 5 | **Dialogue** — open-ended exchange | ❓ possibly ill-posed |

The dashed line marks a shift in the evidence required. Intent studies need
outcomes that can be observed independently of the handler; reference and
dialogue also require tests across dogs, symbols, and settings.

<p align="center">
  <img src="paper/figures/fig1_ladder.png" alt="The translation ladder: five shaded rungs with the semantic gap drawn as a waterline" width="80%">
</p>

<p align="center">
  <img src="paper/figures/fig5_corpus.png" alt="Bar chart of references per year with a cumulative line, next to a donut of the 285 references by theme" width="68%">
  <img src="paper/figures/fig7_crossfield.png" alt="Machine translation, brain-computer interfaces, and bioacoustics converge on behavior-grounded canine research" width="80%">
</p>

## What's inside · 内容

```
woof-to-word/
├── paper/
│   ├── main.tex            # the survey (LaTeX, TikZ figures)
│   ├── main.pdf            # compiled survey, 285 cited references
│   ├── sections/           # 12 sections + bibliography (15 comparison tables)
│   └── figures/            # 6 TikZ figures + charts (PNG previews)
├── docs/
│   └── index.html          # the cute project page (GitHub Pages)
├── sources/
│   ├── search-log.md       # documented searches, dates, verification notes
│   ├── corpus_stats.py     # regenerates every Figure-1 count from the .bib
│   └── corpus_stats.csv    # per-entry year / block / thematic group
├── README.md
├── CITATION.cff
└── LICENSE
```

## What computer science brings · 计算机视角

The survey is written **from a computer-science and AI standpoint**, with
biology, linguistics, and ethics as supporting witnesses. Fifteen comparison
tables carry the argument; the CS/AI core includes:

- **The human translation genealogy** — seq2seq → attention → Transformer →
  pretraining/LLMs → multilingual MT (NLLB) → speech/audio foundation models
  (Whisper, Seamless), and what each layer offers animal decoding.
- **The speech/audio toolkit** — self-supervised encoders (wav2vec 2.0, HuBERT,
  data2vec), neural codecs (SoundStream, EnCodec, AudioLM), and audio-LLMs,
  mapped to their transfer value.
- **A transfer audit** — what human speech, machine translation, and bioacoustic
  models contribute, and where canine-specific evaluation is needed.
- **Seven lessons** from human MT for animal decoding.
- **A comparative communication table** linking findings to next experiments.
- **A benchmark proposal** defining observable outcomes for each rung.

## What can other fields contribute? · 跨领域方法

Animal-communication research has documented referential calls, directional
dances, individual labels, and context-sensitive call sequences. Canine
cognition adds evidence about gesture following, shared attention, voice
processing, learned object names, and responses to trained symbols. These
findings help researchers choose measurable questions about sound, context,
and behavior.

Machine translation contributes a history of task, data, architecture, and
evaluation changing together. Brain-computer interfaces offer methods for
measuring calibration, cross-individual transfer, and repeated-session use.
Bioacoustics contributes shared models across species alongside newer
species-specific representations. For dog communication, the common research
design is to record **sound, scene, individual, and observable response** in
the same study, then test whether a model's interpretation generalizes to new
dogs and situations.

## The benchmark proposal · 可证伪的评测协议

Diagnosis is cheap, so Section 9 of the paper ships an instrument instead: the
**Canine Ladder Benchmark**. For each rung it fixes the error signal that makes
the task checkable, the metric, the baseline a system must beat, and the
observation that would show the rung was never reached.

| Rung | Task | Error signal | Must beat | Not reached if |
|---|---|---|---|---|
| 1 Signal | vocal vs non-vocal; identify the dog | session metadata, video-verified sender | transferred human speaker-verification embedding | accuracy survives a session shuffle |
| 2 Affect | n-class state, pre-registered taxonomy | pre-recorded manipulation + animal-side readout | arousal-only energy/f0 regressor | the arousal baseline ties the model |
| 3 Intent | what the animal is acting on | forced choice, handler blind | permutation baseline | performance collapses when the human leaves |
| 4 Reference | multi-element signal → state | held-out combinations | co-occurrence factorisation | the factorisation matches |
| 5 Dialogue | render an intended sentence | none exists | — | falsification only: behavioural-equivalence test |

Plus a ten-item reporting checklist — per-dog split declared, error signal
independent of the annotator, arousal baseline reported, raters blind, handler
blinded, calibration reported, abstention reported, negative controls included,
taxonomy pre-declared, rung stated in the abstract. The paper then applies the
list to the systems it audited, scoring ✓ documented / ~ partial / × absent or
unreported:

| Class of system | Documented / applicable |
|---|---|
| Consumer sentence apps | **0 / 10** |
| Published Rung-2 classifiers | **1 / 10** (4 partial) |
| Symbol-array (button / object-choice) studies | **6 / 7** |
| Open bioacoustic benchmarks (BEANS, BirdSet) | **5 / 8** |

Calibration is the one item every class fails. The two classes that score best
are the two never built to sell a sentence.

论文的第九章给出了一个可以直接执行的**犬类阶梯基准（Canine Ladder Benchmark）**：
每一级都规定了可核验的误差信号、指标、必须超越的基线，以及"没真正达到这一级"的判据；
第 5 级只能做单侧否证检验（行为等价实验），这一点文中也如实说明。配套的十条报告清单
（按犬划分数据、误差信号独立于标注者、报告唤醒基线、标注者盲法、校准度、弃权率等）
并且论文已经把它用于复核现有系统：消费级"翻译"应用 **0/10**，已发表的二阶情绪模型
**1/10**（另有 4 项部分达标），按钮/物体选择实验 **6/7**，开放生物声学基准 **4/7**。
"校准度"是唯一所有类别都失守的一项；得分最高的两类，恰好都不是为了卖一句话而建的。

## The honest answer · 诚实的回答

- **Rungs 1–2:** the field's current evidence center. A *calibrated, validated* welfare monitor
  (stress / pain / arousal) is a **2–4 year** horizon. Useful — but not
  "translation."
- **Rung 3:** under exploration. Soundboard studies test choices among trained
  symbols. Mapping natural signals to intent still needs independent outcome
  measures and validation across dogs and contexts.
- **Rungs 4–5:** current evidence does not support a timeline. Evaluation needs
  tests of stable reference, compositional structure, and transfer across
  dogs and settings.

## Build the paper · 编译

Requires [Tectonic](https://tectonic-typesetting.github.io/) (self-contained
LaTeX engine):

```bash
cd paper
tectonic main.tex      # → main.pdf
```

## Citation · 引用

```bibtex
@misc{wooftoword2026,
  title  = {The Canine Rosetta Stone: How Far Are We from Translating
            What Dogs Say? A Survey},
  author = {The Woof-to-Word Project},
  year   = {2026},
  url    = {https://github.com/mcxiaoxiao/woof2word}
}
```

## Contributing · 参与

Corrections, missing references, and **falsification attempts** are welcome
(see §10 of the paper for what would change our mind). Open an issue or PR.
Please keep claims evidence-bounded: label vendor numbers as *claims*, and
peer-reviewed results as *results*.

---

<a name="中文"></a>
## 中文

**我们距离翻译小狗说的话还有多远？而且，这件事究竟可行吗？** 本仓库是一篇
开放、证据有界的**综述**（引用 285 篇文献，含 15 张大型对照表与 6 幅图），以
**计算机 / AI 视角**为主、生物・语言・伦理为辅。核心工具是一架"翻译阶梯"：
把"翻译狗语"拆成五层能力。现有证据在**信号检测与情绪识别**上最充分，控制
实验已开始研究**意图与情境**。往上推进，需要进一步考察稳定指称、序列结构与
开放互动，并用可观察的行为结果来评价模型判断。

综述系统梳理了**人类翻译的 Transformer 技术栈**（seq2seq → attention →
Transformer → 预训练 / LLM → 多语 NLLB → 语音 / 音频基础模型），并连到
脑机接口的跨个体迁移和生物声学的跨物种表示。综述提出的下一步研究设计，把
**声音、场景、个体和可观察的行为反馈**放进同一验证流程，再看结果能否迁移到
新的狗、场景和时间段。

论文以研究路线和评估协议为主线，涵盖犬类声音、按钮互动、脑机接口、机器翻译、
生物声学基础模型与伦理实践，并整理七条跨领域方法启示。

论文用 `tectonic main.tex` 编译；主页在 `docs/index.html`；检索记录在
`sources/search-log.md`。欢迎纠错与"证伪"。

<div align="center">

🐶 *Read the dog, don't transcribe it.* 🐾

</div>
