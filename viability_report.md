# Viability Assessment Report: Adapting GSSK for ETC Kernel A

## 1. Executive Summary
This report assesses the viability of adapting the **General Systems Simulation Kernel (GSSK)**—a C99/WebAssembly numerical engine—as the foundation for **Kernel A** of the **EnerSys Trading Compiler (ETC)**.

Our assessment concludes that while GSSK provides a robust, high-performance substrate for forward ODE integration, significant architectural adaptations are required to meet the "Scientific Machine Learning" (SciML) requirements of Kernel A (PINNs, SINDy, and Adjoint Sensitivity). However, given GSSK's clean C99 implementation and "zero-dependency" design, it is an **excellent candidate** for this adaptation, particularly for deployment in low-latency WASM or hardware-accelerated environments.

---

## 2. Requirement Mapping & Gap Analysis

| Feature | ETC Kernel A Requirement | GSSK Current Capability | Gap / Adaptation Effort |
| :--- | :--- | :--- | :--- |
| **Language** | C99 (Optimized for x86/ARM) | C99 (WebAssembly target) | **Minimal.** GSSK is already highly portable. |
| **Solver** | Neural ODEs (Continuous-time) | Euler / RK4 (Fixed $\Delta t$) | **Moderate.** Needs adaptive stepping for stiff systems. |
| **Parameterization** | Dynamic $k_{friction}(t)$ (PINN) | Static coefficients ($k$) | **Major.** Requires API for real-time param injection. |
| **Equation Discovery** | Arbitrary SINDy polynomials | Fixed primitives (linear, interaction) | **Moderate.** Extend logic types or add expression evaluator. |
| **Differentiability** | Adjoint Sensitivity Solver | Forward Integration Only | **Major.** Requires implementing the backward ODE pass. |
| **Data Ingestion** | L3 Tick Data (Nanosecond) | Step-based batch simulation | **Moderate.** Add hybrid state-reset/correction logic. |

---

## 3. Deep Dive: Key Adaptation Areas

### 3.1. Scientific Machine Learning (SciML) Integration
Kernel A relies on **Physics-Informed Neural Networks (PINNs)** to estimate hidden variables. We evaluated two integration strategies:

*   **Option A: In-Kernel Neural Inference**: Implementing a lightweight MLP inference engine in C99.
    *   *Viability*: High for execution. Lowers latency by avoiding FFI.
    *   *Recommendation*: Use this for the "Forward" pass in production.
*   **Option B: External Parameter Pushing (JAX -> GSSK)**: Python/JAX performs inference and pushes $k(t)$ to GSSK via FFI.
    *   *Viability*: High for development/research.
    *   *Recommendation*: Use this during the "Alpha Vault" training phase.

**Proposed Adaptation**: Extend GSSK with a `NEURAL` edge logic type that accepts a pointer to a weight buffer, allowing the forward pass to occur during the ODE step.

### 3.2. Adjoint Sensitivity & Differentiability
For Kernel A to participate in the SciML pipeline as a "Neural ODE" layer, GSSK must support gradient calculation.
*   **Adjoint Method**: This is the "best practice" for high-dimensional ODE optimization. It requires GSSK to solve the "Adjoint ODE" backwards in time.
*   **Viability**: This is a significant mathematical extension but entirely feasible within the current C99 architecture since GSSK already manages state vectors and dQ vectors cleanly.

### 3.3. SINDy-Discovered Equations
SINDy often discovers equations like $\dot{X} = k_1 X_1^2 + k_2 X_1 X_2$.
*   **Adaptation**: GSSK's JSON schema should be updated to support a `POLYNOMIAL` logic type. Instead of a single `k`, the edge would define an array of coefficients and exponents. This avoids the overhead of a full string-based expression parser while maintaining 100% compatibility with SINDy's output.

### 3.4. High-Frequency Tick Handling
Tick data is discrete and noisy. Best practice for Kernel A is a **Hybrid System** approach:
1.  **Observables** (e.g., L3 Depth): Updated via **Direct State Correction**. The GSSK state is "clamped" to the latest tick value.
2.  **Unobservables** (e.g., institutional pressure): Corrected via **Flux Adjustment**. The difference between model prediction and observations generates a "corrective flow" that steers the ODE trajectory without causing numerical discontinuities.

---

## 4. Architectural Recommendation: The "GSSK-Runtime"
We recommend a split architecture:

1.  **Research Environment (Python/JAX)**: Uses JAX for NEAT/SINDy and PINN training.
2.  **Production Runtime (C99 GSSK)**: A "hardened" version of GSSK that:
    *   Supports the `NEURAL` and `POLYNOMIAL` primitives.
    *   Exposes a **Thread-Safe Hot-Swap API** for updating Digital Twin topologies without dropping ticks.
    *   Compiles to **WASM** for web-based monitoring and **Native C** for HFT execution.

---

## 5. Conclusion
Adapting GSSK for Kernel A is **highly viable**. GSSK's primary value is its "numerical plumbing"—the efficient management of state vectors and integration loops. By extending this plumbing to support dynamic parameters and adjoint sensitivity, GSSK can evolve from a general systems simulator into a specialized "Trading Compiler" runtime.

**Next Steps**:
1.  Prototype the `k(t)` parameter injection API in `src/gssk.c`.
2.  Implement a baseline Adjoint Solver for the `01_decay` reference model.
3.  Extend the JSON schema to accommodate SINDy polynomial weights.
