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

---
_Elaborado por Claude Opus 5.5 medio. Hechos extraídos de las respuestas oficiales del MIR; cita = año·número de pregunta. Las novedades citan su guía._
