# Bayesian population PBPK model of perchloroethylene (PERC) in 3 + 45 Collaborative Cross mouse strains

**Paper:** Dalaijamts C, Cichocki JA, Luo YS, Rusyn I, Chiu WA. 2021. Quantitative characterization of population-wide tissue- and metabolite-specific variability in perchloroethylene toxicokinetics in male mice. *Toxicological Sciences* 182(2): 168–182. https://doi.org/10.1093/toxsci/kfab057

**MCMC output data:** Dryad, https://doi.org/10.5061/dryad.brv15dv94

## About

The modeling workflow has several steps and components. The diagram below shows each step and its inputs and outputs.

![A workflow describing the steps of modeling processes and their inputs and outputs](https://github.com/ChimkaD/PBPK-perc/blob/main/Model%20Files/Figure%201.jpg)

*Figure 1. Modeling workflow: steps, inputs, and outputs.*

## Repository contents

- **Data/**: in vivo PK data in Collaborative Cross mice
- **Model files/**: Bayesian PBPK model files
- **Analysis/**: Analysis of model outputs in R
- **GSA/**: Global Sensitivity Analysis files

## Software

- **MCMC simulations** (preliminary and final models): MCSim v5.6.5 on Linux, Terra cluster, High Performance Research Computing, Texas A&M University
- **Global sensitivity analysis:** `pksensi` R package v1.2.0 (developed in the Chiu lab, Texas A&M University)
- **Model fit evaluation:** MCSim v5.6.5 on Windows
- **Dose-metric predictions:** MCSim under R on Windows

## References

- GNU MCSim: https://www.gnu.org/software/mcsim/
- MCSim under R: https://github.com/nanhung/MCSim_under_R
- Hsieh NH, Reisfeld B, Chiu WA. pksensi: an R package to apply sensitivity analysis in pharmacokinetic modeling. 58th SOT Annual Meeting, Baltimore, MD, March 10–14, 2019.

*Originally shared at github.com/ChimkaD/PBPK-perc.*

## Contact

Chimeddulam Dalaijamts: [LinkedIn](https://www.linkedin.com/in/chimeddulam-dalaijamts-565a9134/)
