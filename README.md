# Molecular Modeling in Process Engineering: Portfolio

Computational projects, input files, analysis scripts and the final report for the course **Molecular Modeling in Process Engineering** (A.Y. 2025-2026), part of the MSc in High Performance Computing Engineering at Politecnico di Milano.

The projects use quantum chemistry software (Gaussian 16, Molpro, ORCA, xTB) together with my own scripts in Python and C++ for data analysis, plotting and numerical evaluation.

**Full write-up:** [`report/Report_MolModProcEng.pdf`](report/Report_MolModProcEng.pdf)

## Projects

| Folder | Project | What it covers |
| --- | --- | --- |
| `practical0/` | 1 | Quantized properties: particle in a box, and a C++ program that evaluates hydrogen-like orbitals (Laguerre and Legendre polynomials) for 2D and 3D plots |
| `practical2/` | 2 | Structures and energies of C2H6 and C3H8 with Gaussian and Molpro |
| `practical3/` | 3 | Partition functions and thermodynamic quantities from quantum chemical calculations (CH4, C2H6, CO, H2O, NO2) |
| `practical4/` | 4 | Energies, basis set limits and partition functions (Pople vs. Dunning basis sets; HF, DFT, MP2, CCSD(T)) |
| `practical5/` | 5 | Rate constants of abstraction reactions with transition state theory |
| `practical6/` | 6 | First-principles NMR chemical shifts and J-couplings (GIAO), compared with experiment |
| `practical7/` | 7 | Chemical kinetics and transition state theory, with Wigner and Eckart tunneling corrections |
| `practical8/` | 8 | Minimum energy path of CH4 dissociation with HF, CASSCF and CASPT2 |
| `practical9/` | 9 | Vibrational spectroscopy: static harmonic spectra and anharmonic spectra from Born-Oppenheimer molecular dynamics (xTB, ORCA) |

Each folder contains input files (`.com`, `.inp`, `.xyz`, `.gzmat`), extracted data (`.csv`, `.xlsx`), scripts (`.py`, `.cpp`, `.sh`) and plots (`.png`).

## Methods

- **DFT:** B3LYP, M06-2X, wB97X-D
- **Ab initio:** HF, MP2, CCSD(T)
- **Multi-reference:** CASSCF, CASPT2
- **Dynamics:** BOMD with xTB, analysed with velocity autocorrelation functions and Fourier transforms

## What is not in this repository

- **Course handouts** and scripts written by the course staff are not included, since they are not mine to share. The project 9 workflow uses the `dragonball-vispec` tools; see the project's own documentation for them.
- **Raw molecular dynamics trajectories** (several hundred MB) are not stored here. The inputs, the workflow script and the resulting spectra are.

## Author

**Giorgio Venezia**

- [LinkedIn](https://www.linkedin.com/in/giorgio-venezia-616053356/)
- [GitHub](https://github.com/giovene44)