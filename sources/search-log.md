# Search log · 检索记录

Survey: *The Canine Rosetta Stone: How Far Are We from Translating What Dogs Say?*
Method: narrative, evidence-bounded review. Search window: **2026-11-09 → 2026-11-13**.
Tooling: structured search, primary-venue/publisher records, and secondary-index citation checks.
Commercial accuracies are logged **as vendor claims**, not verified results.

## Queries executed (date · query · purpose)

| Date | Query (abridged) | Purpose |
|---|---|---|
| 2026-11-09 | AI translate dog barks emotion Traini Petpuls accuracy 2026 | product landscape |
| 2026-11-09 | Earth Species Project / CETI whale decoding 2026 | cross-species projects |
| 2026-11-09 | sperm whale phonetic alphabet Nature Communications 2024 Sharma | CETI structure result |
| 2026-11-09 | Google DolphinGemma Wild Dolphin Project parameters SoundStream | DolphinGemma specs |
| 2026-11-09 | dog bark acoustic Pongracz Farago Molnar humans classify barks | ELTE psychophysics |
| 2026-11-09 | dog soundboard buttons Rossano Scientific Reports Bunny | AIC button studies |
| 2026-11-09 | DogFACS Waller 2013 dog facial expression | facial coding |
| 2026-11-09 | Chaser 1022 words Pilley Reid 2011 / Rico Kaminski 2004 Science | receptive vocabulary |
| 2026-11-09 | Earth Species Project AVES NatureLM-audio BEANS benchmark | bioacoustic foundation models |
| 2026-11-10 | Bastos Rossano 2024 soundboard dogs PLoS ONE / Sci Rep title | verify button-study DOIs |
| 2026-11-10 | Sharma 2024 contextual combinatorial sperm whale Nat Commun | verify CETI DOI |
| 2026-11-12 | 1954 Georgetown IBM demo; ALPAC 1966 report; Brown 1990 statistical MT | trace how evaluation and data changed the MT research program |
| 2026-11-12 | Abzaliev 2024 dog bark human-speech SSL transfer | identify canine tasks supported by human speech representations |
| 2026-11-12 | Dog2vec Interspeech 2025 canine bark self-supervised pretraining | verify dog-specific audio representation and reported task gains |
| 2026-11-12 | NatureLM-audio ICLR 2025 bioacoustics foundation model | verify venue and cross-taxa evaluation scope |
| 2026-11-12 | speech BCI cross-participant decoder 25 patients Nature Communications 2025 | examine individual transfer and calibration design |
| 2026-11-12 | long-term home speech BCI Nature Medicine 2026 | examine repeated-use and longitudinal evaluation |
| 2026-11-13 | self-paced silent speech BCI device control 18 sessions Nature 2026 | verify newest human BCI task, participant count, and reported metrics |


## Corpus accounting (reproducible)

`sources/corpus_stats.py` reads `paper/sections/12_bibliography.tex` and derives
every corpus number printed in the paper. Run:

    python3 sources/corpus_stats.py --csv sources/corpus_stats.csv

Current output (2026-11-15):

- **285** `\bibitem` entries, all cited, zero orphans, zero dangling keys.
- Year of an entry = the latest four-digit year stated in it; **28** entries
  predate 2001, **199** (70%) fall in 2016 onward, **93** in 2020–2023.
- Thematic groups, assigned by bibliography block (the unlabelled front block
  is assigned entry by entry in `KEY_GROUP`): canine communication, cognition
  & products **50**; speech/audio/codecs **39**; transfer, evaluation & ML
  methods **57**; machine translation & the Transformer **39**; cross-species
  decoding & bioacoustics **37**; LLMs & multimodality **36**; enrichment,
  ethics & population statistics **27**.
- The script asserts that the group totals sum to the entry count, so a new
  bibliography block without a mapping fails loudly instead of silently.
- `corpus_stats.csv` is the per-entry audit trail (key, year, block, group).

## Provenance of the protocol section (Section 9)

The benchmark specification was assembled from methodological sources already in
the bibliography (datasheets, model cards, stochastic-parrots, the button-array
combination analysis, the object-choice literature) plus three canonical
measurement references added on 2026-11-12 for the parts the corpus did not
cover: calibration reporting, a transferred speaker-verification baseline, and
an experimental design that removes the human observer. Their bibliographic
details were checked against the primary record:

- Guo, Pleiss, Sun & Weinberger, *On calibration of modern neural networks*,
  ICML 2017 — arXiv **1706.04599**.
- Snyder, Garcia-Romero, Sell, Povey & Khudanpur, *X-vectors: robust DNN
  embeddings for speaker recognition*, Proc. ICASSP 2018, pp. 5329–5333
  (author list and pagination corrected after checking citing records; the
  DOI was left out because it could not be confirmed directly).
- Proops, McComb & Reby, *Cross-modal individual recognition in domestic
  horses*, PNAS 106(4):947–951 (2009) — DOI **10.1073/pnas.0809127105**; and
  Proops & McComb, *... extends to familiar humans*, Proc. R. Soc. B
  279:3131–3138 (2012) — DOI **10.1098/rspb.2012.0626**.
  An initial draft cited a 2018 Biology Letters horse paper that checking
  against citing records failed to confirm; it was replaced by the two studies
  above rather than left in the manuscript.

No new product or vendor claims entered the paper in this revision.

## Citations verified to venue/year/DOI (via secondary indexes)

- Sharma et al. 2024, *Nat. Commun.* 15:3617 — DOI **10.1038/s41467-024-47221-8**
  (authors: Sharma, Gero, Payne, Gruber, Rus, Torralba, Andreas).
- Bastos et al. 2024, *PLoS ONE* 19:e0307189 — DOI **10.1371/journal.pone.0307189**
  (word comprehension; ~30 + 29 dogs, two experiments).
- Bastos et al. 2024, *Sci. Rep.* 14:28771 — DOI **10.1038/s41598-024-79517-6**
  (non-accidental, non-random, non-imitative two-button combinations).
- Bastos & Rossano 2023, *Interaction Studies* 24:311–334 — DOI **10.1075/is.22050.pin**.
- ICASSP 2018 "What is my dog trying to tell me?" — DOI **10.1109/ICASSP.2018.8461757**.
- NatureLM-audio — **arXiv:2411.07186** (Robinson, Miron, Hagiwara, Pietquin).
- OpenBEATs — **arXiv:2507.14129**; translative whale model — **arXiv:2512.02206**.
- DogFACS facial-expression papers — DOIs 10.1038/s41598-022-27079-w,
  -023-30442-0, -024-61110-6, -025-15741-y, -025-07040-3.
- Kaminski et al. 2004, *Science* 304:1682–1683 (Rico, fast mapping).
- Pilley & Reid 2011, *Behav. Processes* 86:184–195 (Chaser, 1,022 objects).

## Reported as claims / not peer-reviewed (flagged in paper)

- Traini PetGPT/PEBI: 81.5%, ~12 emotions, ~120 breeds (vendor).
- "Meng Xiao Yi": 94.6% (vendor, via Chinese tech press).
- WhAM (CETI, 2025), ZF-AIM finch model (ESP/McGill, 2026): project reports.
- DolphinGemma: Google DeepMind project report, 2025-04-14 (~400M params).

## Limitations

- Web-ranked results and excerpts cannot establish exhaustive coverage.
- Several fast-moving items rest on reports/journalism, not peer review.
- Some citations confirmed via secondary indexes, not full-text retrieval;
  a production version should verify each against the primary record.
- Single-reviewer screening; no independent second eligibility decision.

## Cross-field timeline and recent transfer work added 2026-11-13

The human machine-translation arc now records the 1954 Georgetown--IBM
demonstration, the 1966 ALPAC report, the 1990 statistical-MT paper, attention,
and the Transformer. The ALPAC entry was checked against the National
Academies publication record (DOI 10.17226/20813); the 1954, 1990, and
dog-bark classification records were checked against ACL/AMTA primary records.
Dog2vec's Interspeech 2025 proceedings page and PDF report more than 6,000
hours of collected barking video, about 150 hours of cleaned training audio,
and a relative 8.2% performance increase on selected dog-related tasks versus
species-independent pretrained models. These are classification and detection
results, not sentence translation.

Luo et al.'s Communications Biology paper was published 2026-11-11. It reports
one participant, 18 experimental sessions, 97.1% median command-detection
accuracy, and 11.86 correct decodes per minute for a self-paced silent-speech
device-control task. These task-specific results illustrate repeated-session
BCI evaluation; they are not directly comparable to canine communication
tasks. Primary records: https://www.nature.com/articles/s42003-026-10477-5
and https://www.isca-archive.org/interspeech_2025/li25o_interspeech.html.

## BCI transfer literature added 2026-11-12

Three sources extend the transfer audit to EEG-based brain-computer interfaces:
Wu, Xu, and Lu review cross-subject/session/device/task transfer; Apicella et al.
systematically review cross-subject and cross-session EEG emotion recognition;
and Nagarajan et al. report a clinical motor-imagery transfer study across 71
stroke patients. Bibliographic details were checked against publisher or
primary article records. The reported accuracy is treated as task-specific and
is not compared with canine inference.

## Sources added for the talk-logic revision (2026-11-15)

Twelve entries were added so that every claim the talk makes has a primary
record behind it. Each was checked against PubMed, Crossref, the publisher
record, or the Hugging Face dataset card; the reported numbers are the ones in
the source, not a paraphrase.

- **Janssens et al. 2018**, *J. Archaeol. Sci.* 92:126–138, DOI
  10.1016/j.jas.2018.01.004 — the Bonn-Oberkassel puppy, ~14,000 years old,
  survived juvenile distemper only because someone fed and warmed it. Opens
  Section 1.
- **Ung et al. 2016**, *Epilepsia* 57(12):1949–1957, DOI 10.1111/epi.13591
  (PMID 27807850) — continuous, year-long intracranial recordings from four
  pet dogs with naturally occurring epilepsy. Backs the "hardware is solved"
  layer of the BCI verdict.
- **Baldassano et al. 2016**, *J. Neural Eng.* 13(3):036011, DOI
  10.1088/1741-2560/13/3/036011 (PMID 27098152) — a real-time detection
  algorithm validated over 391 days of intracranial recording from two dogs.
  A closed-loop canine implant, described as such, used to treat seizures and
  never to ask the dog anything.
- **Nakanishi et al. 2014**, *Int. J. Neural Syst.* 24(6):1450019, DOI
  10.1142/S0129065714500191 (PMID 25081427) — 32-flicker SSVEP speller,
  simulated-online average 166.91 bits/min over 13 participants (maximum
  individual 192.26). Cited as the non-invasive speed record; the simulated
  qualifier is kept in the sentence because the result is not an online one.
- **Willett et al. 2023**, *Nature* 620(7976):1031–1036, DOI
  10.1038/s41586-023-06377-x — 62 words/min, 9.1% word error rate over a
  50-word vocabulary, 23.8% over 125,000 words.
- **Card et al. 2024**, *NEJM* 391(7):609–618, DOI 10.1056/NEJMoa2314132 —
  99.6% at 50 words after 30 minutes of calibration, 90.2% at 125,000 words,
  97.5% beyond eight months, 32 words/min over 248+ hours at home.
- **Bodien et al. 2024**, *NEJM* 391(7):598–608, DOI 10.1056/NEJMoa2400645 —
  60 of 241 assessed patients (one in four) produced volitional brain activity
  while behaving as though unaware. The clinical form of "no response is not
  evidence of no content".
- **Keutayeva et al. 2024**, *Sci. Rep.* 14:25775, DOI
  10.1038/s41598-024-73755-4 — 70.1% subject-independent four-class motor
  imagery, used instead of any unverified non-invasive accuracy claim.
- **Jürgens 2002**, *Neurosci. Biobehav. Rev.* 26(2):235–258, DOI
  10.1016/S0149-7634(01)00068-9 — direct cortical projections onto speech
  motoneurons in humans versus largely subcortical vocalisation in other
  mammals. This is the reason the speech-motor-plan stack does not transfer.
- **Pfungst 1911**, *Clever Hans* (Henry Holt, New York) — the controlled
  replication that moved the cue off the questioner's face.
- **Ouyang 2022 / Sharma 2023 / Zheng 2023 / Rafailov 2023 / Shao 2024** —
  RLHF, sycophancy, LLM-as-a-judge, DPO, GRPO arXiv records, cited for the
  generalised Clever-Hans argument, not for any canine result.
- **Barkopedia Dog Act & Environment challenge dataset** (ArlingtonCL2,
  Hugging Face, MIT licence, 2025) — 12,480 labelled training clips whose
  labels are the dog's activity and the surrounding environment. Cited as the
  honest ceiling of what a bark currently buys: an action class and a room.

Two figures were rasterised again after these edits: Figure 1 now reads
"14,000 years of cohabitation", matching the opening, and Figure 5 carries the
285-entry counts regenerated by `corpus_stats.py`.
