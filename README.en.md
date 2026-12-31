<p align="center">
  <picture>
    <source media="(prefers-color-scheme: dark)" srcset="https://raw.githubusercontent.com/Institut-du-Numerique-Responsable/.github/main/profile/assets/inr-logo-horizontal-blanc.svg">
    <img src="https://raw.githubusercontent.com/Institut-du-Numerique-Responsable/.github/main/profile/assets/inr-logo-horizontal-couleur.svg" alt="Institut du Numérique Responsable" width="300">
  </picture>
</p>

🇫🇷 [Lire en français](README.md)

# Stakeholder maturity guide for Sustainable IT

**Evaluate and influence the Sustainable IT maturity of your stakeholders** (suppliers, service providers, partners): 10 families of criteria, 48 open questions, a weighted grid. Public report of the workgroup of the [Institut du Numérique Responsable](https://institutnr.org) (INR) and the European Institutes for Sustainable IT (ISIT).

🌐 **Website**: <https://institut-du-numerique-responsable.github.io/guide-maturite-parties-prenantes/> · 🇬🇧 [English version](https://institut-du-numerique-responsable.github.io/guide-maturite-parties-prenantes/en/)
📄 **Guide page on the INR website**: <https://institutnr.org/guide-maturite-parties-prenantes>

## What the repository contains

The text of the guide, in **Markdown**, is the single source. On each change to `main`, GitHub Actions produces:

| Deliverable | French | English |
|---|---|---|
| Website | `/` | `/en/` |
| Full guide (PDF) | `guide-maturite-parties-prenantes-fr.pdf` | `stakeholder-maturity-guide-en.pdf` |
| Evaluation grid (Excel, for the evaluator) | `grille-evaluation-fr.xlsx` | `evaluation-grid-en.xlsx` |
| Questionnaire (Excel, to send out, without the criteria) | `questionnaire-fr.xlsx` | `questionnaire-en.xlsx` |
| Open data | `grille-fr.json`, `grille-fr.csv` | `grille-en.json`, `grille-en.csv` |

You can download the files from the home page of the website; each approved version is also archived in the [releases](https://github.com/Institut-du-Numerique-Responsable/guide-maturite-parties-prenantes/releases).

```
docs/fr/, docs/en/     the guide (one page per section, one file per chapter)
docs/assets/           logos and style sheet of the website
scripts/guide.py       reads the grid from the Markdown, checks, JSON/CSV export
scripts/build_xlsx.py  Excel grids and questionnaires
scripts/build_pdf.py   PDF (pandoc → Typst), template and fonts in pdf/
scripts/build_llms.py  llms.txt and llms-full.txt for generative engines
hooks/, overrides/     descriptions, Open Graph and schema.org structured data for the website
tools/conversion/      scripts for the initial Word/PDF → Markdown conversion (historical)
mkdocs.yml             bilingual website (MkDocs Material + mkdocs-static-i18n)
.github/workflows/     publication, releases, monthly link check
```

## Contribute

INR members and anyone interested can propose corrections, translations or changes to the criteria from their browser. The workgroup reviews each proposal before publication. See [CONTRIBUTING.md](CONTRIBUTING.md) and the [code of conduct](CODE_OF_CONDUCT.md).

## Licence and citation

- **Guide content**: [CC BY-SA 4.0](LICENSE). You may share and adapt it, including for commercial purposes, provided you **cite the Institut du Numérique Responsable** and share your adaptations under the same licence.
- **Scripts**: [MIT](LICENSE-CODE).

Recommended citation:

> Institut du Numérique Responsable (INR) / Institute for Sustainable IT (ISIT), *Guide to evaluating and influencing the maturity of stakeholders in Sustainable IT*, version 1.2, 2026. Licence CC BY-SA 4.0. <https://institutnr.org/guide-maturite-parties-prenantes>

See also [CITATION.cff](CITATION.cff) and the list of [contributors](CONTRIBUTORS.md).
