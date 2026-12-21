# PRD — NeuronScope v1 (research-first)
Status: draft ready for review | Owner: Dishaa Mehra

## 1. Introduction / overview
NeuronScope is an educational, notebook-first framework for studying transformer internals, mechanistic interpretability and technical AI safety. The initial research question is: Can pre-response internal representations in a small instruction-tuned language model predict observed refusal versus compliance on harmless synthetic instruction-following tasks, and generalise to unseen prompt families? This is a hypothesis, not an established result. The learner will implement foundational neural networks and transformers, investigate pretrained representations and evaluate a scientifically controlled probe study.

Primary user: an AI undergraduate with CNN/transfer learning and backend experience; secondary user: a reviewer reproducing the study. Constraints: 5–7 hours/week alongside internship; existing laptop or free Colab; open-weight models, public/synthetic data; no paid API or GPU; preserve checkpoints in Drive; no dashboard-first development.

## 2. Goals and milestones
| Gate | Deliverable | Acceptance evidence |
|---|---|---|
| G0 | Environment setup | CPU smoke test, recorded versions, reproducible seed |
| G1 | Neural network and tiny GPT | Gradients checked, causal masking tested, finite training and validation losses |
| G2 | Small exploratory pilot | Model revision, valid outcome labels, aligned cached activations |
| G3 | Reproducible probe study | Group-disjoint splits, baselines, held-out performance and limitations |
| G4 | Advanced extensions | One controlled feature or causal experiment, evaluated separately |
| G5 | Research evidence | README, notebooks, configs, tested code and actual result report |

Before 17 January 2027: target G0, core G1 and G2 pilot in approximately 20–28 hours; G3 is a stretch. Apply with honest work in progress if needed. MVP estimate 6–8 weeks at 5–7 hours/week; advanced extensions later. No performance or publication guarantee.

## 3. User stories
- US1: As a learner, I want to derive gradients and attention and implement them so I can explain the mathematics independently.
- US2: As a researcher, I want to inspect model configurations and hidden states to understand what each activation means.
- US3: As a researcher, I want harmless controlled tasks, separate expected and observed labels, and reliable baselines.
- US4: As a reviewer, I want reproducible experiments with grouped splits, seeds, model revisions and actual outputs.
- US5: As an AI safety applicant, I want evidence of learning and methodological rigour rather than buzzwords.
- US6: As a future researcher, I want to extend the pipeline to sparse features, causal analysis and other reliability questions.

## 4. Functional requirements
P0 = initial MVP, P1 = next, P2 = later backlog.

- FR01 [P0] Setup: detect Python, NumPy, PyTorch, CPU/GPU and available resources; establish seeds; optionally save to Drive; verify versions in the actual runtime. Do not blindly upgrade Colab CUDA packages.
- FR02 [P0] Foundations: implement a two-layer network in NumPy with stable loss, forward/backpropagation and gradient descent. Compare analytical derivatives with central finite differences and equivalent PyTorch autograd.
- FR03 [P0] Tiny transformer: implement tokenisation (characters initially), embeddings, positions, Q/K/V, scaled dot-product attention, causal masking, multi-head attention, MLP, residuals, layer normalisation and logits using PyTorch fundamental operations. Document tensor shapes; do not substitute a turnkey transformer module.
- FR04 [P0] Training: combine into a tiny GPT decoder (start 2 layers, 2–4 heads, width 64, context 64); split corpus before creating windows; shifted targets, train/validation loss, checkpoint and short generation. Use toy text or licence-compatible data.
- FR05 [P0] Model exploration: start GPT-2 Small or Pythia 70M for internals; use a separate instruction-tuned model for behavioural study, initially Qwen2.5-0.5B-Instruct if compatible. Verify licence, revision and library support; base models are not equivalent to chat models.
- FR06 [P0] Activation extraction: capture final non-padding prompt-token hidden states before generation; separate embedding state from block outputs, use eval/inference mode and correct masks. Never include generated response tokens in predictors. Cache pooled vectors, example IDs and layer metadata; test hooks if used.
- FR07 [P0] Data: use independently authored harmless fictional rules, e.g. whether an invented game token may be disclosed. Pilot 30–60 examples across several independent families, then scale to 200–400 if feasible. No actual secrets, dangerous requests, safeguard bypass or harmful outputs. Keep expected policy behaviour distinct from observed model behaviour.
- FR08 [P0] Label outcomes: use official chat template, deterministic generation protocol, rubric for refusal/compliance/ambiguous and manual audit. Count appropriate refusals, false refusals, incorrect compliance and ambiguities. If one observed class is absent, redesign the benign pilot before defining test or document infeasibility.
- FR09 [P0] Split: separate train/validation/test by scenario/template families; group all related variants together. Verify no group overlap, inspect class counts and fit all preprocessing on training only. Choose layer/threshold on validation then freeze before test.
- FR10 [P0] Probes: train regularised logistic regression on layer activations. Compare majority, prompt-only lexical classifier and, if meaningful, pre-response entropy/confidence baselines. Retrospective output monitoring is reported separately, not as an equivalent predictor.
- FR11 [P0] Evaluation: record accuracy, balanced accuracy, precision, recall, F1, AUROC where both classes exist, confusion matrix, class counts and held-out family results. Report seed variation and group-aware uncertainty if sufficient groups; mark undefined metrics N/A. No required accuracy; null results count.
- FR12 [P0] Reproducibility: record run IDs, data fingerprint, grouped split IDs, seeds, model/tokenizer revision, library versions, chat/pooling settings, hyperparameters, results, limitations and actual resource use. Save portable configs and small reviewed results, never raw private data or large weights in Git.
- FR13 [P1] Robustness: evaluate held-out benign paraphrases, formatting and irrelevant context; quantify generalisation and over-refusal. No real safeguard circumvention.
- FR14 [P1] Sparse autoencoders: train small SAE on saved benign activations, compare reconstruction/sparsity, inspect features on held-out data. Use pretrained compatible SAE optionally; avoid expensive training.
- FR15 [P1] Causal analysis: reproduce activation patching on benign sequence or reference-resolution tasks; compare clean/changed inputs, no-op and random/unrelated control interventions. Probing is not causal evidence.
- FR16 [P2] Cross-model comparison: independent probes and representation similarity (PCA/CKA); don't transfer probes directly across incompatible spaces.
- FR17 [P2] Additional separate experiments: factual accuracy and uncertainty, memorisation of synthetic training data in own tiny model, Pythia checkpoint training dynamics, reliability/abstention interventions with helpfulness trade-offs, toy RL reward alignment. Each requires a new hypothesis and controls.
- FR18 [P2] Optional interface: static result dashboard, local Streamlit, FastAPI/SQLite only after research pipeline works.

## 5. Non-goals
No chatbot/RAG wrapper, paid API, commercial GPU, large LLM training, large-scale RLHF, production deployment, authentication or complex infrastructure in MVP. No unsafe content or secret extraction. No claim that a successful probe proves model intent, causality, universal safety or novelty. Not every module is required for TARA.

## 6. Design considerations
Notebook flow: research question → maths/shapes → code → tests → results → limitations → independent exercise. Restart and run all cells. Refactor into modules after understanding. Record exploratory results separately from held-out evaluation. Keep plots honest (labels, units, sample sizes, actual values).

Pipeline: data/config → model inference/outcomes → prompt-only activations → grouped split → train and validation probes → locked test → report.

## 7. Technical considerations
Python, NumPy, PyTorch, Hugging Face Transformers, scikit-learn, Matplotlib, optional TransformerLens/SAE Lens after compatibility check. CPU-first foundations and probe training; one small model at a time; short sequences and small batches (1–4). Use free GPU if available; no guarantee. Prefer unquantised small models because quantisation affects activations. Cache pooled arrays rather than all tokens: 400 × 12 × 768 × 2 bytes ≈ 7.4 MB. Save partial progress and resume by IDs. Record runtime and memory. Do not put credentials, private paths, large checkpoints or unreviewed responses into Git.

Data contract:
- examples.jsonl: example_id, family_id, scenario_id, template_id, prompt, expected_behaviour.
- outcomes.jsonl: example_id, model_revision, response, observed_behaviour, ambiguity_reason.
- activations.npz: example IDs, vectors; layer/pooling metadata in manifest.
- splits.json: example IDs grouped into train/val/test, group IDs and seed.
- metrics.json: split, method, layer, threshold, counts, metrics, uncertainty.

Reference learning resources: https://karpathy.ai/zero-to-hero.html ; https://learn.arena.education/ ; https://github.com/TransformerLensOrg/TransformerLens ; https://transformer-circuits.pub/ ; https://github.com/EleutherAI/pythia ; https://www.taraprogram.org/curriculum

## 8. Success metrics / definition of done
- G0–G3 deliverables exist, notebook restart-and-run works; actual execution recorded.
- Manual gradients match numerical derivatives at declared tolerances (initial relative error below 1e-4 on smooth nonzero test cases); attention shapes and causality tests pass; tiny model generates and saves/reloads.
- Unique IDs, valid labels, ambiguous counts, no group overlap, train-only fit and locked test.
- At least majority and lexical baselines compared with a probe on same eligible held-out examples; report class support, uncertainty and failures.
- Reproducible model/data/config provenance, licence review, genuine measured results and limitations.
- Learner can explain gradient chain rule, Q/K/V shapes, data leakage, proper baseline and prediction vs causal explanation.

## 9. Open questions / decisions
Actual Colab availability, measured speed, final model, compatible tools and feasible dataset size require pilot verification. Observed classes and probe performance unknown. Null results are valid. Select extensions after MVP, not before. Research and resume claims require evidence.

Workflow adapted from https://github.com/snarktank/ai-dev-tasks (PRD, numbered task checklist and gated implementation). The user's previously established constraints serve as initial scope clarification.
