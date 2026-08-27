# Federated Multivariate Assessment for Hospital Profiling (Fed-MAP)

Accompanying code for the paper: "A Federated Multivariate Framework for Profiling Hospital Performance in Coronary Artery Bypass Graft Surgery Outcomes"

## Abstract

**Objectives:** 
Coronary artery bypass grafting (CABG) is performed in nearly 200,000 U.S. patients annually, yet postoperative outcomes vary substantially across hospitals. Current hospital profiling methods are limited in jointly evaluating multiple outcomes, adjusting for case-mix, and analyzing distributed data while preserving patient confidentiality.
**Materials and Methods:**
We developed Fed-MAP (Federated Multivariate Assessment for Hospital Profiling), a federated framework for multidimensional hospital performance assessment without centralizing patient-level data. Fed-MAP fits a multivariate generalized linear mixed-effects model and calculates directly standardized event rates for multiple outcomes. We evaluated Fed-MAP in simulations reflecting the CABG population and applied it to Healthcare Cost and Utilization Project inpatient CABG data from 3 U.S. states and 92 hospitals.
**Results:**
In simulation studies, Fed-MAP closely recovers estimates from a pooled analysis, with average relative bias of 0.007 and 0.019 for hospital- and patient-level covariates, respectively, along with a Pearson correlation between estimated hospital effects and true hospital effects of 0.92 and 0.98 across two outcomes. In the CABG application, Fed-MAP jointly assessed mortality and readmission, identified hospital performance tiers, and characterized hospital attributes associated with performance. Directly standardized event rates ranged from 0.9% to 9.6% for mortality and from 7.7% to 20.3% for readmission across all states and hospitals.
**Discussion:**
Fed-MAP addresses an important practical challenge in health policy: hospital profiling that accounts for variation in patient populations. It enables multidimensional, robust case-mix-adjusted hospital profiling across distributed data while retaining patient-level data locally.
**Conclusions:**
Fed-MAP provides a generalizable and interpretable federated framework for multi-outcome hospital quality assessment and benchmarking in distributed health data networks.

## Data Statement

HCUP and AHA data used for formal CABG analysis is available for purchase from https://cdors.ahrq.gov/.

## Method

## Repository

This repository contains scripts for both simulation studies and an application of the mvdGEM method to a real-world CABG cohort. The folders and files are as follows:

### Simulation

### HCUP Analysis
