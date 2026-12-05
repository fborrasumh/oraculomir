# Análisis de supervivencia

**Estadística y Epidemiología** · 5 preguntas oficiales en 4 de 18 exámenes · previsión 2027: 0.1 preguntas · tendencia: baja

![Preguntas por año, 2009 a 2026](estadistica-05.svg)

Kaplan-Meier, mediana de supervivencia, log-rank y hazard ratio. El MIR pregunta qué significa la mediana de supervivencia.

## Lo que pregunta el MIR

- El estimador de Kaplan-Meier es un método de análisis de supervivencia. <sub>(2×: 2012·174, 2018·214)</sub>
- Una mediana de supervivencia de 6 años significa que la mitad de los pacientes vive más de 6 años. <sub>(1×: 2011·173)</sub>
- En las curvas de Kaplan-Meier se lee la ganancia en mediana de tiempo hasta la progresión entre grupos. <sub>(1×: 2014·33)</sub>
- Según el examen, el promedio de tiempo hasta la progresión es el mejor estimador del efecto y la diferencia debe indicarse. <sub>(1×: 2014·34)</sub>
  - _Nota: Respuesta oficial discutible: en supervivencia suele usarse la mediana y el hazard ratio._

## Desarrollo

### Datos de supervivencia

- El análisis de supervivencia estudia el tiempo hasta un evento, como la muerte o la progresión.
- Su rasgo propio son las censuras: sujetos sin evento al final del seguimiento o perdidos.
- Las censuras aportan información hasta el momento en que salen del estudio.
- Se asume que la censura no se relaciona con el pronóstico.

### Kaplan-Meier

- El estimador de Kaplan-Meier calcula la probabilidad de supervivencia acumulada.
- Recalcula la probabilidad en cada momento en que ocurre un evento.
- La curva baja en escalones.
- Los extremos derechos de la curva son poco fiables porque quedan pocos sujetos en riesgo.

### Mediana de supervivencia

- La mediana de supervivencia es el tiempo en que la curva cruza el 50 %.
- Una mediana de 6 años significa que la mitad de los pacientes vive más de 6 años.
- No significa que el paciente medio viva 6 años.
- En las curvas se lee la ganancia en mediana de tiempo hasta la progresión entre grupos.
- Si la curva no baja del 50 %, la mediana no se alcanza.

### Comparar curvas

- La prueba de log-rank compara dos o más curvas de supervivencia.
- La regresión de Cox estima el hazard ratio ajustando por varias variables.
- Un HR de 0,7 indica un riesgo instantáneo de evento un 30 % menor.
- Cox asume riesgos proporcionales: el HR se mantiene constante en el tiempo.
- Si las curvas se cruzan, ese supuesto falla.

### Trampa del examen

- Una pregunta dio como correcto que el promedio de tiempo hasta la progresión es el mejor estimador del efecto.
- La misma respuesta exige indicar la diferencia entre grupos.
- En la práctica, la mediana es la medida resumen más habitual en las curvas de Kaplan-Meier.

## Novedades que aún no han caído

- Un artículo de 2024 propone el tiempo medio de supervivencia restringido cuando falla el supuesto de riesgos proporcionales. Recomienda preespecificarlo en el protocolo. <sub>([British Journal of Cancer 2024 · Averbuch et al., RMST en enfermedad oligometastásica (artículo, no guía)](https://www.nature.com/articles/s41416-024-02700-z.pdf))</sub>

## Tarjetas de repaso

<details><summary>Mediana de supervivencia de 6 años: ¿qué significa?</summary>La mitad de los pacientes vive más de 6 años.</details>

<details><summary>Nombre un método de análisis de supervivencia.</summary>El estimador de Kaplan-Meier.</details>

<details><summary>¿Qué prueba compara dos curvas de supervivencia?</summary>Log-rank.</details>

<details><summary>¿Qué supuesto exige la regresión de Cox?</summary>Riesgos proporcionales: HR constante en el tiempo.</details>

<details><summary>¿Qué es una censura?</summary>Un sujeto sin evento al final del seguimiento o perdido antes.</details>

<details><summary>¿Qué medida se propone si falla el supuesto de riesgos proporcionales?</summary>El tiempo medio de supervivencia restringido (RMST).</details>


---
_Elaborado por Claude Opus 5.5 medio. Hechos extraídos de las respuestas oficiales del MIR; cita = año·número de pregunta. Las novedades citan su guía._
