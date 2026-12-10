<div align="center">

<img src="docs/logo.png" alt="QUADAS Evaluator logo" width="96">

# QUADAS Multi-Framework Risk of Bias Evaluator

**A free, open-source web tool to assess the methodological quality of diagnostic test accuracy (DTA) studies in systematic reviews — with QUADAS-2, QUADAS-3 or your own custom framework.**

[![Live demo](https://img.shields.io/badge/demo-proyecto--quadas.vercel.app-0a7cff?style=flat-square)](https://proyecto-quadas.vercel.app/)
[![License: MIT](https://img.shields.io/badge/License-MIT-green.svg?style=flat-square)](LICENSE)
![Version](https://img.shields.io/badge/version-6.4-blue?style=flat-square)
![No install](https://img.shields.io/badge/install-none%20required-lightgrey?style=flat-square)

[**Try it online**](https://proyecto-quadas.vercel.app/) · [Report a bug](../../issues/new?template=bug_report.md) · [Request a feature](../../issues/new?template=feature_request.md) · [Leer en español](README.es.md)

</div>

---

![Screenshot of the evaluator](docs/screenshot.png)

## Why this tool?

Risk of bias assessment with QUADAS is usually done in spreadsheets and the plots are drawn by hand. This tool puts the whole workflow in one place: answer the signaling questions, let the tool calculate the judgments, and export publication-ready traffic light and summary plots.

## Features

- **Three frameworks**
  - **QUADAS-2 (2011)** — Patient Selection, Index Test, Reference Standard, Flow and Timing; applicability for the first three. Answers: Yes / No / Unclear.
  - **QUADAS-3 (2026)** — Participants, Index Test, Target Condition, Analysis; evaluates individual estimates per study. Answers: Y / PY / N / PN / NI / II.
  - **Custom** — define your own domains, questions, answer options and color coding.
- **Workspaces and reviews** — each review is an independent set of articles scored with one framework.
- **CSV import** — load studies (and an optional domain configuration) from CSV; existing articles are updated when authors and year match.
- **Automatic risk of bias** — judgments are calculated from the signaling questions (the worst answer determines the result).
- **Manual override with justification** — overrides are flagged in every export for transparency.
- **Auto-save** and a **progress indicator** for answered questions.
- **Charts** — traffic light plot (optional rationale column), risk of bias summary and applicability concerns summary.
- **Summary table and review statistics.**
- **Exports** — CSV, Excel, SVG and PNG; print view.
- **Built-in guide** covering the frameworks, calculation rules and a seven-step workflow.

## Quick start

### Use it online

Open **https://proyecto-quadas.vercel.app/** — nothing to install, no account needed.

### Run it locally

```bash
git clone https://github.com/rob-suite/quadas-system.git
cd SISTEMA-QUADAS
```

Then open `index.html` in your browser. If your browser blocks some features when opening the file directly, serve the folder instead:

```bash
python3 -m http.server 8000
# open http://localhost:8000
```

## Workflow

1. Create a workspace and a review.
2. Choose the framework (QUADAS-2, QUADAS-3 or Custom).
3. Add articles manually or import them from CSV (a template is available from the export menu).
4. Answer the signaling questions for each study.
5. Review the calculated judgments and apply overrides only with a justification.
6. Check the charts, summary table and statistics.
7. Export your results (CSV, Excel, SVG, PNG) for your manuscript.

## Project structure

```
SISTEMA-QUADAS/
├── index.html          # The whole application
├── docs/               # Logo and screenshots used in this README
├── .github/            # Issue templates
├── CHANGELOG.md
├── CITATION.cff        # How to cite this software
├── CONTRIBUTING.md
├── LICENSE
└── README.md
```

## Contributing

Contributions, bug reports and suggestions are welcome. Please read [CONTRIBUTING.md](CONTRIBUTING.md) before opening a pull request.

## How to cite

If you use this tool in a published review, please cite both the original QUADAS publication for the framework you used and this software (see [`CITATION.cff`](CITATION.cff), or use the **"Cite this repository"** button on GitHub).

## References

- Whiting PF, Rutjes AWS, Westwood ME, et al. QUADAS-2: a revised tool for the quality assessment of diagnostic accuracy studies. *Ann Intern Med.* 2011;155(8):529-536.
- Whiting PF, et al. QUADAS-3. *Ann Intern Med.* 2026.

## Disclaimer

This is an independent project. It is **not affiliated with or endorsed by** the authors of QUADAS-2 or QUADAS-3. The QUADAS instruments belong to their respective authors; this software only provides an interface to apply them. Always check the original publications and guidance when making judgments.

## Authors

- **Hector Sebastian Jimenez Jimenez** — development · [Orion Studio](https://orionstudiohq.com)
- **Jorge Fernando Ambros Antemate** — methodological guidance and review

## License

Released under the [MIT License](LICENSE).
