# Guia de defensa oral — Grupo 9

## Que tenemos que explicar

Como Grupo 9, modelamos la **falta de acceso a salud** (`no_healthcare`) usando **pobreza** (`poverty`) y **desercion escolar** (`school_dropout`) en provincias argentinas. Tenemos que justificar la limpieza de datos, los modelos que probamos y **por que elegimos el polinomio grado 2**.

El profe no solo quiere numeros: quiere que **entendamos** que es cada metrica, en que unidades esta, que significa acercarse a 0 o a 1, y como eso nos lleva a elegir el modelo.

---

## Reparto sugerido (6 integrantes, ~14 min)

| Integrante | Que dice | Tiempo |
|------------|----------|--------|
| 1 | Problema, variables, objetivo | 2 min |
| 2 | Limpieza: Formosa repetida, 18 provincias, exclusiones | 2 min |
| 3 | EDA: correlaciones y graficos | 2 min |
| 4 | Modelos: lineal + polinomios 2, 3 y 4; train/test y CV | 3 min |
| **5** | **Conceptos de metricas + tabla + por que gana grado 2** | **3 min** |
| **6** | **Conclusion, limitaciones y cierre** | **2 min** |

---

## Conceptos clave — que es cada metrica

Esta seccion es para que **los 6** entiendan los conceptos. El integrante 5 la explica en voz alta; el resto tiene que poder responder si el profe pregunta.

### Contexto de nuestra variable Y

`no_healthcare` mide falta de cobertura de salud en **puntos porcentuales** (por provincia):

- Media ≈ **51%**
- Desvio ≈ **9,5 puntos**
- Rango ≈ **29% a 66%**

Todas las metricas de error (RMSE y MAE) estan en **las mismas unidades que Y**: puntos porcentuales.

---

### R² (coeficiente de determinacion)

**Que mide:** que proporcion de la **variacion** de `no_healthcare` logra explicar el modelo.

**Rango teorico:** de **menos infinito a 1**. En la practica, un modelo razonable suele quedar entre **0 y 1**, pero **puede ser negativo** si el modelo es peor que predecir siempre el promedio.

**Como interpretarlo:**

| Valor de R² | Que significa |
|-------------|---------------|
| **Cerca de 1** | El modelo explica casi toda la variacion (ajuste muy bueno). |
| **Cerca de 0** | Explica muy poco; casi como predecir siempre la media (~51%). |
| **Negativo** | Peor que predecir la media. Sobreajuste extremo (nuestro grado 4). |

**En nuestro trabajo:**

- Polinomio grado 2: **R² = 0,46** → explica ~**46%** de la variacion en test.
- Lineal: **R² = 0,04** → casi no explica nada en test.
- Grado 4: **R² = -228** → el modelo empeoro muchisimo respecto a predecir la media.

**Regla:** a mayor R², mejor (maximo 1).

**Error tipico a evitar:** decir "R² siempre esta entre 0 y 1". No: puede ser negativo cuando el modelo es muy malo.

---

### RMSE (raiz del error cuadratico medio)

**Que mide:** el error del modelo, pero **penaliza mas** los errores grandes (eleva al cuadrado antes de promediar y despues saca raiz).

**Unidades:** puntos porcentuales de `no_healthcare` (igual que Y).

**Rango:** **≥ 0**. **0 = prediccion perfecta**. No tiene tope fijo.

**Como interpretarlo:**

- Si `no_healthcare` varia ~9,5 puntos entre provincias, un RMSE de **6,99** significa que, en promedio (castigando errores grandes), nos equivocamos ~**7 puntos porcentuales**.
- Ejemplo en palabras: si una provincia tiene 50% de falta de cobertura, el modelo podria predecir ~43% o ~57% (error tipico de ese orden).

**En nuestro trabajo:**

- Grado 2: **RMSE = 6,99** (mejor)
- Lineal: **RMSE = 9,32**
- Grado 4: **RMSE = 143,6** (desastre)

**Regla:** a **menor** RMSE, mejor.

---

### MAE (error absoluto medio)

**Que mide:** el error promedio **sin elevar al cuadrado**. Es mas facil de explicar en palabras.

**Unidades:** puntos porcentuales (igual que Y).

**Rango:** **≥ 0**. **0 = perfecto**.

**Como interpretarlo:**

- **MAE = 5,67** → en promedio, el modelo se equivoca unos **5,7 puntos** respecto al valor real de falta de cobertura.

**Diferencia con RMSE:**

- Si RMSE es mucho mayor que MAE → hay provincias con errores muy grandes.
- En nuestro caso: RMSE 6,99 vs MAE 5,67 → estan parecidos; no hay errores extremos raros en test.

**Regla:** a **menor** MAE, mejor.

---

### Mini-tabla para memorizar (integrante 5)

| Metrica | Que mide | Mejor si... | Nuestro mejor modelo (grado 2) |
|---------|----------|-------------|--------------------------------|
| **R²** | Cuanto explica la variacion de Y | Mas alto (max 1) | 0,46 |
| **RMSE** | Error (penaliza errores grandes) | Mas bajo (min 0) | 6,99 |
| **MAE** | Error promedio simple | Mas bajo (min 0) | 5,67 |

---

### Conceptos de soporte (1 frase cada uno)

- **Train / test:** entrenamos con 80% (14 provincias), evaluamos en 20% (4) que el modelo **no vio** al entrenar.
- **Validacion cruzada (k=5):** otra forma de medir sin depender de un solo split; con 18 filas no es perfecta pero da otra mirada.
- **Sobreajuste:** modelo muy complejo que "memoriza" el entrenamiento y falla en prueba (caso grado 4).

```mermaid
flowchart LR
  subgraph metrics [Como elegimos el modelo]
    R2["R2: explica variacion"]
    RMSE["RMSE: error penaliza grandes"]
    MAE["MAE: error promedio simple"]
  end
  subgraph decision [Decision Grupo9]
    Test["Ganador en test: grado 2"]
    CV["CV: lineal mas estable"]
    Honest["Decimos ambos con honestidad"]
  end
  R2 --> Test
  RMSE --> Test
  MAE --> Test
  Test --> Honest
  CV --> Honest
```

---

## Guion por bloque (frases para decir)

### Integrante 1 — Problema

- "Nos toco estimar la falta de acceso a salud en las provincias."
- "Usamos pobreza y desercion escolar como variables predictoras."
- "La idea es ver si con esos datos podemos predecir `no_healthcare`."

### Integrante 2 — Datos

- "El Excel tenia 24 filas pero Formosa estaba repetida 3 veces."
- "Sacamos duplicados y nos quedaron 22 provincias."
- "Despues excluimos 4 que tenian datos faltantes: Chubut, Entre Rios, Mendoza y Salta."
- "No inventamos valores faltantes porque no sabiamos como hacerlo bien."

### Integrante 3 — EDA

- "La pobreza y la falta de salud correlacionan fuerte: 0,70."
- "La desercion correlaciona moderado: 0,42."
- "En los graficos se ve que a mas pobreza, en general hay mas falta de acceso a salud."

### Integrante 4 — Modelos

- "Probamos 4 modelos: lineal, polinomio grado 2, 3 y 4."
- "Separamos 80% entrenamiento y 20% prueba, con semilla 42 para repetir."
- "Tambien hicimos validacion cruzada k=5 porque son pocas provincias."

### Integrante 5 — Metricas (IMPORTANTE)

**Parte A — Conceptos (~1 min)**

> "Para comparar modelos usamos tres metricas.
>
> **R²** nos dice que porcentaje de la variacion de la falta de cobertura explica el modelo. Va de menos infinito a 1; mas cerca de 1 es mejor. Cerca de 0 significa que casi no explica nada. Si es negativo, el modelo es peor que predecir siempre el promedio.
>
> **RMSE** y **MAE** miden el error en los mismos puntos porcentuales que nuestra variable Y. En ambos, mas cerca de cero es mejor. RMSE castiga mas los errores grandes; MAE es el error promedio mas directo — por ejemplo, MAE 5,67 significa que nos equivocamos unos 5,7 puntos en promedio."

**Parte B — Resultados (~2 min)**

- "En test, el ganador fue **polinomio grado 2**: R² = 0,46, RMSE = 6,99, MAE = 5,67."
- "Eso quiere decir que explica casi la mitad de la variacion y se equivoca unos 6–7 puntos porcentuales en promedio."
- "El lineal quedo muy atras en test: R² = 0,04, RMSE = 9,32 — casi no explica la variacion."
- "El grado 4 exploto: R² = -228, RMSE = 143 — sobreajuste por demasiada complejidad con solo 18 provincias."
- "La consigna pide comparar metricas y elegir el mejor: en test ese es el grado 2."

### Integrante 6 — Conclusion (LO MAS IMPORTANTE)

Ver seccion **Guion de cierre** abajo.

---

## Guion de cierre — version 30 segundos

> "Concluimos que el **polinomio de grado 2** es el modelo que mejor explica la falta de acceso a salud usando pobreza y desercion. En prueba tuvo R² de 0,46 y los menores errores. El grado 4 sobreajusto y el lineal quedo atras en test. Trabajamos con 18 provincias, asi que los resultados tienen limitaciones, pero la relacion entre pobreza y acceso a salud se ve clara."

---

## Guion de cierre — version 2 minutos

> "Para cerrar: elegimos el **polinomio grado 2** porque en el conjunto de prueba fue el que mejor metricas tuvo. Eso es lo que pedia la consigna: comparar modelos y justificar con R², RMSE y MAE.
>
> En numeros: R² = 0,46, RMSE = 6,99 y MAE = 5,67. El lineal casi no explicaba nada en test. El grado 4 fue un desastre — demasiada complejidad para tan pocos datos.
>
> Si nos preguntan por la validacion cruzada, somos honestos: ahi el lineal fue mas estable. Pero con 18 provincias cualquier particion puede cambiar el resultado. Lo que nos convence de no ir al grado 4 es que muestra claramente que mas complejidad no ayuda.
>
> En cuanto al sentido social: donde hay mas pobreza, suele haber mas falta de acceso a salud. La desercion tambien acompana, pero menos. Eso responde a lo que nos asigno el Grupo 9."

---

## Protocolo de ensayo (como practicar)

Tres rondas, ~45–60 min en una reunion del grupo (ideal antes del lunes 22/6).

### Ronda 1 — Individual (10 min cada uno, en casa o antes de juntarse)

- Cada integrante lee su bloque del guion en voz alta y **cronometra**.
- **Integrante 5:** practica Parte A (conceptos) + Parte B (resultados). Objetivo: **3 min** sin leer palabra por palabra.
- **Integrante 6:** practica cierre de 30 s y de 2 min.
- **Todos:** repasar la mini-tabla de metricas y poder explicar R², RMSE y MAE con sus propias palabras.

### Ronda 2 — Ensayo completo cronometrado (1 pasada, ~14 min)

- Orden integrante 1 → 6, **sin interrupciones**.
- Un companero anota: tiempos, palabras mal dichas, trabas.
- Tener abierto: `tabla_metricas.csv`, `graficos/mejor_modelo.png`, `graficos/eda_graficos.png`.

### Ronda 3 — Simulacro del profe (15–20 min)

- Un integrante hace de "profe" y dispara preguntas de la FAQ (abajo).
- Preguntas obligatorias:
  - "¿Que es R² y por que 0,46 es bueno o malo?"
  - "¿RMSE y MAE en que unidades estan?"
  - "¿Que pasa si R² es negativo?"
  - "¿Por que grado 2 y no lineal si CV favorece al lineal?"
- **Regla:** responder en **2–3 oraciones**, mirando al profe, no al papel.

### Criterio de "listos"

- [ ] Los 6 explican R², RMSE y MAE con sus propias palabras.
- [ ] Integrante 5 enlaza **concepto → numero → decision** (grado 2).
- [ ] Ensayo completo entra en **12–15 min**.
- [ ] Nadie lee el informe; solo esta guia y la tabla.

---

## FAQ — si el profe pregunta...

### "¿Por que grado 2 y no el lineal?"

"Porque en **test** el grado 2 tuvo mejor R² y menor error. La consigna pide elegir el mejor modelo segun metricas, y en prueba ese fue el grado 2. El lineal rindio mejor en CV, pero en la comparacion directa en test quedo segundo."

### "¿Que es R²?"

"Es el **coeficiente de determinacion**: mide que proporcion de la variacion de la variable que queremos predecir (`no_healthcare`) logra explicar el modelo.

**Rango:** teorico de menos infinito a 1. En la practica un modelo razonable suele estar entre 0 y 1, pero **puede ser negativo** si es peor que predecir siempre el promedio.

**Interpretacion:**
- Cerca de **1** → explica casi toda la variacion (muy bueno).
- Cerca de **0** → explica poco.
- **Negativo** → peor que la media (nuestro grado 4).

**Nuestro caso:** R² = 0,46 en el grado 2 significa que explica ~46% de la variacion de falta de acceso a salud en prueba. No es perfecto, pero es el mejor de los cuatro modelos que probamos."

**Error tipico a evitar:** decir que R² "siempre va de 0 a 1" sin mencionar que puede ser negativo.

### "¿Que son RMSE y MAE?"

"Son dos formas de medir el **error de prediccion**. Ambas estan en **puntos porcentuales**, igual que `no_healthcare`.

**RMSE** (raiz del error cuadratico medio): promedia el error pero **penaliza mas** los errores grandes. Rango ≥ 0; **0 es perfecto**. Nuestro grado 2: **6,99** → nos equivocamos ~7 puntos en promedio (con penalizacion por errores grandes).

**MAE** (error absoluto medio): promedio del error sin elevar al cuadrado; mas facil de interpretar. Rango ≥ 0; **0 es perfecto**. Nuestro grado 2: **5,67** → en promedio nos equivocamos ~5,7 puntos.

**Regla:** en ambos, **mas chico es mejor**. Si RMSE es mucho mayor que MAE, hay errores muy grandes en algunas provincias."

**Error tipico a evitar:** decir "son porcentajes del error" sin aclarar que son **puntos de la variable Y**, no porcentajes relativos del error.

### "¿Que es R² = 0,46 — es bueno o malo?"

"No es perfecto — un 1 seria explicar todo. Pero con solo 18 provincias y dos variables, 0,46 es **razonable** y fue el **mejor** de los modelos que probamos. El lineal tuvo 0,04; el grado 4 fue negativo. Lo defendemos como el mejor balance en test, no como un modelo perfecto."

### "¿Que pasa si R² es negativo?"

"Significa que el modelo predice **peor** que si siempre dijeras el promedio de `no_healthcare` (~51%). Pasó con el grado 4: demasiados parametros para tan pocos datos. Es una senal clara de sobreajuste."

### "¿Por que excluyeron provincias?"

"Porque les faltaban datos en pobreza, desercion o falta de salud. No queriamos inventar numeros."

### "¿Que son los residuos?"

"Es la diferencia entre el valor real y lo que predijo el modelo. Si el modelo va bien, los residuos estan dispersos cerca de cero sin un patron raro."

### "¿Por que el grado 4 fue tan malo?"

"Porque con 18 provincias el modelo tiene demasiados parametros y termina memorizando en vez de generalizar. Eso es sobreajuste."

### "¿Por que hicieron validacion cruzada si ya tenian test?"

"Porque son pocas filas y una sola particion puede enganar. La CV nos da otra mirada, aunque sabemos que con tan pocos datos tampoco es perfecta."

---

## Que tener abierto en la defensa

- `tabla_metricas.csv`
- `graficos/mejor_modelo.png`
- `graficos/eda_graficos.png`
- (opcional) el notebook `grupo9_parcial.ipynb` por si piden ver el codigo

---

## Checklist antes de entrar

- [ ] Los 6 saben explicar R², RMSE y MAE (concepto + que es mejor)
- [ ] Los 6 saben responder "¿por que grado 2 y no lineal?"
- [ ] Integrante 5 domina conceptos + tabla de metricas (Parte A y B)
- [ ] Integrante 6 practico el cierre de 30 s y de 2 min
- [ ] Hicieron las 3 rondas del protocolo de ensayo
- [ ] Ensayo cronometrado (10 min apretado / 14 min comodo)
- [ ] Nadie lee el informe palabra por palabra
