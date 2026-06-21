# Speech de exposición — Grupo 9 · Parcial 2 · Aprendizaje Automático I

> **Orden de oradores:** Andrea → Javier → Santiago → Cristian → Lucas  
> **Duración total objetivo:** ~12–14 min  
> **Fuentes verificadas:** `Informe_Grupo9_Parcial2.md`, `tabla_metricas.csv`, `Guia_Defensa_Oral_Grupo9.md`, `grupo9_parcial.ipynb`

---

## Apertura grupal (Andrea — ~30 s)

**Meta:** Pantalla con título del trabajo o primera celda del notebook `grupo9_parcial.ipynb`.

**Speech:**

Buenos días. Somos el **Grupo 9** de Aprendizaje Automático I. Hoy les vamos a presentar nuestro segundo parcial: estimamos la **falta de acceso a la salud** en provincias argentinas usando **pobreza** y **deserción escolar** como variables predictoras. El trabajo lo hicimos en el notebook `grupo9_parcial.ipynb` y lo documentamos en el informe del grupo. Les hablan, en este orden, **Andrea**, **Javier**, **Santiago**, **Cristian** y **Lucas**. Arranco yo con el problema y los datos; después cada compañero sigue con su parte del modelado y la conclusión.

---

## Bloque 1 — Andrea (~2,5 min)

**Meta:** ~2 min 30 s · Mostrar `Tabla_GDP_1parcial.xlsx` (referencia), celda de limpieza del notebook y `graficos/eda_graficos.png`.

**Speech:**

La consigna del Grupo 9 nos pidió predecir `no_healthcare`: la **falta de cobertura de salud** en cada provincia, medida en **puntos porcentuales**. Como predictores usamos `poverty`, la tasa de pobreza, y `school_dropout`, la deserción escolar. La pregunta de fondo es simple: ¿podemos estimar cuánta gente queda afuera del sistema de salud a partir de esos dos indicadores sociales? No es un ejercicio abstracto: cada fila es una provincia real y la variable Y resume un problema de acceso que el enunciado nos asignó modelar con aprendizaje supervisado.

Partimos de la base `Tabla_GDP_1parcial.xlsx`. Ahí veníamos con **24 filas**, pero **Formosa aparecía repetida tres veces**, así que sacamos duplicados y nos quedamos en **22 provincias únicas**. Después hicimos una limpieza estricta: excluimos toda fila con datos faltantes en las variables que nos tocaban. **No imputamos** — o sea, no inventamos valores — porque no teníamos una forma defendible de completar esos huecos. Quedaron fuera **Chubut** por faltante en pobreza, **Entre Ríos** por faltantes en deserción y en falta de salud, **Mendoza** por deserción, y **Salta** por falta de salud. Al final modelamos con **18 provincias** completas.

Con esas 18 observaciones hicimos estadística descriptiva y EDA antes de entrenar cualquier modelo. La variable objetivo `no_healthcare` tiene una media de alrededor del **51%**, con bastante dispersión entre provincias — el desvío ronda **9,5 puntos** y el rango va de aproximadamente **29% a 66%**. Eso ya nos dice que hay diferencias grandes entre jurisdicciones y que un modelo tiene de qué variación explicar. En los gráficos de `graficos/eda_graficos.png` — scatter de pobreza, scatter de deserción y mapa de correlaciones — se ve una tendencia clara: a más pobreza, en general hay más falta de acceso a la salud. Numéricamente, la correlación entre `poverty` y `no_healthcare` es **0,70** — en el informe figura **0,6996** — y la de `school_dropout` con la misma Y es **0,42** — exactamente **0,4190**. O sea, la pobreza acompaña más fuerte; la deserción también correlaciona, pero con menos intensidad. Los scatter plots muestran dispersión alrededor de la tendencia, lo que después nos motivó a probar modelos un poco más flexibles que una recta.

Ese es el panorama de datos: muestra chica, limpia y con señales claras en el EDA. Con ese contexto, **Javier** les explica cómo armamos el primer modelo.

**Handoff:** «Con ese contexto, **Javier** les explica el modelo de regresión lineal y cómo partimos train y test.»

**Notas de defensa:**

- Si preguntan por qué no imputamos: «Porque faltaban datos en variables clave y completar a mano sería inventar; preferimos trabajar solo con filas completas y ser transparentes con las exclusiones.»
- Si preguntan cuántas provincias quedaron: «**18** después de sacar duplicados de Formosa y excluir cuatro provincias por NA en pobreza, deserción o falta de salud.»
- Si preguntan si correlación es causalidad: «No; solo describe asociación en nuestra muestra. La interpretación causal la retoma Lucas al cerrar.»

---

## Bloque 2 — Javier · Regresión lineal (~2,5 min)

**Meta:** ~2 min 30 s · Celda de `train_test_split` y regresión lineal en `grupo9_parcial.ipynb`; opcional captura de `coef_` e `intercept_`.

**Speech:**

Gracias, Andrea. El primer modelo que probamos es una **regresión lineal**: el modelo base de la consigna, **antes** de pasar a los polinomios que muestra Santiago. Usamos **pobreza** y **deserción** como predictores en una sola ecuación: **ŷ = b₀ + b₁·poverty + b₂·school_dropout**, donde ŷ es la falta de cobertura estimada, **b₀** es el intercepto y **b₁** y **b₂** son los coeficientes de cada variable. En scikit-learn eso sale directo del objeto entrenado: el **`intercept_`** y el vector **`coef_`**, igual que vimos en los notebooks del profe.

Usamos `LinearRegression` de sklearn, el mismo enfoque que vimos en clase: ajustamos una recta — no curvas todavía — que combina ambos indicadores para estimar `no_healthcare`. Antes de entrenar, partimos los datos con **`train_test_split`**: **80% entrenamiento y 20% prueba**, con **`random_state=42`** para que el resultado sea reproducible si el profe quiere replicar el notebook. Con **18 provincias**, eso nos da **14 en train** y **4 en test**. La regla que seguimos — y que repite el profe — es medir el desempeño **en test**, no sobre las mismas filas con las que entrenamos. Entrenar y evaluar con las mismas filas inflaría las métricas; el holdout de cuatro provincias simula «datos nuevos» que el modelo no vio al ajustar.

Entrenamos solo con las 14 de train, predecimos las 4 de test, y calculamos métricas ahí. El profe también las llama **Variance score** o **puntaje de varianza** cuando habla del **R²**: mide qué proporción de la variación de `no_healthcare` explica el modelo. Más adelante Cristian define RMSE y MAE en detalle; por ahora alcanza saber que ambos miden error en puntos porcentuales y que **más bajo es mejor**. En test, nuestro lineal quedó **débil**: **R² = 0,04** — en el informe **0,0358** —, **RMSE ≈ 9,32** y **MAE ≈ 6,61**. Traducido: casi no explica la variación en prueba y el error ronda **6 a 9 puntos porcentuales** respecto al valor real de falta de cobertura. Los coeficientes aprendidos tienen sentido de signo con el EDA — más pobreza y más deserción empujan la predicción hacia arriba — pero la recta sola no captura bien el patrón en esas cuatro provincias de prueba.

No voy a adelantar cuál modelo gana la comparación final; eso lo desarrolla Cristian con la tabla completa. Sí alcanza decir que el lineal, con una recta en dos dimensiones, **no alcanzó** en test con la señal que vimos en el EDA — donde había indicios de una curvatura leve. Por eso el siguiente paso natural es sumar flexibilidad con polinomios. **Santiago** les muestra cómo lo hicimos.

**Handoff:** «**Santiago** les muestra los modelos polinómicos de grado 2, 3 y 4.»

**Notas de defensa:**

- Si preguntan por qué 14/4: «Es el 80/20 de `test_size=0.2` sobre 18 filas; con `random_state=42` siempre caen las mismas cuatro provincias en test.»
- Si preguntan qué es `coef_`: «Son los pesos aprendidos por variable; hay uno por predictor más el `intercept_`, que es el valor base de la ecuación.»
- Si preguntan «¿y el ganador?»: «Lo comparamos todos en test; Cristian presenta la tabla y la decisión con R², RMSE y MAE.»

---

## Bloque 3 — Santiago (~2,5 min)

**Meta:** ~2 min 30 s · Celdas de `PolynomialFeatures`, `Pipeline` y bucle de grados 2–4 en el notebook.

**Speech:**

Buenas. El EDA de Andrea mostró correlaciones fuertes pero también dispersión en los scatter: no parecía un línea perfecta. Entonces probamos **regresión polinómica** con los **mismos dos predictores**, pero permitiendo **términos cuadráticos, cúbicos y de cuarto grado**, más las interacciones que genera el polinomio. En código no reescribimos la matemática a mano: usamos un **`Pipeline`** de sklearn que encadena **`PolynomialFeatures`** — que expande las columnas según el grado — con **`LinearRegression`**. El ajuste sigue siendo lineal en los parámetros, pero la frontera de decisión respecto de pobreza y deserción puede curvarse.

Entrenamos **tres variantes**: grado **2**, **3** y **4**, además del lineal de Javier. Para ser comparables, repetimos **exactamente la misma partición**: **14 provincias en train, 4 en test**, **`random_state=42`**. No cambiamos la semilla ni el porcentaje entre modelos: la comparación es limpia. También corrimos **validación cruzada con k=5** como chequeo complementario, porque con solo 18 filas un solo split puede ser sensible; los números finos de CV los detalla Cristian — acá alcanza decir que existe esa segunda mirada y que la usamos para no confiar ciegamente en una sola división 14/4.

La lógica del diseño es progresiva: grado 2 agrega curvatura moderada sin disparar la cantidad de términos; grado 3 suma más flexibilidad; grado 4 ya es muy expresivo para una muestra tan chica — con dos variables originales, el polinomio de grado 4 genera muchas columnas nuevas y el modelo empieza a tener demasiados grados de libertad. Con **n = 18**, cada grado extra multiplica parámetros y el riesgo de **sobreajuste** — que el modelo memorice train y explote en test — sube mucho. De hecho, en el notebook vas a ver que el grado 4 después da valores absurdos en prueba; no spoileo la tabla entera, pero quédense con la idea: **más complejidad no siempre es mejor** cuando los datos son pocos. El grado 3 queda en el medio y después verán que tampoco supera al 2 en test.

Nosotros **no** vamos a repetir acá la definición larga de R², RMSE y MAE ni la tabla completa: eso es el bloque de Cristian, que es quien enlaza concepto, número y decisión. Yo cierro mi parte diciendo que probamos cuatro modelos bajo el mismo protocolo y que la comparación justa es **siempre en test**. **Cristian** les explica las métricas y justifica cuál elegimos.

**Handoff:** «**Cristian** compara las métricas en test y justifica la elección del mejor modelo.»

**Notas de defensa:**

- Si preguntan qué hace `PolynomialFeatures`: «Genera columnas polinomiales e interacciones a partir de pobreza y deserción; el grado controla hasta qué potencia se expande.»
- Si preguntan por qué un `Pipeline`: «Para que la expansión polinomial se aplique igual en train y en test sin filtrar información del holdout — es la forma correcta de encadenar preprocess + modelo.»
- Si preguntan «¿cuál ganó?»: «En test gana el grado 2; Cristian muestra la tabla y los valores exactos.»

---

## Bloque 4 — Cristian (~3 min)

**Meta:** ~3 min · `tabla_metricas.csv` en pantalla, luego `graficos/comparacion_r2_test.png` y `graficos/mejor_modelo.png`.

**Speech:**

Perfecto. Acá juntamos **concepto, números y decisión**. Usamos tres métricas en el conjunto de **prueba** — las cuatro provincias que el modelo no vio al entrenar.

Primero, **R²**, el **coeficiente de determinación**. El profe también lo nombra **Variance score** o **puntaje de varianza**. Responde: ¿qué fracción de la **variación** de `no_healthcare` explica el modelo? Va de menos infinito a **1**; **más cerca de 1 es mejor**. Cerca de **0** significa que casi no explica nada — predicir siempre la media rinde parecido. Si es **negativo**, el modelo es **peor que la media**; eso es sobreajuste extremo, y lo vimos en el grado 4.

Segundo, **RMSE**: raíz del error cuadrático medio. Está en **puntos porcentuales**, la misma unidad que Y. Penaliza más los errores grandes. **Mínimo 0; más bajo es mejor.**

Tercero, **MAE**: error absoluto medio. También en puntos porcentuales, pero es el error promedio «directo», sin elevar al cuadrado. **Más bajo es mejor.** Si RMSE y MAE están parecidos, no hay outliers rarísimos en el error.

Ahora la **tabla en test** — la tenemos en `tabla_metricas.csv` y en el informe:

| Modelo | R² test | RMSE | MAE |
|--------|--------:|-----:|----:|
| **Polinomio grado 2** | **0,46** | **6,99** | **5,67** |
| Grado 3 | 0,09 | 9,07 | 6,75 |
| Lineal | 0,04 | 9,32 | 6,61 |
| Grado 4 | −228 | 143,6 | 109,7 |

Los valores exactos del CSV: grado 2 → **R² 0,4572**, **RMSE 6,9896**, **MAE 5,6680**; lineal → **0,0358**, **9,3153**, **6,6055**; grado 3 → **0,0861**, **9,0689**, **6,7515**; grado 4 → **−228,24**, **143,64**, **109,71**.

El **ganador en test**, que es lo que pide la consigna del parcial, es el **polinomio de grado 2**: el mayor R² y los menores RMSE y MAE. Explica alrededor del **46%** de la variación en prueba y se equivoca en promedio unos **5,7 a 7 puntos** porcentuales. El lineal quedó atrás en test pese a ser más simple. El grado 3 casi no mejora. El grado 4 **explota**: R² negativo gigante y errores de más de **100 puntos** — memoriza en train y falla en test con **n = 18**.

Seamos **honestos** con la **validación cruzada k=5**: ahí el **lineal** tuvo **R² CV ≈ 0,17** — **0,1721** exacto — y el **grado 2** **≈ −0,01** — **−0,0116**. O sea, en CV el lineal parece más estable; con tan pocas provincias, **cómo se parten train y test importa**. Igual, para la comparación directa en **holdout de 4 provincias**, el grado 2 es el que mejor métricas tuvo. En `graficos/comparacion_r2_test.png` se ve el salto del grado 2; el grado 4 no entra en el gráfico porque distorsiona el eje. En `graficos/mejor_modelo.png` están predicción versus real y residuos del ganador.

Con eso cerramos la evaluación cuantitativa. **Lucas** cierra con implicancias, limitaciones y conclusiones generales.

**Handoff:** «**Lucas** cierra con las implicancias del resultado y las limitaciones del trabajo.»

**Notas de defensa:**

- Si preguntan «¿por qué grado 2 y no lineal si CV favorece al lineal?»: «Porque la consigna pide elegir según métricas en **test**; ahí el grado 2 gana. CV advierte que la muestra es chica y el split sensible — lo decimos con transparencia.»
- Si preguntan «¿R² puede ser negativo?»: «Sí; el grado 4 es el ejemplo: predice peor que siempre decir la media (~51%).»
- Si preguntan unidades de RMSE/MAE: «Puntos porcentuales de `no_healthcare`, no porcentajes relativos del error. MAE 5,67 ≈ 5,7 puntos de error promedio.»

---

## Bloque 5 — Lucas (~2 min)

**Meta:** ~2 min · Slide o informe en conclusión; opcional `graficos/mejor_modelo.png` de fondo.

**Speech:**

Para cerrar, retomamos la pregunta del parcial: **¿qué modelo se ajusta mejor?** Nuestra respuesta, con R², RMSE y MAE en test, es el **polinomio de grado 2**. No porque sea perfecto — un R² de **0,46** no explica todo — sino porque **fue el mejor de los cuatro** que probamos con el mismo train/test **14/4** y **`random_state=42`**. El **lineal** casi no explicaba variación en prueba. El **grado 4** demostró lo opuesto: demasiada complejidad con **18 provincias** termina en sobreajuste y métricas absurdas.

Si nos preguntan por validación cruzada, repetimos la postura honesta de Cristian: en CV el lineal se ve más estable — **R² CV ≈ 0,17** contra **≈ −0,01** del grado 2 —, pero el grado 4 ya nos enseñó que **más grados no ayudan** con tan pocos datos. Eso refuerza que nuestra elección no es «el modelo perfecto para Argentina entera», sino **el mejor balance en la prueba que nos pidieron comparar**. Repetir el experimento con otra semilla podría mover un poco los decimales; por eso el informe insiste en las limitaciones de muestra.

En interpretación social — sin confundir correlación con causalidad — los datos muestran que donde hay **más pobreza** suele haber **más falta de acceso a la salud** — correlación **0,70** — y la **deserción escolar** acompaña con menor fuerza — **0,42**. Eso encaja con la lectura del Grupo 9: ambas variables aportan para **estimar** el problema de cobertura, no para probar causas. Un policymaker podría usar el modelo como señal exploratoria, pero no como prueba de que bajar la deserción solo arregla la salud.

**Limitaciones:** solo **18 provincias** tras excluir cuatro por faltantes; **train 14 / test 4** es una muestra muy chica; cualquier otro split podría mover un poco los números. No generalizaríamos estos coeficientes a todo el país sin más datos ni variables — por ejemplo, no incluimos gasto en salud, densidad médica u otras covariables que en la vida real también importan.

**Cierre grupal:** Muchas gracias por escucharnos. Quedamos atentos a sus **preguntas**.

**Handoff:** *(último orador — invita preguntas al cierre)*

**Notas de defensa:**

- Si preguntan «¿es bueno R² = 0,46?»: «No es un 1, pero con dos predictores y 18 filas es razonable y fue el mejor en test; lo defendemos como ganador comparativo, no como verdad absoluta.»
- Si preguntan por exclusiones: «Chubut, Entre Ríos, Mendoza y Salta por NA en variables clave; preferimos no imputar.»
- Si comparan con un análisis univariado: «Acá es **multivariado** con dos predictores y evaluación en **holdout**; por eso los números no tienen que coincidir con un modelo de una sola X.»

---

## Checklist de ensayo (3 rondas — protocolo de la guía)

Tomado de `Guia_Defensa_Oral_Grupo9.md`. Ideal: reunión grupal ~45–60 min antes de la defensa.

### Ronda 1 — Individual (~10 min cada uno, en casa o antes de juntarse)

- [ ] Cada orador lee su bloque de este speech **en voz alta** y **cronometra**.
- [ ] **Cristian:** practica conceptos (R² / Variance score, RMSE, MAE) + tabla completa. Objetivo: **~3 min** sin leer palabra por palabra.
- [ ] **Lucas:** practica cierre **~2 min** e invitación a preguntas.
- [ ] **Todos:** repasar la mini-tabla de métricas y poder explicar R², RMSE y MAE con palabras propias.

### Ronda 2 — Ensayo completo cronometrado (1 pasada, ~12–14 min)

- [ ] Orden **Andrea → Javier → Santiago → Cristian → Lucas**, **sin interrupciones**.
- [ ] Un compañero anota tiempos, trabas y handoffs flojos.
- [ ] Tener abierto: `tabla_metricas.csv`, `graficos/mejor_modelo.png`, `graficos/eda_graficos.png`, `graficos/comparacion_r2_test.png`.

### Ronda 3 — Simulacro del profe (15–20 min)

- [ ] Un integrante hace de «profe» y dispara preguntas de la FAQ de la guía.
- [ ] Preguntas obligatorias:
  - «¿Qué es R² y por qué 0,46 es bueno o malo?»
  - «¿RMSE y MAE en qué unidades están?»
  - «¿Qué pasa si R² es negativo?»
  - «¿Por qué grado 2 y no lineal si CV favorece al lineal?»
- [ ] **Regla:** responder en **2–3 oraciones**, mirando al profe, no al papel.

### Criterio de «listos»

- [ ] Los cinco explican R², RMSE y MAE con palabras propias.
- [ ] Cristian enlaza **concepto → número → decisión** (grado 2).
- [ ] Ensayo completo entra en **12–15 min**.
- [ ] Nadie lee el informe; solo esta guía, la tabla y los gráficos.

---

## Notas de verificación numérica (referencia interna)

| Dato | Informe / CSV | Uso en speech (voz) |
|------|---------------|---------------------|
| Provincias finales | 18 | 18 |
| Train / test | 14 / 4 | 14 / 4 |
| `random_state` | 42 | 42 |
| corr(poverty, Y) | 0.6996 | 0,70 |
| corr(school_dropout, Y) | 0.4190 | 0,42 |
| Lineal R² test | 0.0358 | 0,04 |
| Lineal RMSE / MAE | 9.3153 / 6.6055 | 9,32 / 6,61 |
| Grado 2 R² / RMSE / MAE | 0.4572 / 6.9896 / 5.6680 | 0,46 / 6,99 / 5,67 |
| Grado 3 R² / RMSE / MAE | 0.0861 / 9.0689 / 6.7515 | 0,09 / 9,07 / 6,75 |
| Grado 4 R² / RMSE / MAE | −228.2428 / 143.6362 / 109.7086 | −228 / 143,6 / 109,7 |
| R² CV lineal | 0.1721 | 0,17 |
| R² CV grado 2 | −0.0116 | −0,01 |

**Estado:** Todas las cifras citadas coinciden con `Informe_Grupo9_Parcial2.md` (tabla líneas 69–74) y `tabla_metricas.csv`.
