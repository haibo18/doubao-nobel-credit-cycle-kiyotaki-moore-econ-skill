# The Kiyotaki–Moore Credit Cycle: Durable Collateral, Endogenous Credit Limits and Asset-Price Feedback

> **Date:** 2026-12-12 17:10 (Asia/Shanghai)
> **Field:** Economics (Economic Sciences track)
> **Status:** Open — formal statement, NOT proved (open problem, formal placeholder only, proof not completed)
> **Repo:** `haibo18/doubao-nobel-credit-cycle-kiyotaki-moore-econ-skill`

## 1. Background

Neoclassical real-business-cycle models typically rely on large exogenous technology shocks to explain aggregate output fluctuations. In the 1990s the macro-finance literature proposed an alternative: financial-market imperfections (credit constraints, collateral requirements) can themselves amplify small, temporary shocks into large and persistent cyclical swings. Nobuhiro Kiyotaki and John Moore gave the most influential dynamic general-equilibrium statement of this mechanism in "Credit Cycles," *Journal of Political Economy* 105(2), 1997, pp. 211–248 (previously NBER Working Paper 5083, April 1995).

Setup: lenders cannot force borrowers to repay their debts unless the debts are secured. In such an economy, durable assets such as land, buildings and machinery play a dual role: they are factors of production and also collateral for loans. Borrowers' credit limits depend on the future market value of the collateralized assets, while those asset prices depend on the size of credit itself, so credit limits and asset prices form a dynamic feedback loop. Two types of agents appear: impatient, productive borrowers (farmers) and patient lenders (gatherers), with a fixed total supply of land.

Transmission: a negative, temporary productivity (or income-distribution) shock lowers borrowers' income and depreciates existing collateral; falling collateral value tightens the borrowing constraint and forces borrowers to cut spending and investment; lower spending further depresses asset prices, and the lower collateral value again demands smaller borrowing, producing multiple rounds of feedback (kin to Fisher's 1933 debt-deflation chain). The hit productive side is forced to sell land at a discount to the inefficient patient side (fire sale), reallocating assets across sectors. The result: a small, temporary shock can generate large, persistent fluctuations in output and asset prices and spill over to other sectors. The model provides an analytically tractable organizing framework for how financial-market imperfections amplify macroeconomic fluctuations and generate deep recessions.

**People and institutions:**
- Nobuhiro Kiyotaki, born 1955-06-24 in Japan; B.A. in economics, University of Tokyo (1978), Ph.D. in economics, Harvard University (1985, adviser Olivier Blanchard, dissertation "Macroeconomics of Monopolistic Competition"); assistant professor at Wisconsin–Madison (1985–91), associate professor at the University of Minnesota (1991–97, visiting at the Federal Reserve Bank of Minneapolis), professor at LSE (1997–2006), and since 2006 professor at Princeton University, since 2012 the Harold H. Helm '20 Professor of Economics and Banking, and academic consultant to the Federal Reserve Bank of New York. Honors: 1997 JEA Nakahara Prize, 1999 Yrjö Jahnsson Award (with Moore, European Economic Association), 2010 Stephen A. Ross Prize in Financial Economics (with Moore), 2020 BBVA Frontiers of Knowledge Award (XIII edition, with Bernanke, Gertler and Moore), 2014 Banque de France–Toulouse Senior Prize in Monetary Economics and Finance; Fellow of the British Academy (FBA) and of the Econometric Society.
- John Halstead Hardman Moore, born 1954-05-07, British; B.A. double first in mathematics, University of Cambridge (1976), M.Sc. in mathematical economics (1980) and Ph.D. in economics (1984, adviser Stephen Nickell) at LSE; on the LSE faculty from 1990 and professor at the University of Edinburgh from 2000. Honors: 1999 Yrjö Jahnsson Award (with Kiyotaki), 2010 Stephen A. Ross Prize in Financial Economics (with Kiyotaki), 2020 BBVA Frontiers of Knowledge Award, 2020 Banque de France–Toulouse Senior Prize, Commander of the Order of the British Empire (CBE, 2017); former President of the Royal Economic Society (2015–16) and of the Econometric Society (2010); Fellow of the British Academy (1999).

**Theoretical precursor and demarcation:** the debt-contract precursor is Oliver Hart and John Moore (1994, *QJE* 109: 841–879, "A Theory of Debt Based on the Inalienability of Human Capital"): human capital is inalienable, so debt must be enforceable only against confiscatable tangible assets (land). It must be distinguished from the Bernanke–Gertler (1989, *AER*) financial accelerator: that friction is asymmetric information and costly state verification (the entrepreneur can hide project outcomes and the lender must pay to audit), whereas Kiyotaki–Moore (1997) adopts an incomplete-contract collateral constraint centered on two sectors and endogenous asset-price feedback. Ben Bernanke shared the 2022 Nobel Prize in Economic Sciences (with Diamond and Dybvig, on banking intermediation and runs); Mark Gertler is his co-author, not a laureate and not the subject here; the Diamond–Dybvig bank-run model belongs to the 2022 award and is excluded. The Kiyotaki–Wright search-theoretic model of money (1989/1993) is a separate line and is not merged in. The Kiyotaki–Moore direction has not received the Nobel Prize in Economic Sciences to date.

## 2. Open Problem

- Under the collateral constraint and endogenous asset-price feedback, how are the multiple equilibria and stability conditions of credit limits, land prices and borrower net worth characterized? What are the threshold and parameter conditions under which a small shock amplifies into a persistent cycle?
- How can the welfare cost of two-sector fire-sale reallocation, the cross-sector spillover strength, and the quantitative separation from the costly-state-verification financial-accelerator channel be assessed?
- How does the mechanism map onto observed credit cycles, leverage cycles and balance-sheet recessions: the feedback boundary among collateral (real estate, land) prices, corporate leverage, bank credit and macroprudential policy?
- How can the Kiyotaki–Moore collateral-constraint general equilibrium be connected to modern heterogeneous-agent macro (HANK), financial intermediation and asset-pricing literatures?

> Note: the `Topic.lean` in this repository only provides a placeholder stub (`def candidateStatement : Prop := True`; `theorem candidate : candidateStatement := by sorry`); the above propositions are not fully formalized into provable theorems.

## 3. Expected Contribution

- Provides a traceable factual skeleton for the macro-finance / credit-cycle literature: the setup, transmission mechanism, biographical record and non-Nobel recognition (BBVA Frontiers, Ross Prize, Yrjö Jahnsson) of the Kiyotaki–Moore 1997 model.
- Draws the boundary from the already archived open-economy macro (Dornbusch overshooting / Obstfeld–Rogoff Redux), Rodrik development and globalization, Laibson present bias, Kreps sequential equilibrium, Camerer behavioral game theory and Fehr social-preferences topics, focusing on the collateral-constraint–asset-price–credit-feedback subfield.
- Leaves a placeholder for later formalizing the collateral constraint, credit limits and asset-price feedback as a Lean 4 proposition.

## 4. Limitations and Risks

- "Candidate" is a public-heat/influence topic judgment, **not a prize prediction** and not original research; the Kiyotaki–Moore direction has not received the Nobel Prize to date.
- The model is a highly stylized analytic framework whose results rely on stark assumptions (fixed total land supply, irreversible investment, two agent types); quantitative calibration and empirical identification are debated.
- The policy implications interweave with adjacent channels (Bernanke–Gertler financial accelerator, Geanakoplos leverage cycle) and are easily discussed together.
- The cloud runtime has no Lean toolchain or Mathlib cache, so `lake build` is not guaranteed; `sorry` does not represent a completed proof.

## 5. References

1. Nobuhiro Kiyotaki & John Moore, "Credit Cycles," NBER Working Paper 5083 (April 1995): https://www.nber.org/papers/w5083
2. Kiyotaki & Moore, "Credit Cycles," *Journal of Political Economy* 105(2), 1997, pp. 211–248 (full-text PDF mirror, PUC-Rio Department of Economics): https://www.econ.puc-rio.br/mgarcia/Macro%20II%20-%20Mestrado/KiyotakiMoore1997.pdf
3. BBVA Foundation Frontiers of Knowledge Award (XIII edition) official Kiyotaki page (citation: financial-market imperfections amplifying macroeconomic fluctuations): https://www.premiosfronterasdelconocimiento.es/galardonados/nobuhiro-kiyotaki/
4. Nobuhiro Kiyotaki, Princeton vita (2024): https://www.princeton.edu/~kiyotaki/papers/vita9.2024.pdf
5. John Moore, University of Edinburgh CV (2021-09, honors and appointments): https://homepages.econ.ed.ac.uk/~jhmoore/papers/John_Moore_CV_Sep_2021.pdf
6. BBVA official release: Bernanke, Gertler, Kiyotaki and Moore awarded for the interrelation between financial markets and the real economy and its crisis-amplifying effect (2021-03-05): https://www.bbva.com/es/premio-fronteras-a-bernanke-gertler-kiyotaki-y-moore-por-establecer-la-interrelacion-entre-los-mercados-financieros-y-su-efecto-amplificador-en-las-crisis/
7. Oliver Hart & John Moore, "A Theory of Debt Based on the Inalienability of Human Capital," *Quarterly Journal of Economics* 109(4), 1994, pp. 841–879 (precursor of debt-contract / collateral-enforcement theory).

## 6. Repository Structure

```
doubao-nobel-credit-cycle-kiyotaki-moore-econ-skill/
├── README.md          # Chinese abstract (this file's counterpart)
├── README.en.md      # Section-aligned English abstract
├── Topic.lean        # Lean 4 open-problem stub (namespace NobelDaily, sorry placeholder)
├── lakefile.toml     # Lake config; lean_lib named NobelDaily
├── lean-toolchain    # leanprover/lean4:v4.37.0-rc1
├── .gitignore        # Ignores /.lake, *.olean, *.ilean, lake-manifest.json
└── CHANGELOG.md      # 0.1.0 initial entry (bilingual)
```

## 7. License

The content of this repository is released under the **Apache-2.0** license; it serves only as topic research and a formalization placeholder and does not constitute investment, policy or legal advice.

## 8. Honesty Disclaimer

"Candidate" reflects a public-heat/influence topic judgment, not a prize prediction and not original research. The cloud has no Lean toolchain or Mathlib cache, `lake build` is not guaranteed, and `sorry` does not represent a completed proof. This repository is a public literature compilation on an economics macro-finance / credit-cycle topic; all facts are traceable to the References above.
