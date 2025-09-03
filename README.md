# The Relationship Between Leverage Ratios and Default Probabilities: A Comparative Analysis of U.S. and Canadian Banks During Crisis Periods

[![LaTeX](https://img.shields.io/badge/Made%20with-LaTeX-1f425f.svg)](https://www.latex-project.org/)
[![PDF](https://img.shields.io/badge/PDF-Available-red.svg)](main.pdf)
[![License](https://img.shields.io/badge/License-MIT-blue.svg)](LICENSE)
[![University](https://img.shields.io/badge/Institution-Université%20Laval-gold.svg)](https://www.ulaval.ca/)
[![Research](https://img.shields.io/badge/Field-Banking%20%26%20Finance-green.svg)](https://github.com/topics/finance)

## 📊 Abstract

This paper examines the relationship between leverage ratios and default probabilities of financial institutions in the United States and Canada, with a particular focus on how this relationship changes during crisis periods. Using a comprehensive dataset covering both the 2007-2010 financial crisis and the COVID-19 crisis, we employ panel data fixed effects models to analyze how leverage affects default risk across different economic conditions.

## 🔍 Research Questions

1. How does the leverage ratio of financial institutions relate to their probability of default?
2. Does this relationship change during crisis periods compared to normal economic conditions?
3. Are there systematic differences between U.S. and Canadian banks in terms of leverage ratios, default probabilities, and their relationship?
4. How do post-crisis periods differ from both crisis and normal periods in terms of default dynamics?

## 📈 Key Findings

- Higher leverage ratios are generally associated with lower default probabilities in our sample
- This relationship is largely driven by cross-country differences rather than within-bank variations
- Canadian banks maintain consistently higher leverage ratios yet exhibit lower default probabilities compared to their U.S. counterparts
- Crisis periods significantly increase default probabilities
- Post-crisis periods show a marked decrease in default risk
- The relationship between leverage and default changes substantively during post-crisis periods

## 📁 Repository Structure

```
├── main.tex                    # Main LaTeX document
├── main.pdf                    # Compiled PDF
├── bibliography.bib            # Bibliography references
├── sections/                   # LaTeX sections
│   ├── introduction.tex
│   ├── literature_review.tex
│   ├── data_methodology.tex
│   ├── results.tex
│   ├── discussion.tex
│   └── conclusion.tex
└── figures/                    # Figures and visualizations
    └── leverage_default_relation.svg
```

## 🛠️ Requirements

- LaTeX distribution (TeX Live, MiKTeX, or MacTeX)
- Required LaTeX packages:
  - `booktabs`, `threeparttable`, `caption`
  - `amsmath`, `siunitx`, `geometry`
  - `dcolumn`, `array`, `longtable`
  - `graphicx`, `natbib`, `hyperref`, `xcolor`

## 📝 Compilation

To compile the document:

```bash
pdflatex main.tex
bibtex main
pdflatex main.tex
pdflatex main.tex
```

## 👨‍🎓 Author

**Simon-Pierre Boucher**  
Université Laval, Faculté des sciences de l'administration  
Département de finance, assurance et immobilier

## 📊 Methodology

- **Data**: Comprehensive dataset covering U.S. and Canadian banks
- **Period**: 2007-2010 financial crisis and COVID-19 crisis
- **Analysis**: Panel data fixed effects models
- **Focus**: Cross-country comparison and crisis impact analysis

## 🏦 Implications

This research has important implications for:

- **Banking Regulation**: Regulatory frameworks should consider institutional context beyond simple capital metrics
- **Crisis Management**: Potentially adopt crisis-contingent approaches
- **Risk Assessment**: Understanding cross-country differences in banking stability
- **Policy Making**: Informing regulatory policies for different banking systems

## 📄 Citation

```bibtex
@article{boucher2025leverage,
  title={The Relationship Between Leverage Ratios and Default Probabilities: A Comparative Analysis of U.S. and Canadian Banks During Crisis Periods},
  author={Boucher, Simon-Pierre},
  year={2025},
  institution={Université Laval}
}
```

## 🔗 Related Topics

- Banking Regulation
- Financial Crisis Analysis
- Risk Management
- Comparative Banking Systems
- Basel III Framework

---

*This research contributes to understanding the complex relationship between bank leverage and default risk across different regulatory environments and crisis periods.*