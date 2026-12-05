# Pruebas estadísticas, correlación y regresión

**Estadística y Epidemiología** · 9 preguntas oficiales en 7 de 18 exámenes · previsión 2027: 0.1 preguntas · tendencia: baja

![Preguntas por año, 2009 a 2026](estadistica-04.svg)

Elección de la prueba según el tipo de variable, correlación y regresión. El MIR pregunta qué prueba usar en cada situación.

## Lo que pregunta el MIR

- La ji cuadrado estudia la asociación entre variables cualitativas. <sub>(1×: 2017·122)</sub>
- Para comparar dos grupos con una variable sin distribución normal se usa la U de Mann-Whitney. <sub>(1×: 2017·123)</sub>
- Para comparar una variable cuantitativa entre tres grupos se usa el ANOVA de una vía. <sub>(1×: 2017·124)</sub>
- Los métodos paramétricos exigen que la variable dependiente tenga distribución normal. <sub>(1×: 2009·194)</sub>
- La relación entre dos puntuaciones cuantitativas se estudia con un coeficiente de correlación. <sub>(1×: 2015·186)</sub>
- La correlación de Pearson indica asociación cuando se acerca a -1 o a 1. <sub>(1×: 2014·192)</sub>
- La regresión logística estima la probabilidad de un desenlace binario según varias variables. <sub>(1×: 2012·176)</sub>
- La regresión múltiple establece qué variables independientes influyen en la variable dependiente. <sub>(1×: 2016·194)</sub>

## Esquema

```mermaid
flowchart TD
  A["Tipo de variable resultado"] --> B["Cualitativa"]
  A --> C["Cuantitativa normal"]
  A --> D["Cuantitativa no normal"]
  B --> E["Ji cuadrado"]
  C --> F["Dos grupos: t de Student"]
  C --> G["Tres o más grupos: ANOVA"]
  D --> H["Dos grupos: Mann-Whitney"]
```

## Desarrollo

### Cómo elegir la prueba

- Primero identifica el tipo de variable de resultado y de variable explicativa.
- Después cuenta los grupos y mira si las muestras son independientes o apareadas.
- Por último, comprueba si la variable cuantitativa sigue una distribución normal.
- Los métodos paramétricos exigen normalidad de la variable dependiente.

### Variables cualitativas

- La ji cuadrado estudia la asociación entre dos variables cualitativas.
- Con frecuencias esperadas pequeñas, menores de 5, se usa la prueba exacta de Fisher.
- Con datos cualitativos apareados, como antes y después, se usa la prueba de McNemar.

### Cuantitativa frente a grupos

- Dos grupos independientes con normalidad: t de Student.
- Dos grupos independientes sin normalidad: U de Mann-Whitney.
- Dos medidas apareadas: t de Student para datos apareados o, sin normalidad, Wilcoxon.
- Tres o más grupos con normalidad: ANOVA de una vía.
- Tres o más grupos sin normalidad: Kruskal-Wallis.

### Correlación

- La correlación mide la fuerza de la asociación lineal entre dos variables cuantitativas.
- El coeficiente de Pearson va de −1 a 1. Cerca de −1 o de 1 indica asociación fuerte.
- Un valor cercano a 0 indica ausencia de relación lineal, no ausencia de relación.
- Sin normalidad o con variables ordinales se usa la rho de Spearman.
- Correlación no implica causalidad.

### Regresión

- La regresión lineal predice una variable cuantitativa a partir de otra.
- La regresión múltiple establece qué variables independientes influyen en la dependiente, ajustando por las demás.
- La regresión logística estima la probabilidad de un desenlace binario. Sus coeficientes dan odds ratios.
- La regresión de Cox analiza el tiempo hasta un evento y da hazard ratios.
- El análisis multivariante controla la confusión.

## Novedades que aún no han caído

- TRIPOD+AI actualiza la guía para comunicar modelos de predicción clínica. Se aplica tanto a modelos de regresión como de aprendizaje automático. <sub>([TRIPOD Group 2024 · TRIPOD+AI statement for clinical prediction models](https://www.ncbi.nlm.nih.gov/pmc/articles/PMC11025451/))</sub>

## Tarjetas de repaso

<details><summary>¿Qué prueba estudia la asociación entre dos variables cualitativas?</summary>La ji cuadrado.</details>

<details><summary>Dos grupos independientes con variable cuantitativa no normal: ¿qué prueba?</summary>U de Mann-Whitney.</details>

<details><summary>Variable cuantitativa normal en tres grupos: ¿qué prueba?</summary>ANOVA de una vía.</details>

<details><summary>¿Qué técnica estima la probabilidad de un desenlace binario según varias variables?</summary>La regresión logística.</details>

<details><summary>Un coeficiente de Pearson de −0,9: ¿qué indica?</summary>Asociación lineal inversa fuerte.</details>

<details><summary>¿Qué guía de 2024 regula cómo publicar modelos de predicción con aprendizaje automático?</summary>TRIPOD+AI.</details>


---
_Elaborado por Claude Opus 5.5 medio. Hechos extraídos de las respuestas oficiales del MIR; cita = año·número de pregunta. Las novedades citan su guía._
