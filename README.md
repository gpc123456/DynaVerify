# DynaVerify

Supplementary materials for **DynaVerify: Verifying and Improving Financial Modelling Agents with Deterministic Perturbation Feedback**  

## Contents

- `assets/architecture_diagram.png`: Overview of the web-sourced task construction, offline agent sandbox, three-axis deterministic verifier, and feedback loop.
- `prompts/01_initial_modeling_prompt.md`: System prompt and per-company user prompt template for initial workbook construction ($K = 0$).
- `prompts/02_dynaverify_feedback_template.md`: Leakage-free diagnostic feedback prompt template used by DynaVerify ($K \in \{1, \dots, 5\}$).
- `prompts/03_blind_self_review_prompt.md`: Minimal generic prompt used for the Blind Self-Review baseline ($K \in \{1, \dots, 5\}$).
- `templates/IWP-Financial-Model-V2.xlsx`: Unmodified reference three-statement template used as the verification oracle, sourced from: https://iwpfinance.com/resources/financial-model-template.
- `templates/Three_Statement_Model_Template.xlsx`: Blank six-sheet evaluation template localised to whole GBP and UK statutory line items, provided to agents as the starting workbook.
- `data/company_manifest.csv`: Public UK Companies House metadata for the 50 evaluation firms.

## Architecture

![DynaVerify Architecture](assets/architecture_diagram.png)
