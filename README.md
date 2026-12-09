# Layer-Aware Compression of Large Language Models via Selective Pruning and Distillation

Official code for the paper:

> **Layer-Aware Compression of Large Language Models via Selective Pruning and Distillation**
> Ahmed I. A. Abd-Elaal, Ahmed Elliethy, Gouda I. Salama
> Military Technical College, Cairo, Egypt

> **Note:** The code is not yet released. It will be made publicly available upon acceptance of the paper.

## Summary

This work presents a layer-aware hybrid compression framework for large language models (LLMs) that combines targeted structured pruning with selective knowledge distillation.

- **Layer-aware profiling.** Analysis of the LLaMA3 architecture shows that the feed-forward network (FFN) sublayers account for roughly 70% of the model parameters, motivating FFN-focused compression.
- **Structured pruning via weight pooling.** Each FFN weight matrix (`W1`, `W2`, `W3`) is reduced along its intermediate (hidden) dimension by mean pooling over non-overlapping windows of three consecutive neurons. For LLaMA3-8B this shrinks the intermediate dimension from 14,336 to 4,778 while preserving the embedding dimension (4,096), keeping the SwiGLU gate consistent and the architecture otherwise intact.
- **Selective knowledge distillation.** Only the pruned FFN sublayers are retrained, layer by layer, to match the corresponding FFN outputs of the original uncompressed teacher model using a mean squared error loss computed at the FFN sublayer output.
- **Results.** The approach reduces model size by about 47% and improves generation throughput by about 48.8%, while retaining competitive accuracy relative to existing pruning methods at 40--50% compression. Evaluations use the EleutherAI Evaluation Harness (HellaSwag, WinoGrande, WikiText) and DeepEval-based LLM-judged metrics on Wikipedia-Trivia.

## License

Released under the MIT License. See [LICENSE](LICENSE).
