# Rayless graphs on limit ordinals

A criterion for Erdős Problem 601, by **Atharva**.

- [Read the preprint](Erdos601-Atharva.pdf).
- [LaTeX source](Erdos601-LaTeX-Source.zip): extract and compile `main.tex` with pdfLaTeX.
- [Lean project and certification](Erdos601-Clean-Project-Certification.zip): source, pinned dependencies, and replay instructions and logs. Start with the archive's README. The final theorem is `erdos601_gated_score_criterion`.
- [CH threshold proof](Erdos601-CH-Exact-Pinned-Verification-2026-12-14.zip): separate Lean verification of `larson_threshold_negative_of_CH`.

The general theorem gives a criterion within a set-theoretic universe. It does not assign the same answer in every universe or explicitly evaluate all higher-ordinal cases. The paper distinguishes the Lean-checked results from evaluations proved only in the manuscript.
