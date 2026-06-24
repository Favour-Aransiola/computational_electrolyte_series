# Computational Electrolytes, From Scratch

> An honest, beginner-first journal of how I learned computational electrolyte science — including the basic, confusing, and "I felt dumb for asking" parts. If you're an undergrad who finds this field fascinating but has no idea where to even *begin*, this is for you.

<!-- TODO: swap the title above for whatever name you like. Some ideas:
     "The Electrolyte Notebook", "Ions for Beginners", "Learning Computational Electrolytes in Public" -->

---

## Why this exists

When I started, I didn't have a clear path. I had scattered tabs, half-understood papers, and a lot of moments where everyone around me seemed to already know things nobody had bothered to explain. This repo is the guide I wish someone had handed me.

My promise here is simple: **no gatekeeping, no pretending things were obvious, no skipping the "stupid" questions.** I'll share what helped me, what wasted my time, and the small basic things that took me embarrassingly long to understand.

<!-- TODO: Make this section yours. A few honest sentences about your own start —
     where you struggled, what confused you — will matter more to a lost undergrad
     than anything polished. Honesty is your whole edge here. -->

## Who this is for

- Undergrads (or anyone) curious about simulating batteries, fuel cells, ionic liquids, and other ion-conducting materials.
- People who like chemistry *and* coding and didn't know those two things could be one job.
- Anyone who feels behind. You're not. Start anywhere.

You do **not** need to already know molecular dynamics, quantum chemistry, or how to use a supercomputer. We'll get there together.

## What even *is* computational electrolyte science?

Electrolytes are the ion-conducting materials at the heart of batteries, fuel cells, supercapacitors, and electrolyzers. They can be liquids (a salt dissolved in solvents, like the LiPF₆ in lithium-ion batteries), polymers, ionic liquids, or solids.

Computational electrolyte science means using simulations and computers — instead of (or alongside) lab experiments — to understand and design these materials at the level of individual atoms and molecules. In practice that usually means some mix of:

- **Quantum chemistry / DFT** — modeling electrons to understand reactions, stability, and how ions get surrounded by solvent. Very accurate, but only for small systems.
- **Molecular dynamics (MD)** — simulating thousands of moving atoms over time to measure things like how fast ions diffuse, how well a liquid conducts, and what the solvation shell looks like.
- **Machine learning** — increasingly used to predict properties, screen many candidates quickly, and build "ML potentials" that get near-quantum accuracy at much larger scale.

The kinds of questions you end up answering: *How fast do the ions move? How well does this conduct? What's coordinating the lithium? At what voltage does the electrolyte break down?*

<!-- TODO: Add a one-paragraph "in plain English" version in your own words —
     it'll read more naturally than mine. -->

## A rough roadmap (the order that would've helped me)

Nobody learns linearly, but if I were starting today, this is the path I'd follow. Don't try to "finish" a step before moving on — circle back constantly.

1. **Foundations** — enough physical chemistry / electrochemistry, plus a little thermodynamics and statistical mechanics, plus the calculus and linear algebra you'll actually use.
2. **Programming & tools** — Python (NumPy, matplotlib, pandas), the Linux command line, and eventually running jobs on a cluster (HPC + a scheduler like SLURM).
3. **Pick one simulation method and go deep** — for most people, classical MD is the friendliest entry point. Learn one tool well (e.g. LAMMPS or GROMACS) before collecting five.
4. **Analysis** — turning raw simulation output into real numbers: radial distribution functions (RDFs), mean squared displacement (MSD) → diffusion coefficients, and ionic conductivity.
5. **Do a tiny project** — reproduce one number from one paper. This is where it finally clicks.
6. **Branch out** — DFT / ab initio MD, or machine-learning potentials, as your curiosity pulls you.

Each numbered folder below roughly maps to a step.

## How this repo is organized

```
.
├── README.md            ← you are here
├── 00-start-here/       Orientation, prerequisites, how to use this repo
├── 01-foundations/      Chemistry, thermo/stat-mech, math (plain-language notes)
├── 02-programming/      Python, Linux/terminal, HPC & job schedulers
├── 03-molecular-dynamics/   MD theory + tutorials + example input files
├── 04-quantum-chemistry/    DFT / ab initio notes and small examples
├── 05-machine-learning/     ML potentials & property prediction
├── 06-analysis/         Scripts for RDF, MSD/diffusion, conductivity, etc.
├── 07-projects/         Small worked projects ("reproduce-a-paper" style)
├── resources/           Curated links, papers, books, courses
├── glossary.md          Plain-language definitions of the scary words
└── CONTRIBUTING.md      How others can add or fix things
```

<!-- TODO: You don't need all of these on day one. Start with 00, 02, and
     glossary.md, then grow it as you write. Empty folders are fine — drop a
     short README.md in each saying "coming soon" so they show up on GitHub. -->

## Resources that helped me

> ⚠️ This is a **starter scaffold**, not my final list. The honest version is the
> point of this whole project — so I'll mark the ones I personally used, cut the
> ones I didn't, and add the random blog posts and YouTube videos that actually
> made things click. Treat this as a template to make your own.

**Software you'll hear about a lot**
- Classical MD: LAMMPS, GROMACS, OpenMM
- Quantum chemistry / DFT: ORCA (free for academics), Psi4, Quantum ESPRESSO, CP2K, VASP (commercial)
- Python analysis: MDAnalysis, ASE (Atomic Simulation Environment), pymatgen, RDKit
- Databases: the Materials Project

**Classic references**
- *Understanding Molecular Simulation* — Frenkel & Smit (the MD bible)
- *Computer Simulation of Liquids* — Allen & Tildesley

**Learning Python & the terminal**
- <!-- TODO: add the specific course / video / cheatsheet that actually worked for you -->

**Electrochemistry & electrolyte background**
- <!-- TODO: your favorite intro lectures, review papers, textbook chapters -->

<!-- Keep a running "things that wasted my time" note too — that's rare and genuinely useful. -->

## How to use this repo

- Lost? Start in `00-start-here/`.
- Looking for a specific scary word? Check `glossary.md`.
- Want to just *do* something? Jump to `07-projects/`.

## Contributing

Found a typo, a broken link, or a better explanation? Or you're a beginner and something here confused you? **That last one is the most valuable feedback I can get** — open an issue. See `CONTRIBUTING.md`.

## A note on the "dumb questions"

There are no dumb questions in here. Every confusing thing got that way because someone, somewhere, explained it badly the first time. If something in this repo isn't clear, that's a bug in *my* explanation, not in your understanding.

---

<!-- TODO: pick a license (MIT is common and permissive for educational content;
     CC-BY-4.0 is common for written/teaching material) and add a LICENSE file. -->

*Built in public, mistakes and all.*
