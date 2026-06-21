# 2do Parcial — Aprendizaje Automático I · Grupo 9

Trabajo de laboratorio sobre **regresión** para estimar la falta de acceso a la salud (`no_healthcare`) en provincias argentinas, a partir de **pobreza** (`poverty`) y **deserción escolar** (`school_dropout`).

Repositorio del entregable: notebook reproducible, informe, gráficos y guía para la defensa oral.

---

## Objetivo

Comparar un modelo **lineal** con regresiones **polinomiales** (grados 2, 3 y 4) y elegir el que mejor predice `no_healthcare` en un conjunto de prueba, usando R², RMSE y MAE.

---

## Resultado principal

| Modelo | R² (test) | RMSE (test) | MAE (test) |
|--------|----------:|------------:|-----------:|
| **Polinomio grado 2** | **0,46** | **6,99** | **5,67** |
| Lineal | 0,04 | 9,32 | 6,61 |
| Polinomio grado 3 | 0,09 | 9,07 | 6,75 |
| Polinomio grado 4 | −228,24 | 143,64 | 109,71 |

El **polinomio de grado 2** fue el mejor en test: explica alrededor del **46%** de la variación y se equivoca unos **6–7 puntos porcentuales** en promedio. El grado 4 muestra **sobreajuste** severo con solo 18 provincias.

Hallazgos del EDA:
- Correlación `poverty` ↔ `no_healthcare`: **0,70**
- Correlación `school_dropout` ↔ `no_healthcare`: **0,42**

---

## Estructura del repositorio

```
.
├── grupo9_parcial.ipynb      # Notebook principal (código + interpretación por celda)
├── Informe_Grupo9_Parcial2.md # Informe escrito del trabajo
├── Guia_Defensa_Oral_Grupo9.md # Guía para presentar y responder preguntas
├── Speech_Exposicion_Grupo9.md  # Guión para exposición oral
├── Tabla_GDP_1parcial.xlsx   # Datos fuente
├── tabla_metricas.csv        # Métricas exportadas de los modelos
├── requirements.txt          # Dependencias Python
├── graficos/                 # Figuras generadas (EDA, comparación, diagnóstico)
└── 2DO_PARCIAL_APRENDIZAJE AUTOMATICO I.pdf  # Consigna del parcial
```

---

## Cómo ejecutar

### 1. Clonar e instalar

```bash
git clone https://github.com/javi2481/2do_parcial_laboratorio.git
cd 2do_parcial_laboratorio
python -m pip install -r requirements.txt
```

### 2. Abrir el notebook

```bash
jupyter notebook grupo9_parcial.ipynb
```

En VS Code o Cursor: abrir `grupo9_parcial.ipynb` y usar **Run All**.

### Requisitos

- Python 3.10+
- Dependencias: `pandas`, `numpy`, `matplotlib`, `scikit-learn`, `jupyter`, `openpyxl`

---

## Flujo del análisis

1. **Carga y limpieza** — 24 → 22 → **18 provincias** (sin imputar faltantes).
2. **EDA** — estadísticas, correlaciones y gráficos en `graficos/eda_graficos.png`.
3. **Partición** — 14 train / 4 test (`random_state=42`).
4. **Modelado** — lineal + polinomios 2, 3 y 4; validación cruzada k=5.
5. **Evaluación** — tabla de métricas, barras de R² y diagnóstico del mejor modelo.

Cada paso del notebook incluye una celda **Interpretación** que explica qué significan los números y gráficos.

---

## Limitaciones (importante para la defensa)

- Muestra chica: **18 provincias**, test con solo **4** casos.
- En validación cruzada el **lineal** es más estable que el grado 2; en **test** gana el grado 2 (criterio de la consigna).
- Las correlaciones no implican causalidad.

---

## Equipo

**Grupo 9** — Aprendizaje Automático I

---

## Licencia y uso

Material académico para el parcial de laboratorio. Los datos provienen de `Tabla_GDP_1parcial.xlsx` provista en la cursada.
