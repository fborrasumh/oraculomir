# Estudios de casos y controles

**Estadística y Epidemiología** · 18 preguntas oficiales en 10 de 18 exámenes · previsión 2027: 0.2 preguntas · tendencia: baja

![Preguntas por año, 2009 a 2026](estadistica-11.svg)

Diseño, ventajas, casos y controles anidado e indicaciones. El MIR pregunta cuándo elegirlo: enfermedades raras, latencia larga y reacciones adversas raras.

## Lo que pregunta el MIR

- Los casos y controles parten de enfermos y no enfermos y comparan la exposición previa. <sub>(4×: 2009·199, 2012·180, 2014·201, 2015·183)</sub>
- Son de elección para enfermedades raras, latencia larga y agregaciones de casos. <sub>(3×: 2011·182, 2012·183, 2012·184)</sub>
- Son de elección para estudiar una reacción adversa rara asociada a un fármaco frecuente. <sub>(2×: 2017·120, 2017·133)</sub>
- En el caso y control anidado, los controles se muestrean de la cohorte que origina los casos. <sub>(4×: 2013·184, 2014·199, 2017·132, 2019·120)</sub>
- El anidado permite estudiar una prueba cara en solo una parte de la cohorte. <sub>(1×: 2011·180)</sub>
- Permiten estudiar varios factores etiológicos a la vez para una enfermedad. <sub>(2×: 2009·212, 2018·224)</sub>
- En el diseño apareado se puede seleccionar más de un control por caso. <sub>(1×: 2009·213)</sub>
- Una OR mayor de 1 con IC que no incluye el 1 indica asociación positiva. <sub>(1×: 2014·201)</sub>

## Esquema

```mermaid
flowchart TD
  A["Elección del diseño observacional"] --> B["Enfermedad rara o latencia larga"]
  A --> C["Exposición rara"]
  B --> D["Casos y controles"]
  C --> E["Cohortes"]
  D --> F["Prueba cara en una cohorte: anidado"]
```

## Desarrollo

### Diseño

- Los casos y controles parten de enfermos y no enfermos.
- Después comparan la exposición previa en ambos grupos.
- Los controles deben proceder de la misma población que originó los casos.
- La medida de asociación es la OR.
- Una OR mayor de 1 con IC que no incluye el 1 indica asociación positiva.

### Indicaciones

- Es de elección en enfermedades raras.
- También en enfermedades de latencia larga y en agregaciones de casos o brotes.
- Es de elección para una reacción adversa rara de un fármaco frecuente.
- Permite estudiar varios factores etiológicos a la vez para una enfermedad.

### Caso y control anidado

- Los casos y los controles se muestrean de una cohorte ya definida.
- Los controles se eligen entre los miembros sin enfermedad cuando aparece cada caso.
- Permite estudiar una prueba cara en solo una parte de la cohorte.
- La exposición se suele medir antes del desenlace, lo que reduce el sesgo de memoria.

### Emparejamiento

- El emparejamiento iguala casos y controles en posibles confusores, como la edad.
- En el diseño apareado se puede seleccionar más de un control por caso.
- Hasta 4 controles por caso mejoran la potencia. Más controles aportan poco.
- No se puede estudiar el efecto de una variable usada para emparejar.

### Limitaciones

- No permite calcular incidencia ni RR.
- Es sensible al sesgo de memoria y al de selección de controles.
- No es adecuado para exposiciones raras.

## Tarjetas de repaso

<details><summary>¿De qué parten los casos y controles?</summary>De enfermos y no enfermos, y comparan la exposición previa.</details>

<details><summary>Reacción adversa rara de un fármaco frecuente: ¿qué diseño?</summary>Casos y controles.</details>

<details><summary>¿De dónde salen los controles en un caso y control anidado?</summary>De la cohorte que origina los casos.</details>

<details><summary>¿Se puede elegir más de un control por caso?</summary>Sí, en el diseño apareado.</details>

<details><summary>OR de 2,5 con IC de 1,4 a 4,1: ¿qué indica?</summary>Asociación positiva significativa.</details>

<details><summary>¿Qué ventaja tiene el anidado con una prueba cara?</summary>Solo se aplica a una parte de la cohorte.</details>


---
_Elaborado por Claude Opus 5.5 medio. Hechos extraídos de las respuestas oficiales del MIR; cita = año·número de pregunta. Las novedades citan su guía._
