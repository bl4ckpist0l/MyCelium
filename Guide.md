# Guía de uso del vault

## Tipos de nota (propiedad `tipo`)
- pregunta: una pregunta que me hago y su respuesta. Título = la pregunta completa.
- concepto: una idea definida, no mía. Título = el nombre del concepto.
- idea: algo mío (hipótesis, opinión, intuición). Título = la idea en una frase.
- fuente: libro, paper, artículo, charla, repositorio. Vive en 20 Sources.
- puente: patrón que se repite en dos o más campos. Opcional, aparece con el tiempo.

## Estado de madurez (propiedad `estado`)
- semilla: recién escrita, sin enlaces. Es un estado válido, no un fallo.
- creciendo: la he revisado o ya tiene algún enlace con su "porque".
- madura: conectada, pulida y confiable.

## Propiedades de fuente
- formato: book, paper, article, web, talk, podcast, video, docs, repo
- estado-lectura: pendiente, leyendo, terminado, abandonado
- autor: nombre(s) tal como aparecen
- año: año de publicación
- url: enlace original (para web, papers y repos)
- accedido: fecha en que lo leí (importante en web, porque cambia)

## Propiedad `dominio` (lista, puede tener varios)
Usar siempre el mismo nombre para el mismo campo. Lista actual:
ciberseguridad, neurociencia, pseudociencia, historia, psicologia,
programacion, matematicas, filosofia, economia, otro
Agregar un dominio nuevo solo si ya tengo 3 o más notas que lo necesitan.

## Encabezados por tipo
Pregunta:
- Respuesta (en mis palabras): lo que entendí, sin copiar.
- Lo que dice el autor: la postura de la fuente.
- Lo que pienso yo: acuerdo, duda o crítica propia.
- Referencias: páginas, secciones, minutos.
- Conexiones: enlaces con su "porque".

Concepto:
- Definición (en mis palabras)
- Ejemplo
- Fuente
- Conexiones

Idea:
- La idea en una frase
- Por qué lo creo
- Qué la podría refutar
- De dónde surgió
- Conexiones

Fuente:
- Por qué quiero leerlo
- Resumen en 3 líneas (al terminar)
- Notas derivadas (lista automática con Dataview)

## Cómo escribir una conexión
Patrón: [[Nota]] + relación + porque...
Relaciones útiles: es un caso de, es análogo a, contrasta con, depende de,
explica, contradice, matiza, es causa de, es ejemplo de.
Si no puedo escribir el "porque", no enlazo todavía.

## Tags
Pocos. Solo para cosas transversales que las propiedades no cubren:
- #revisar: algo que dudo o debo verificar
- #tecnico: contiene código, comandos o configuración
- #pendiente: falta completar la nota
No usar tags para tema o dominio (para eso está `dominio`).

## Contenido técnico
- Código corto: bloque con lenguaje indicado, y una línea que diga qué hace.
- Archivos largos: a 90 Attachments, enlazados desde la nota.
- Imágenes: a 90 Attachments, con nombre descriptivo (ej. xss-reflejado-diagrama.png).
- Comandos con riesgo: aclarar en qué entorno se probaron.

## Nombres de archivo
- Notas: el título completo y legible, sin fecha ni prefijos.
- Fuentes: Título - Autor (ej. Thinking Fast and Slow - Kahneman).

## Revisión mensual
Filtrar notas con estado: semilla y preguntarme si alguna se relaciona
con otra que ya tengo.