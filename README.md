# AI: Search Methods for Problem Solving – Study Notes

Study notes and small interactive apps for the 12-week course **AI: Search Methods for Problem Solving** by Prof. Deepak Khemani, IIT Madras.

The notes are based on the lecture slides and transcripts. They are written in plain English for readers who know some Python but are new to AI.

## Contents

| Week | Topic | Notes | App |
|---|---|---|---|
| 1 | Introduction, history and philosophy of AI | [PDF](Notes/Week-1/Week_01_notes.pdf) · [LaTeX](Notes/Week-1/Week_01_notes.tex) | – |
| 2 | State space search: depth first, breadth first, iterative deepening | [PDF](Notes/Week-2/Week_02_notes.pdf) · [LaTeX](Notes/Week-2/Week_02_notes.tex) | [Blind search](Notes/Week-2/blind_search_stepper.html) |
| 3 | Heuristic search, hill climbing, beam search, tabu search | [PDF](Notes/Week-3/Week_03_notes.pdf) · [LaTeX](Notes/Week-3/Week_03_notes.tex) | [Heuristic search](Notes/Week-3/heuristic_search_stepper.html) |
| 4 | Randomised search: simulated annealing, genetic algorithms, ant colony optimization | [PDF](Notes/Week-4/Week_04_notes.pdf) · [LaTeX](Notes/Week-4/Week_04_notes.tex) | [TSP crossovers](Notes/Week-4/tsp_crossover_stepper.html) |
| 5 | Finding optimal paths: A* and its admissibility | [PDF](Notes/Week-5/Week_05_notes.pdf) · [LaTeX](Notes/Week-5/Week_05_notes.tex) | [A*](Notes/Week-5/astar_stepper.html) |
| 6 | Weighted A*, IDA* and other space-saving versions of A* | [PDF](Notes/Week-6/Week_06_notes.pdf) · [LaTeX](Notes/Week-6/Week_06_notes.tex) | [Weighted A* and IDA*](Notes/Week-6/weighted_astar__ids_stepper.html) |
| 7 | Game playing: minimax, alpha-beta, SSS* | [PDF](Notes/Week-7/Week_07_notes.pdf) · [LaTeX](Notes/Week-7/Week_07_notes.tex) | [Game trees](Notes/Week-7/game_tree_stepper.html) |
| 8 | Automated planning: forward, backward, goal stack and plan space planning | [PDF](Notes/Week-8/Week_08_notes.pdf) · [LaTeX](Notes/Week-8/Week_08_notes.tex) | [Goal stack planning](Notes/Week-8/goal_stack_stepper.html) |
| 9 | Means ends analysis, Graphplan, goal trees and AO* | [PDF](Notes/Week-9/Week_09_notes.pdf) · [LaTeX](Notes/Week-9/Week_09_notes.tex) | [AO*](Notes/Week-9/aostar_stepper.html) |
| 10 | Rule-based expert systems and the Rete algorithm | [PDF](Notes/Week-10/Week_10_notes.pdf) · [LaTeX](Notes/Week-10/Week_10_notes.tex) | [Rete network](Notes/Week-10/rete_stepper.html) |
| 11 | Constraint satisfaction, backtracking, arc consistency | [PDF](Notes/Week-11/Week_11_notes.pdf) · [LaTeX](Notes/Week-11/Week_11_notes.tex) | [Arc consistency](Notes/Week-11/arc_consistency_stepper.html) |
| 12 | Look-ahead search for constraint problems | [PDF](Notes/Week-12/Week_12_notes.pdf) · [LaTeX](Notes/Week-12/Week_12_notes.tex) | [Look-ahead search](Notes/Week-12/lookahead_stepper.html) |

## What each set of notes has

- The main idea of every lecture, and how it links to the one before
- Key terms, first in plain words and then formally
- Pseudocode in the course's notation, with worked traces
- Proofs, step by step, where the lecture needs them
- Solutions to exercises set in the lectures
- Comparison tables and a one-page revision sheet
- 10 practice questions with worked solutions

### References used in the notes

- A number such as `[31]` is a slide number. Some weeks use more than one slide file and add a letter, such as `[P98]`. The first page explains it.
- `[T 04:00]` is a time printed in the lecture transcript.
- `[Added]` marks anything that is not in the course material, including the practice questions.

The notes also point out places where the slides and transcripts disagree or contain a mistake.

## Using the apps

Each app is one HTML file. Download it and open it in a browser; there is nothing to install. (GitHub shows the source code of an HTML file instead of running it.)

You can step forward and back, play the whole run, and edit the example. The left and right arrow keys also work in most of the apps.

## Building the PDFs

Each `.tex` file is self-contained and uses standard LaTeX packages. Upload it to [Overleaf](https://www.overleaf.com), or compile it yourself:

```bash
cd Notes/Week-5
pdflatex Week_05_notes.tex
pdflatex Week_05_notes.tex
```

Run it twice so that the table of contents and references are correct.

## Folder layout

```text
.
├── README.md
└── Notes/
    ├── Week-1/
    │   ├── Week_01_notes.pdf
    │   └── Week_01_notes.tex
    ├── Week-2/
    │   ├── Week_02_notes.pdf
    │   ├── Week_02_notes.tex
    │   └── blind_search_stepper.html
    ├── ...
    └── Week-12/
        ├── Week_12_notes.pdf
        ├── Week_12_notes.tex
        └── lookahead_stepper.html
```

## Suggested way to study

1. Read the notes for the week.
2. Work through one trace on paper, then check it in the app.
3. Try the practice questions before you look at the solutions.
4. Use the one-page revision sheets in the last days before the exam.

## Credits and disclaimer

The course, its slides and its lectures are by **Prof. Deepak Khemani, IIT Madras**. The course textbook is *A First Course in Artificial Intelligence* (McGraw Hill Education India, 2013).

These are unofficial study notes, prepared with the help of Claude, an AI assistant. They are not endorsed by IIT Madras or the lecturer. The original slides and transcripts are not included in this repository.

The notes may contain mistakes. If something differs from the lectures, follow the course material. Corrections are welcome through an issue or a pull request.
