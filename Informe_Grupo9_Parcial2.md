# Informe Grupo 9 - Parcial 2

## Introduccion

En este trabajo del 2do parcial de Aprendizaje Automatico I, el Grupo 9 analizamos la relacion entre indicadores sociales y acceso a la salud en las provincias argentinas. Nuestro objetivo fue estimar la variable `no_healthcare` (falta de acceso a salud) usando dos predictores: `poverty` (pobreza) y `school_dropout` (desercion escolar).

Usamos la base `Tabla_GDP_1parcial.xlsx` y el analisis lo hicimos en el notebook `grupo9_parcial.ipynb`. Primero limpiamos los datos: sacamos provincias repetidas (Formosa aparecia 3 veces) y despues excluimos las filas que tenian datos faltantes en las variables que nos tocaron. Pasamos de 24 filas a 22 provincias unicas y, al final, nos quedaron **18 provincias** con datos completos para modelar.

Provincias excluidas y motivo:

| Provincia | Motivo |
|---|---|
| Chubut | faltante en `poverty` |
| Entre Rios | faltante en `school_dropout` y `no_healthcare` |
| Mendoza | faltante en `school_dropout` |
| Salta | faltante en `no_healthcare` |

No completamos datos faltantes a mano porque no teniamos una forma clara de hacerlo sin inventar valores.

## Desarrollo

### 1) Estadistica descriptiva de variables

Se trabajo con 18 observaciones (provincias) y las siguientes estadisticas:

| Variable | count | mean | std | min | 25% | 50% | 75% | max |
|---|---:|---:|---:|---:|---:|---:|---:|---:|
| poverty | 18 | 10.0256 | 3.6234 | 3.3988 | 8.0605 | 9.3454 | 12.5001 | 17.0356 |
| school_dropout | 18 | 1.8293 | 1.2337 | 0.2041 | 0.8126 | 1.6968 | 2.7985 | 3.8643 |
| no_healthcare | 18 | 50.9835 | 9.5353 | 29.2321 | 45.5483 | 49.3705 | 56.9158 | 65.8126 |

Lo que vimos:
- `no_healthcare` varia bastante entre provincias (desvio 9.54).
- `poverty` tambien tiene diferencias claras entre provincias.
- `school_dropout` tiene menos dispersion, pero hay algunos valores altos.

### 2) Hallazgos de EDA

Se generaron y guardaron los siguientes graficos:
- `graficos/eda_graficos.png` (scatter pobreza, scatter desercion y mapa de correlaciones)

Observaciones principales:
- La relacion entre `poverty` y `no_healthcare` es positiva y mas fuerte que con desercion.
- Correlaciones observadas:
  - `corr(poverty, no_healthcare) = 0.6996`
  - `corr(school_dropout, no_healthcare) = 0.4190`
  - `corr(poverty, school_dropout) = 0.4163`
- Los scatters muestran tendencia creciente, con dispersion que sugiere posible no linealidad leve.

### 3) Modelado y comparacion de resultados

Se aplico:
- particion `train_test_split(test_size=0.2, random_state=42)`,
- validacion cruzada complementaria `k=5`,
- modelos: lineal y polinomiales grado 2, 3 y 4.

Metricas calculadas: R2, RMSE y MAE en test, junto con promedio de CV.

#### Definicion de metricas

Para comparar modelos usamos tres metricas:

- **R2 (coeficiente de determinacion):** mide que proporcion de la variacion de `no_healthcare` explica el modelo. Va de menos infinito a 1; mas cerca de 1 es mejor. Cerca de 0 significa que casi no explica nada. Si es negativo, el modelo es peor que predecir siempre el promedio (~51%).
- **RMSE (raiz del error cuadratico medio):** mide el error en **puntos porcentuales** (misma unidad que Y), pero penaliza mas los errores grandes. Minimo 0; mas bajo es mejor.
- **MAE (error absoluto medio):** mide el error promedio en puntos porcentuales, sin elevar al cuadrado. Minimo 0; mas bajo es mejor.

En nuestro mejor modelo (grado 2), RMSE = 6,99 y MAE = 5,67 significan que nos equivocamos unos **6–7 puntos porcentuales** en promedio al predecir la falta de cobertura.

| Modelo | R2 test | RMSE test | MAE test | R2 CV mean | RMSE CV mean | MAE CV mean |
|---|---:|---:|---:|---:|---:|---:|
| Polinomio grado 2 | 0.4572 | 6.9896 | 5.6680 | -0.0116 | 8.3652 | 6.8993 |
| Polinomio grado 3 | 0.0861 | 9.0689 | 6.7515 | -1.7446 | 13.0115 | 9.7409 |
| Lineal | 0.0358 | 9.3153 | 6.6055 | 0.1721 | 8.2949 | 6.2463 |
| Polinomio grado 4 | -228.2428 | 143.6362 | 109.7086 | -6691.0266 | 682.5248 | 336.3193 |

La tabla completa quedo en `tabla_metricas.csv`.

Se genero ademas un grafico comparativo de R2 en test:
- `graficos/comparacion_r2_test.png` (lineal, grado 2 y grado 3; el grado 4 se omitio por distorsionar el eje)

### 4) Observaciones del analisis

- El polinomio grado 4 se fue al extremo: errores enormes y R2 negativo (claro sobreajuste).
- El grado 3 no mejoro respecto al lineal.
- El grado 2 fue el mejor en el conjunto de prueba (test).
- En validacion cruzada (k=5), el modelo lineal fue mas estable. Con solo 18 provincias, los resultados pueden cambiar segun como se parten los datos.

Se generaron ademas graficos de diagnostico del mejor modelo en test:
- `graficos/mejor_modelo.png` (prediccion vs real y residuos)

## Conclusion

### 1) Que modelo se ajusta mejor?

El modelo que mejor se ajusta en el conjunto de prueba es el **polinomio de grado 2**.

### 2) Por que? (metricas)

Lo elegimos porque en test tuvo los mejores resultados de todos los modelos que probamos:

- **R2 = 0.4572** (explica alrededor del 46% de la variacion de `no_healthcare` en prueba)
- **RMSE = 6.9896** (error tipico de ~7 puntos porcentuales, penalizando errores grandes)
- **MAE = 5.6680** (en promedio nos equivocamos ~5,7 puntos porcentuales)

Para comparar: el modelo lineal tuvo R2 = 0.0358 en test, y el grado 4 tuvo R2 = -228.24 (o sea, empeoro muchisimo). El grado 2 fue el que mejor balanceo ajuste y error en la prueba que nos pidio la consigna.

### 3) Es defendible frente al sobreajuste?

Si, con matices. El grado 4 nos mostro que meter demasiada complejidad con pocas provincias es malo: el modelo "memoriza" y predice peor. El grado 2 no es tan simple como el lineal, pero tampoco es tan complejo como el grado 4.

Tambien vimos que en validacion cruzada el lineal fue mas estable (R2 CV = 0.17 vs -0.01 del grado 2). Eso lo mencionamos porque con **18 provincias** los resultados pueden cambiar segun como se dividen train y test. Aun asi, para la comparacion en test que pedia el parcial, el grado 2 fue el ganador.

### 4) Implicacion interpretativa

En las provincias que analizamos, a mayor **pobreza** suele haber mayor **falta de acceso a salud** (correlacion 0.70). La **desercion escolar** tambien se relaciona, pero con menos fuerza (correlacion 0.42). No es una prueba de causalidad, pero los datos apoyan que ambas variables sirven para estimar el problema de acceso a la salud que nos asigno el Grupo 9.

### Limitaciones del trabajo

- Trabajamos con 18 provincias (excluimos 4 por datos faltantes).
- El tamano muestral es chico para modelos complejos.
- Los resultados dependen de como se parte train/test.
