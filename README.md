## Focus

I am a computer vision researcher learning to build secure, safety-critical perception systems designed to be verified, not just tested. Alongside my research, I explore low-level systems, GPU compute, and secure programming, examining how memory-safety bugs turn into exploits and how to design code that rules them out by construction.

## Philosophy

As learned components enter the perception stack, different people usually own the models, their low-level systems, and the assurance that they work correctly. I am working to become an engineer who can be trusted with all three:

* **Model Layer:** Architecture design, training, calibration, and systematic failure-mode evaluation (`Python`, `PyTorch`).
* **Data Layer:** Dataset construction and engineering, annotation pipelines, synthetic data generation, and zero-copy ingestion (`Python`, `C++`, `CUDA`).
* **Kernel Layer:** Deterministic systems programming, custom GPU compute kernels, allocator discipline, and hardware-aware execution (`C23`, `C++`, `Rust`, `CUDA`, `Vulkan`).
* **Assurance Layer:** Type-level invariants, static analysis, race-free concurrency, and machine-checked verification (`Rust`, `Ada/SPARK`, `Lean 4`, `Verus`).


## Repositories

| [`no-unwrap/research`](https://github.com) | [`no-unwrap/development`](https://github.com) |
| :--- | :--- |
| Teardowns, derivations, and notes in math, physics, and architecture. | Portfolio projects with explicit error handling, testing, and verification. |
| **[`no-unwrap/no-unwrap`](https://github.com)** | **[`no-unwrap/no-unwrap.github.io`](https://github.com)** |
| Requests for Discussion: architecture proposals, design trade-offs, and notes. | Publications, essays, and projects in vision, systems, and verification. |
