# 💧 Water Quality Analysis — Villa Verde Water System

**Python data-analysis pipeline that evaluates drinking water, wastewater and river samples from a municipal water system against regulatory limits, across several sampling campaigns.**

![Python](https://img.shields.io/badge/Python-3776AB?style=flat-square&logo=python&logoColor=white)
![pandas](https://img.shields.io/badge/pandas-150458?style=flat-square&logo=pandas&logoColor=white)
![Matplotlib](https://img.shields.io/badge/Matplotlib-11557C?style=flat-square)
![Excel](https://img.shields.io/badge/Excel_I/O-217346?style=flat-square&logo=microsoftexcel&logoColor=white)

## Problem

In the Villa Verde case study, the town monitors three parts of its water system — **drinking water, the river and wastewater discharges** — at several sampling points and campaigns. The goal is to turn the raw measurements into evidence: which points exceed the maximum permissible limits, when, and for which parameters.

## What the pipeline does

1. **Loads** measurements and regulatory limits from an Excel workbook (`Datos` and `Limites` sheets).
2. **Aggregates** each variable by system, sampling point and campaign, and exports the summaries to a results workbook.
3. **Compares against limits** for each system (drinking water, river, wastewater) using a helper that looks up the limit and unit of every variable.
4. **Plots**:
   - temporal evolution per point (BOD₅, COD, TSS, flow, precipitation),
   - spatial comparison across all campaigns,
   - box plots per sampling point with the regulatory limit drawn on top.

Parameters analyzed: **BOD₅ (DBO5), COD (DQO), total suspended solids (SST), flow rate and precipitation.**

## Sample outputs

| BOD₅ by sampling point | COD by sampling point |
|---|---|
| ![BOD5](boxplot_DBO5_mgL_por_punto.png) | ![COD](boxplot_DQO_mgL_por_punto.png) |

## Repository contents

| File | Description |
|---|---|
| `main.py` | Entry point: loads data, builds summaries and generates every chart |
| `analisis_puntos.py` / `analisis_campaña.py` | Temporal and per-campaign analysis |
| `generar_boxplots.py` | Box plots per sampling point against limits |
| `funcion_auxiliar.py` | Limit and unit lookup per variable and system |
| `VillaVerde_WaterSystemData.xlsx` | Input data and limits |
| `Resultados_VillaVerde_Grupo01.xlsx` | Generated results |
| `Version_final.ipynb` | Final notebook with the full analysis |

## Run it

```bash
pip install pandas matplotlib openpyxl
python main.py
```

---

*Final project, Algorithms course (2025-2) — Systems Engineering, Universidad de Antioquia.*
