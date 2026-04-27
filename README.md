# Detección de Texto Sintético en Resúmenes Científicos

**Trabajo de Fin de Grado (TFG) — Grado en Ingeniería Informática, Universitat de les Illes Balears (UIB)**  
**Curso académico 2025–26 · Francesc Gayà Piña**  
**Supervisores: Antoni Jaume Capó, Miquel Miró Nicolau**

---

## Descripción general

Este repositorio contiene el código fuente y el manuscrito en LaTeX del trabajo de fin de grado:

> *Identificació de texts sintètics generats per models de llenguatge de gran escala*  

El trabajo investiga si un conjunto de **características estilométricas** puede distinguir entre resúmenes científicos escritos por humanos y generados presumiblemente por IA, utilizando clasificadores supervisados entrenados sobre un conjunto de datos de ~10.000 resúmenes de Scopus.

El mejor modelo (SVM con kernel RBF, conjunto de características B) alcanza **F1 = 0.844** y **ROC-AUC = 0.912** en el conjunto de test.

---

## Estructura del repositorio

```
.
├── MemoriaTFG.tex          # Main LaTeX document
├── capitols/               # Thesis chapters
│   ├── 01_introduccio.tex
│   ├── 02_estat_art.tex
│   ├── 03_dades_i_metodologia.tex
│   └── 04_resultats.tex
├── Conclusions.tex
├── Resum.tex
├── Acronims.tex
├── Annexos.tex
├── Bibliografia.bib        # BibTeX references
├── imagenes/               # Figures used in the thesis
│   ├── 01_capitulo/
│   ├── 02_capitulo/
│   ├── 03_capitulo/
│   ├── 04_capitulo/
│   └── 05_capitulo/
└── TFG/                    # Experimental code
    ├── notebooks/          # Jupyter notebooks (pipeline stages)
    │   ├── 01_preprocesamiento.ipynb
    │   ├── 02_extraccion_features.ipynb
    │   ├── 02b_extraccion_features_v2.ipynb
    │   ├── 03_auditoria_datos.ipynb
    │   ├── 04_eda_pca.ipynb
    │   ├── 05_modelado_supervisado.ipynb
    │   ├── 06_interpretabilidad_y_analisis_errores.ipynb
    │   ├── 07_analisis_errores.ipynb
    │   └── 08_variacion_features.ipynb
    ├── data/               # Processed datasets (see data note below)
    ├── models/             # Serialized trained models (.pkl)
    └── results/            # Output figures and CSV metrics
```


---

## Métodos

**Características (conjunto B — mejor variante):** longitud media de palabra, longitud media de frase, densidad de puntuación, proporción de hedging, proporción de stopwords, proporción de hapax legomena, MSTTR-50, ratio nombre/verbo, densidad numérica.

**Clasificadores evaluados:** Regresión Logística, SVM lineal, SVM RBF, Random Forest, k-NN, MLP.

**Protocolo:** división estratificada 80/20 train/test · validación cruzada estratificada de 5 folds · GridSearchCV · pipelines de scikit-learn (sin fuga de datos).

| Modelo | F1 (CV) | F1 (test) | ROC-AUC |
|---|---|---|---|
| **SVM RBF (conjunto B)** | 0.847 | **0.844** | **0.912** |
| MLP | 0.838 | 0.829 | 0.909 |
| Random Forest | 0.834 | 0.833 | 0.905 |
| SVM lineal | 0.808 | 0.814 | 0.885 |
| Regresión Logística | 0.806 | 0.808 | 0.884 |
| k-NN | 0.825 | 0.818 | 0.885 |

---