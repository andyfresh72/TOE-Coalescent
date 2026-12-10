https://doi.org/10.5281/zenodo.25018641
# TOE-Coalescent: Formalization in Lean 4 of Coalescent Operative Metaphysics

This repository contains the interactive theorem proving formalization in **Lean 4** for the **Coalescent Operative Metaphysics** framework (TOE-Coalescent).

The primary focus is the machine-checked proof of the **Asymptotic Reduction Theorem** (`asymptotic_reduction_exists`), which establishes the mathematical consistency of phase-space state transitions $\Psi = A + i\Pi$ toward coalescent resonance regimes.

---

## 📄 Repository Structure

```text
TOE-Coalescent/
├── dimostrazione.lean    # Main Lean 4 source file with theorems & proofs
├── lakefile.lean         # Lake package manifest
├── lean-toolchain        # Target Lean 4 toolchain version (v4.37.0-rc2)
└── README.md             # Project overview and build instructions
```

---

## 🛠️ Requirements & Installation

1. **Lean 4 / Elan**: Ensure `elan` (the Lean version manager) is installed on your system.
   ```bash
   elan --version
   ```
2. **Mathlib4 Cache**: Pre-compiled binaries for `Mathlib4` are required for fast type-checking.

---

## 🚀 Building and Verifying

To verify the proofs from the command line:

```bash
# 1. Fetch pre-compiled Mathlib olean files
lake exe cache get

# 2. Build the project and verify all Lean code
lake build
```

Upon success, `lake build` will output:
```text
Build completed successfully (7 jobs).
```

### Verification via VS Code
1. Open the repository folder in **VS Code** with the **Lean 4 extension** installed.
2. Open `dimostrazione.lean`.
3. Press `Ctrl + Shift + Enter` to open the **Lean Infoview**.
4. Navigating to the final tactic (`linarith`) displays **`Goals accomplished`**, confirming 100% formal verification without `sorry` axioms.

---

## 📜 Citation & License

- **License**: [Creative Commons Attribution 4.0 International (CC-BY-4.0)](https://creativecommons.org/licenses/by/4.0/)
- **DOI**: Deposited on [Zenodo](https://zenodo.org) (`10.5281/zenodo.XXXXXXX`)
- **Author**: Andrea Fresko
