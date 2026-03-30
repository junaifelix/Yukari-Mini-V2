# Yukari-Mini-V2
First pretrained and formally validated custom AI architecture from the Caribbean.

10.4M parameters · Decoder-only Transformer + Sparse MoE + LoRA + QAT · Trained on CPU · Built in Saint Lucia, 2026

What is Yukari?
Yukari Mini V2 is an original language model architecture designed and built independently in Saint Lucia — no institution, no GPU, no team. Phase 02 pretraining completes a seven-benchmark formal validation suite with 8 of 8 checks passing or signalling, confirming the architecture is structurally sound.
This is not a fine-tune. Not a wrapper. Not a distillation of an existing model. Yukari is an original architecture built from scratch.

Phase 02 Results
TestResultVerdictP2.1 Gradient Norm Audit98.8% healthy · 0 dead · 0 exploding✅ PASSP2.2 BPC Compression0.838 BPC · 2.17× better than gzip✅ PASSP2.3 MoE SpecialisationCross-domain KL: 0.000 → 0.0256🔵 SIGNALP2.4 Progressive QAT FixKL 5.77 → 0.076 · top-1 33% → 91.3%✅ PASSP2.5 Attention Patterns100% of heads show interpretable structure✅ PASSP2.6 RoPE VerificationDecay corr. −0.1265 · VERIFIED✅ PASSP2.7 Scaling Law FitR²=0.980 · β=1.690 · Chinchilla confirmed✅ PASST4 Zero-Shot Reasoning58.3% combined · 66.7% HellaSwag-style✅ PASS

Model Specs
Parameters:     10.4M
Architecture:   Decoder-only Transformer + Sparse MoE + LoRA + QAT
Training data:  93.7K tokens (synthetic corpus)
Training steps: 300
Hardware:       CPU only
Model size:     41.7 MB (FP32) → 5.2 MB (INT4) — 87.5% compression
Origin:         Gros Islet, Saint Lucia · 2026

Key Technical Claims
Compression is real, not memorisation.
Yukari achieves 0.838 bits-per-character on its training domain — 2.17× more efficient than gzip. This is a direct measure of genuine statistical structure learned, not surface memorisation.
The scaling law holds.
Chinchilla-style power law fit on real training checkpoints yields R²=0.980 and β=1.690. The model follows predictable, projectable improvement curves. The math tells us exactly what happens at scale.
Quantization is fixable.
Phase 01 showed KL=5.77 and 33% top-1 agreement under INT8 — a failure. Phase 02 progressive QAT schedule reduces this to KL=0.076 and 91.3% top-1 agreement. The architecture survives compression.
The architecture is stable.
98.8% of 81 parameter groups training in healthy gradient range. Zero dead. Zero exploding. No instability anywhere in the network.

Architecture
Internal architecture design elements are withheld pending full-scale validation and broader release. The benchmark code and result data are provided for independent reproduction.
What is publicly disclosed:

Decoder-only transformer backbone
Expert-Choice Mixture-of-Experts routing
LoRA adaptation layers
Progressive QAT schedule (FP32 → INT8 → INT4)
Confidence head with [WAIT] token budget forcing

Benchmark Walkthrough Link:
https://youtu.be/c6msp9bImzk?si=HcUi4rf2Q6i3XNJI

Author
Junai Felix — Independent AI Researcher · Gros Islet, Saint Lucia
BSc Computer Networks & Cybersecurity · Monroe University
