# Mycelium


### Por qué existe este proyecto

Trabajo en ciberseguridad, pero mi curiosidad no se queda ahí. Leo libros, papers y artículos de temas muy distintos, y casi siempre las mejores ideas aparecen cuando un concepto de un campo ilumina otro.

Mycelium es mi sistema para capturar lo que leo y aprendo de forma que esas conexiones **emerjan solas** en lugar de forzarlas. Este repositorio documenta la estructura, método y notas.


### Temas principales

El vault arranca con diez dominios. No es una lista cerrada: crece según lo que lea. Lo que no encaje en ninguno va a `otro`.

| Dominio | Qué pretendo explorar |
|---|---|
| `ciberseguridad` | Técnicas de ataque y defensa, modelos de amenaza, análisis técnico |
| `neurociencia` | Cerebro, cognición, percepción, Sistema Nervioso |
| `psicologia` | Conducta, sesgos cognitivos, aprendizaje |
| `sexologia` | Sexualidad humana, deseo, apego y relaciones, salud sexual |
| `filosofia` | Epistemología, filosofía de la mente y de la ciencia |
| `historia` | Procesos, causas y contingencia |
| `ciencia` | Método científico, pseudociencia, divulgación general |
| `fisica` | Termodinámica, información, sistemas complejos |
| `mecanica-cuantica` | Superposición, medición, entrelazamiento, computación cuántica |
| `astronomia` | Cosmología, escalas, observación indirecta |
| `biologia` | Evolución, ecología, sistema inmune |
| `quimica` | Reacciones, equilibrio, catálisis |


### Principios de diseño

1. **Organizar por tipo de nota, no por disciplina.** Un libro de historia y uno de criptografía entran por la misma puerta. La disciplina es solo una propiedad.
2. **Una idea por nota.** Notas atómicas, con título descriptivo (a menudo una pregunta completa).
3. **Separar lo ajeno de lo propio.** Cada nota distingue "lo que dice la fuente" de "lo que pienso yo".
4. **Las conexiones no se fuerzan.** Una nota puede nacer sin enlaces. Se conecta cuando puedo explicar *por qué* se relaciona con otra.
5. **Cada enlace explica su relación.** Patrón: `[[Nota]] + relación + porque…`. Un enlace sin explicación es ruido.
6. **Texto plano y consistente.** Markdown con propiedades uniformes, para que sea legible hoy y procesable mañana.


### Estructura del vault

```
Mycelium/
├── 00 Inbox/          capturas rápidas sin procesar
├── 10 Notes/          notas atómicas (pregunta, concepto, idea, puente)
├── 20 Sources/        una nota por libro, paper, artículo, charla o repo
├── 30 Maps/           índices por tema (se crean cuando un tema madura)
├── 90 Attachments/    imágenes, PDFs, scripts largos
└── 99 Templates/      plantillas de Templater
```


### Tipos de nota

| Tipo | Qué es | Título |
|---|---|---|
| `pregunta` | Una pregunta que me hago y su respuesta | La pregunta completa |
| `concepto` | Una idea definida, no mía | El nombre del concepto |
| `idea` | Algo propio: hipótesis, opinión, intuición | La idea en una frase |
| `fuente` | Libro, paper, artículo, charla, repo | Título - Autor |
| `puente` | Patrón que se repite en dos o más campos | El patrón abstracto |


### Madurez de las notas

- **semilla**: recién escrita, sin enlaces. Es un estado válido.
- **creciendo**: revisada o con algún enlace explicado.
- **madura**: conectada, pulida y confiable.


### Cómo se conecta una idea

Pregunto sobre la nota recién escrita:

- ¿De qué es un caso particular?
- ¿Qué la explica o la causa?
- ¿Qué la contradice o la matiza?
- ¿Dónde ocurre lo mismo con otro nombre?

Si no puedo completar el "porque", no enlazo todavía.


### Herramientas

Obsidian · Templater · Dataview · Smart Connections (sugerencia de conexiones por similitud semántica)


### Potencial de integración con IA

Esta sección es **exploratoria**: aún no he decidido qué enfoque usar ni hay nada implementado. El diseño del vault busca dejar abiertas varias puertas:

- **Búsqueda semántica y RAG.** Un asistente que recupere mis notas relevantes y responda citando de dónde sale cada idea. La separación "fuente vs. mi opinión" y las propiedades uniformes ayudan a que la procedencia no se pierda.
- **Descubrimiento de analogías.** Usar similitud semántica para proponer conexiones entre notas de dominios distintos que yo no vi, y que yo valido o descarto.
- **Grafo de conocimiento.** Los enlaces con relación explícita (`es un caso de`, `contradice`, `explica`…) pueden convertirse en tripletas para un grafo consultable.

