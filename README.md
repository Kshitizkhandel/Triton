# Triton 
This repo collects Triton kernels (and Python harnesses) for a set of fundamental GPU operations used in modern deep learning: vector addition, softmax, matrix multiplication, layer normalization, FlashAttention, and cross-entropy. The code is optimized for clarity and reproducibility so you can use it as a baseline for research (profiling, algorithmic changes, or system-level comparisons).

*Note:* All kernels were  tested and benchmarked on an Nvidia RTX 4060 Ti. 