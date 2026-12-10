<div align="center">

# The Heart Equation

**Where mathematics meets matters of the heart.**

Three mathematical explorations of mixed signals, situationships and unread messages.<br>
*A little formal reasoning for the beautifully irrational.*

</div>

## Overview

An unconventional reading collection about modern relationships. Love is complicated. Mathematics is supposed to be the easier part.

| # | Paper | The question | Toolkit | PDF |
|---|---|---|---|---|
| 01 | **Determining Whether She Likes You** | Can romantic interest be mathematically identified? | Bayesian inference, probability, hypothesis testing | [Read](papers/determining-whether-she-likes-you.pdf) · [Download](papers/determining-whether-she-likes-you.pdf?raw=true) |
| 02 | **Resolution of Situationships** | Why do two people who prefer commitment stay undefined? | Game theory, Nash equilibrium, Bayesian persuasion | [Read](papers/resolution-of-situationships.pdf) · [Download](papers/resolution-of-situationships.pdf?raw=true) |
| 03 | **Approach to Texting Back** | How long should you wait before replying? | Markov chains, fixed-point theory, optimization | [Read](papers/approach-to-texting-back.pdf) · [Download](papers/approach-to-texting-back.pdf?raw=true) |

### 01 · Determining Whether She Likes You
Everyday signals become noisy observations. The paper explores confirmation bias and asks when direct communication beats another round of guessing.
> When the signals are mixed, let mathematics do the overthinking.

### 02 · Resolution of Situationships
A coordination game covering rejection costs, mixed signals, waiting and a mutual-reveal mechanism.
> 2 + 2 = 4, but somehow y'all still can't put two and two together.

### 03 · Approach to Texting Back
Follow a message through delivery, reading and typing, then examine optimal delay, read receipts, reply-time convergence and double texting.
> Apparently, texting back requires a mathematical model rather than basic communication skills.

## Preview

![The Heart Equation landing page](assets/preview.png)

## Key Features

- **A heart you can scrub:** it draws itself from its parametric equation, and the `t` slider lets you trace it by hand.
- **One colour per paper:** each paper is its own chapter, with the Greek letter it is about (θ, ρ, τ) behind it.
- **PDF page stacks:** hover a cover and the first pages fan out. Click to read, or use the download button.
- **Overthinking calculator:** log signals and watch the probability move on a live chart, with a wishful-thinking dial.
- **Two-envelope protocol:** two people seal an answer in secret and only the joint result is announced.
- **"Play it cool" calculator:** the best reply delay for your own numbers, drawn as a curve.
- Works on phones, respects reduced-motion settings and keyboard navigation.

## Tech Stack

HTML, CSS, vanilla JavaScript and inline SVG. No framework and no build step. Fonts (Bricolage Grotesque, STIX Two Text, Shantell Sans) are bundled with their licences.

## Getting Started

```bash
git clone <your-repo-url>
cd the-heart-equation
python -m http.server 8000   # then open http://localhost:8000
```

Opening `index.html` directly also works, though some browsers open the PDF instead of downloading it when the page is loaded from disk.

**Publish with GitHub Pages:** Settings → Pages → Deploy from a branch → `main`, `/ (root)`.

## Project Structure

```text
the-heart-equation/
├── index.html
├── README.md
├── papers/
│   ├── determining-whether-she-likes-you.pdf
│   ├── resolution-of-situationships.pdf
│   └── approach-to-texting-back.pdf
└── assets/
    ├── preview.png
    ├── pages/         # first three pages of each paper, used by the cover stacks
    └── fonts/
```

## How It Works

```mermaid
flowchart LR
    A([Mixed signals]) --> B["01 · Estimate<br>does she like you?"]
    B --> C["02 · Coordinate<br>what are we?"]
    C --> D["03 · Optimise<br>when to reply?"]
    D -->|new message| A
    B -.->|the paper's shortcut| E([Just ask])
```

The three calculators on the page use the papers' own formulas and illustrative numbers:

| Calculator | Rule |
|---|---|
| Overthinking | Posterior log-odds = prior log-odds + sum of log likelihood ratios (prior 0.3) |
| Two envelopes | Announce only `A_yes AND B_yes` |
| Reply delay | `d* = m ln(1 + τ/m)`, equilibrium `m* = τ/(e − 1)` |

## Future Improvements

- [ ] Get permission from the authors to host their papers
- [ ] Check the derivations independently
- [ ] Add an interactive free-boundary chart for "when to ask"

## Author & License

Curated by **Jash Mehta**, Nirma University, Ahmedabad.

This is a personal reading collection of reconstructed third-party papers. It is not a claim of original research or an official university publication. In these copies, the byline has been replaced with a third-party note.

Credit: *Determining Whether She Likes You* has been publicly attributed to [@blackboardguy](https://www.tiktok.com/@blackboardguy).

Rights in the papers remain with their authors, and no licence to reuse them is granted here. If you are an author and want a credit corrected or a paper removed, please open an issue.

The mathematical models are illustrative, and their numerical assumptions and conclusions have not been independently validated. For entertainment, intellectual curiosity and educational exploration, **not relationship advice.**
