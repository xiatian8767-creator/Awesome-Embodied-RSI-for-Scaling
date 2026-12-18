# Contributing to Awesome Embodied RSI for Scaling

Thank you for your interest in contributing! We welcome Pull Requests and Issues adding new papers, benchmarks, open-source frameworks, or corrections.

## Inclusion Criteria

To keep this list consistent with the survey's taxonomy:

1. **Core Embodied RSI Studies** should involve a physical or simulated robot that:
   - Generates experience through embodied interaction;
   - Retains an outcome (policy, skill program, memory/repair record, reset policy, reward/evaluator, world model, curriculum, or training procedure); and
   - Reuses that retained outcome in a later execution or learning round.
2. **Related Mechanisms & Benchmarks** (standalone planners, offline-to-online RL algorithms, meta-RL update rules, continual learning methods, evaluation suites, or human-teaching studies) can be added to the corresponding *Related Methods* or *Benchmarks* subsections.

## Pull Request Checklist

Please include the following details when adding a paper:

- **Short Name & Full Title** (with direct link to arXiv, OpenReview, IEEE/ACM DOI, or proceedings)
- **Venue & Year** (e.g., `CoRL 2026`, `ICLR 2026`, `arXiv 2026`)
- **Primary Component**: `Harness` | `Environment` | `Optimizer` (plus optional cross-component note)
- **Mechanism**: e.g., *Diagnose & revise programs*, *Reset & keep practicing*, *Earlier policies supply data*, etc.
- **Reuse Type**:
  - `R` (*Recursive Reuse*: reused beyond executing the original task)
  - `I` (*Iterative Improvement*: updated policy/planner re-executing the same task)
- **One-sentence Key Contribution** (concise, factual summary)
- Please update both `README.md` (English) and `README_zh.md` (Chinese) if possible.
