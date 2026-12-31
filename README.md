## Focus

I am a computer vision researcher learning to build secure, safety-critical perception systems designed to be verified, not just tested. Alongside my research, I explore low-level systems, GPU compute, and secure programming, examining how memory-safety bugs turn into exploits and how to design code that rules them out by construction.

## Philosophy

As learned components enter the perception stack, different people usually own the models, their low-level systems, and the assurance that they work correctly. I am working to become an engineer who can be trusted with all three:

* **Model Layer:** Hierarchical segmentation, salient object tracking, and failure-mode benchmarking in cluttered scenes (`Python`, `PyTorch`).
* **Data & Compute Layer:** Zero-copy vision pipelines, real-time sensor simulation, and custom GPU kernels (`C++`, `CUDA`, `Vulkan`, `GLSL`).
* **Kernel & Assurance Layer:** Allocator discipline, type-level invariants, and machine-checked proofs (`C23`, `Rust`, `Ada/SPARK`, `Lean 4`, `Verus`).

## Publications

* *Hierarchical Instance Tracking to Balance Privacy Preservation with Accessible Information.* **WACV 2026.**
* *SPIN: Hierarchical Segmentation with Subpart Granularity in Natural Images.* **ECCV 2024.**
* *Interpreting COVID Lateral Flow Tests' Results with Foundation Models.* **CVPR Workshops 2024.**
* *Salient Object Detection for Images Taken by People with Vision Impairments.* **WACV 2024.**

### Repositories

| [`no-unwrap/research`](https://github.com) | [`no-unwrap/development`](https://github.com) |
| :--- | :--- |
| Teardowns, derivations, and notes in math, physics, and architecture. | Portfolio projects with explicit error handling, testing, and verification. |
| **[`no-unwrap/no-unwrap`](https://github.com)** | **[`no-unwrap/no-unwrap.github.io`](https://github.com)** |
| Requests for Discussion: architecture proposals, design trade-offs, and notes. | Publications, essays, and projects in vision, systems, and verification. |
