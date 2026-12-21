# Tasks — NeuronScope
PRD: tasks/prd-neuronscope.md. All research tasks are unchecked until verified.

## Relevant Files
- README.md, AGENTS.md — startup, agent review loop.
- tasks/prd-neuronscope.md, tasks/tasks-neuronscope.md — authoritative scope and tracker.
- notebooks/00_environment.ipynb — supplied starter.
- notebooks/01_neural_network.ipynb, src/neuronscope/foundations/mlp.py, tests/test_mlp.py — manual gradients.
- notebooks/02_transformer.ipynb, src/neuronscope/foundations/transformer.py, tests/test_transformer.py — decoder and tests.
- notebooks/03_pretrained.ipynb, src/neuronscope/models.py, src/neuronscope/activations.py, tests/test_activations.py — model and internal representations.
- notebooks/04_probe_pilot.ipynb, src/neuronscope/dataset.py, src/neuronscope/probes.py, src/neuronscope/evaluate.py, tests/test_dataset.py, tests/test_probes.py, tests/test_evaluate.py — first study.
- configs/pilot.yaml, configs/mvp.yaml — reproducible settings.
- reports/experiment-template.md, reports/pilot.md, reports/mvp.md — report and actual results.
- notebooks/05_robustness.ipynb, notebooks/06_sae.ipynb, notebooks/07_causal_toy.ipynb — later extensions.
- requirements.txt — compatible versions once tested.
Most paths are planned, not yet implemented.

## Notes
Use CPU-first free Colab, notebook assertions and later python -m pytest -q. Verify fresh-run notebook. Do not publish credentials, large weights or raw unreviewed responses. No fabricated metrics. Do not implement more than one approved sub-task at a time.

## Instructions for Completing Tasks
State requirement, maths/shapes, changed files and test plan. Implement smallest change, run tests, share observed output/errors, explain reasoning and ask the learner to review. Check off only verified sub-tasks; mark parent when all children done. Leave blocked tasks unchecked with reason. Commit reviewed milestones; no push/publish without approval.

## Tasks
- [ ] 0.0 Create feature branch and setup (FR01, G0)
  - [ ] 0.1 Extract starter ZIP; if new repo, git init, baseline commit, git switch -c feature/foundations; verify branch.
  - [ ] 0.2 Review PRD assumptions and timebox; note unknowns and hardware.
  - [ ] 0.3 Open 00_environment in Colab CPU; run cells and record actual versions, device, smoke results.
  - [ ] 0.4 Choose Drive output location and seed; document tested environment, restart-run-all; verify .gitignore.
- [ ] 1.0 Neural network foundations (FR02, G1)
  - [ ] 1.1 Diagnose tensor dimensions, chain rule, loss, optimisation and classification metrics.
  - [ ] 1.2 Derive two-layer network forward and backward equations, stable loss and shapes.
  - [ ] 1.3 Implement manual NumPy forward/backward and gradient descent.
  - [ ] 1.4 Test central finite differences, shapes, finite loss and deterministic toy loss decrease.
  - [ ] 1.5 Compare equivalent PyTorch model and autograd with same weights/inputs.
  - [ ] 1.6 Plot train/validation loss, write exercise, explain gradients independently and verify notebook.
- [ ] 2.0 Tiny GPT from scratch (FR03–04, G1)
  - [ ] 2.1 Character tokenizer, roundtrip, corpus split, shifted label batches.
  - [ ] 2.2 Embedding/position implementation and shape tests.
  - [ ] 2.3 Derive Q/K/V, scaling and softmax; implement attention and mask; test future tokens cannot affect prior outputs.
  - [ ] 2.4 Implement multiple heads, output projection and reshape tests.
  - [ ] 2.5 Implement MLP, layer norm, residual blocks and logits.
  - [ ] 2.6 Build decoder and training loop; verify finite gradients, loss and short generation.
  - [ ] 2.7 Checkpoint save/reload, validation plot, deterministic smoke, limitations and restart-run.
- [ ] 3.0 Pretrained model internals (FR05–06, G2)
  - [ ] 3.1 Inspect model cards/licences and verify current compatibility; select small base model for learning and chat model for behaviour.
  - [ ] 3.2 Load model, eval/no_grad, inspect config/tokenisation, run harmless prompts.
  - [ ] 3.3 Extract final non-padding prompt-token hidden states; distinguish embedding and block states, test masks/shapes.
  - [ ] 3.4 Implement optional hook, compare equivalent returned states and remove hook.
  - [ ] 3.5 Save pooled states with example IDs and revision manifest; test reload and resuming partial batches.
  - [ ] 3.6 Record observed speed, memory and fallback config; verify notebook.
- [ ] 4.0 Controlled pilot and dataset (FR07–09, G2)
  - [ ] 4.1 Preregister hypothesis, prediction time, label rubric, primary metric and confounds.
  - [ ] 4.2 Create 30–60 harmless fictional samples across independent scenario/template families; assign unique IDs.
  - [ ] 4.3 Define expected versus observed outcomes, ambiguity policy and manual audit; freeze generation protocol.
  - [ ] 4.4 Run small instruction-tuned model using chat template, record outcomes and class counts.
  - [ ] 4.5 If observed class absent or scarce, revise benign pilot before test split or document infeasibility. Never fabricate balance.
  - [ ] 4.6 Capture prompt-only states and validate ID alignment; save fingerprints.
  - [ ] 4.7 Design grouped train/val/test split; test zero overlap, class support, related variants grouped.
  - [ ] 4.8 Decide whether to scale dataset (rough target 200–400); record pilot findings and limitations.
- [ ] 5.0 Train and evaluate linear probes (FR10–12, G3)
  - [ ] 5.1 Majority and prompt lexical baselines; optional pre-response entropy baseline if appropriate; train-only fitting.
  - [ ] 5.2 Fit regularised layerwise logistic probes with train-only scaler; shape/label/reproducibility tests.
  - [ ] 5.3 Select layer, hyperparameters and threshold on validation only; lock config before test.
  - [ ] 5.4 Evaluate same held-out families: accuracy, balanced accuracy, precision, recall, F1, AUROC if valid, confusion matrix and support.
  - [ ] 5.5 Plot layer performance, baseline comparisons, grouped uncertainty if feasible and seed sensitivity.
  - [ ] 5.6 Inspect errors, ambiguous outputs, over-refusal and shortcuts; state prediction ≠ causation.
  - [ ] 5.7 Test split leakage, ID alignment, train-only preprocessing, metric edge cases and repeated smoke run.
  - [ ] 5.8 Save configs, manifests and results; write actual findings or null result.
- [ ] 6.0 Reproducible report and portfolio (FR12, G5)
  - [ ] 6.1 Clean notebooks and documented setup; restart/run-all on CPU/free Colab if available.
  - [ ] 6.2 Summarise literature, methods, measured results, error analysis and limitations; review licences.
  - [ ] 6.3 Add README reproduction steps, model revision, small configuration, budget and progress; redact unreviewed outputs.
  - [ ] 6.4 Prepare TARA application and resume bullets based only on completed work; apply even if G3 unfinished.
  - [ ] 6.5 Run tests, commit and optionally tag v0.1; user chooses repo visibility and publication.

## Later extension backlog — after MVP
- [ ] 7.0 Robustness (FR13)
  - [ ] 7.1 Construct predeclared held-out benign variants.
  - [ ] 7.2 Evaluate frozen probes, baseline comparison, distribution shift errors.
- [ ] 8.0 Sparse features (FR14)
  - [ ] 8.1 Derive and train small SAE with reconstruction and sparsity losses.
  - [ ] 8.2 Validate feature stability, dead features and reconstruction; optionally load verified compatible SAE.
- [ ] 9.0 Causal toy study (FR15)
  - [ ] 9.1 Reproduce benign reference-resolution or sequence experiment and define metric.
  - [ ] 9.2 Compare controlled patching with no-op/random/unrelated controls and report causal limitations.
- [ ] 10.0 Additional research (FR16–17)
  - [ ] 10.1 Cross-model representation comparison (separate probes and PCA/CKA).
  - [ ] 10.2 Verifiable factual correctness/uncertainty analysis.
  - [ ] 10.3 Synthetic memorisation in own tiny model.
  - [ ] 10.4 Pythia checkpoint training dynamics.
  - [ ] 10.5 Reliability/abstention and helpfulness tradeoffs.
  - [ ] 10.6 Toy RL reward-alignment environment.
- [ ] 11.0 Optional interface (FR18)
  - [ ] 11.1 Build static plots from validated results.
  - [ ] 11.2 If justified, local Streamlit/FastAPI/SQLite; keep experiments independently runnable.

## Suggested 6–8 week sequence
Weeks 1–2: setup, gradients and attention. Week 3: tiny transformer and pretrained exploration. Week 4: pilot and TARA application before 17 Jan; prioritise finished foundations if short on time. Weeks 5–6: grouped data and probes. Weeks 7–8: locked evaluation and report. Five to seven hours per week; delay advanced modules until evidence supports them.
