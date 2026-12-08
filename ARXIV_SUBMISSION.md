# arXiv submission sheet — draft 8376022

Source archive to upload (75 KB, self-contained; it compiles on its own to the
same 41-page PDF):

    /Users/mac/Documents/ChatGPT/woof2word/arxiv_src.tar.gz

Contents: `main.tex` at the archive root, `sections/*.tex` (13 files),
`figures/*.tex` (6 TikZ files). No PDF, PNG, log or auxiliary files, so the
"submit the source, not derivatives" rule is satisfied.

## Step 1 — Add Files

- Drag the `.tar.gz` above into the upload box.
- Main document: `main.tex`.
- Compiler: **pdfLaTeX**. If the auto-TeX report fails on `fontawesome5` or
  `patterns.meta`, switch the compiler to **XeLaTeX** and re-process; if it
  still fails, send me the report line and I will patch the source.

## Step 2 — Primary subject and cross-lists

- Primary: `cs.AI`
- Cross-list: `cs.CL`, `cs.CY`
- Optional, if you want the cognition audience: `q-bio.NC`
- Leave the Physics/Astronomy class empty.

## Step 3 — Metadata

Title:

    The Canine Rosetta Stone: How Far Are We from Translating What Dogs Say?

Author (one person, mark as corresponding):

    Given name: Ziming
    Surname:    Guo
    Affiliation: Harbin Institute of Technology
    Email:      orlosziming@outlook.com

Abstract (1438 characters, plain text, single paragraph):

    Consumer apps already claim to translate dog barks into sentences, and flagship projects apply foundation models to whales, dolphins, and songbirds. How far are we, really, from translating what a dog says? This survey answers through a five-rung ``translation ladder'': signal detection, affect classification, intent and context inference, referential semantics, and open-ended dialogue. Synthesizing canine behavioral biology, the human machine-translation stack, cross-species decoding projects, and the commercial market, we find the strongest current systems at signal and affect recognition, with controlled studies beginning to address intent. The cross-disciplinary opportunity is to pair better audio representations with context, individual identity, and observable behavioral outcomes. A model's interpretation can then be evaluated by how well it predicts the interaction that follows and how reliably it transfers to new dogs and settings. The survey proposes the Canine Ladder Benchmark, which defines an error signal, metric, and baseline for each capability, alongside a ten-item checklist for public claims. It closes with a capability roadmap, distance estimates, and an ethics framework centered on animal welfare. A calibrated, validated affect monitor is a buildable goal for this decade; validated intent on natural signals is the first milestone above it; the top two rungs are left where the evidence leaves them.

Comments:

    A survey of cross-species communication decoding in the age of foundation models. 41 pages, 285 references, 6 figures, 15 tables

License: **CC BY 4.0** (matches the open repository and the released figures).
Choose arXiv's exclusive-distribution license instead only if you would rather
arXiv keep the paper posted in every circumstance.

No journal reference, no DOI, no report number, no funding/grant fields.

## Step 4 — Review and submit

Read the rendered proof for the title page (author, affiliation, e-mail) and
the figure pages before pressing Submit. The auto-TeX log is the only thing
that can still surprise: a clean compile plus a correct proof is the whole
check.
