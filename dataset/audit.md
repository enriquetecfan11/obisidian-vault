# Auditoría de `linkedin_dataset.jsonl`

Auditoría de solo lectura del dataset de publicaciones de LinkedIn de Enrique Rodriguez Vela (Kike). No se ha modificado el dataset ni se ha generado ningún dataset limpio: todos los hallazgos son señalamientos.

- Archivo auditado: `/workspace/linkedin_dataset.jsonl` (copia idéntica de `dataset/linkedin_dataset.jsonl` del vault).
- Líneas: 249. Claves exactas y en orden (`id, date, text, url, likes, comments, reposts`): sí.
- SHA-256 antes de la auditoría: `129cad3203bb3de4ddeedb7183a782009726f5fa9e8e4b1dedbc306171f42193`
- SHA-256 después de la auditoría: `129cad3203bb3de4ddeedb7183a782009726f5fa9e8e4b1dedbc306171f42193`
- Coincide con el SHA esperado (`129cad3203bb3de4ddeedb7183a782009726f5fa9e8e4b1dedbc306171f42193`): sí.
- Script reproducible: `/workspace/linkedin_audit/audit.py`.

## 1. Resumen ejecutivo

| Categoría | Publicaciones afectadas | Detalle |
|---|---|---|
| Duplicados exactos (normalizados) | 0 | 0 grupo(s) |
| Duplicados salvo la marca «(edited)» | 2 | 1 grupo(s) |
| Casi duplicados (umbral ≥ 0,85) | 4 | 2 par(es) |
| Textos truncados | 1 | finales en «ver más», cortes a mitad de palabra o de hashtag |
| Contenido ajeno | 1 | texto que no es de Kike dentro del campo `text` |
| Ruido de extracción (cualquier tipo) | 120 | incluye marcas «(edited)», espacios finales y saltos múltiples |
| — de ellas, solo espacios finales o saltos múltiples | 97 | ruido menor de formato |
| — con algún otro tipo de ruido | 23 | «(edited)», caracteres invisibles, texto pegado, \r\n, enlace perdido |
| Publicaciones poco útiles | 47 | cortas, sin sustancia o felicitaciones |
| Comentarios breves sobre publicación incrustada | 14 | de 35 publicaciones con contenido incrustado |

Recomendación por publicación (cada publicación cuenta una sola vez):

| Recomendación | Publicaciones |
|---|---|
| mantener | 194 |
| revisar | 55 |
| excluir | 0 |
| **Total** | **249** |

Casos en la tabla de revisión manual: 55.

## 2. Metodología

- **Integridad**: SHA-256 del archivo antes y después; comprobación de número de líneas y de claves. Textos que coinciden literalmente con una tarjeta de `linkedin_posts_raw.json`: 249 de 249. La tarjeta bruta correspondiente se usa para saber si la publicación tenía contenido incrustado (`quoted_text`) y su fecha relativa (`date_text`).
- **Duplicados exactos**: se agrupan los textos tras pasar a minúsculas y colapsar cualquier secuencia de espacios o saltos de línea en un solo espacio. Como comprobación adicional se repite la agrupación ignorando la marca «(edited)».
- **Casi duplicados**: se comparan todos los pares (30876) con dos medidas sobre el texto normalizado: `difflib.SequenceMatcher(autojunk=True).ratio()` y el índice de Jaccard sobre shingles de 3 palabras. Un par es casi duplicado si alguna de las dos medidas es ≥ 0,85. Además se listan como «relacionados» (informativo, no cuentan como duplicados) los pares con difflib ≥ 0,60 o Jaccard ≥ 0,50.
- **Truncados**: búsqueda de finales «…ver más», «...more», «… más», «ver más»/«see more»; último hashtag que es prefijo de otro hashtag usado en el dataset, aparece una sola vez y al que le faltan como mucho 2 caracteres; diferencias frente a la tarjeta bruta. Los finales sin puntuación se cuentan aparte como dato informativo, porque en LinkedIn es habitual terminar en hashtag, emoji o llamada a la acción.
- **Contenido ajeno**: artefactos «ha compartido»/«reposted», anuncios de empleo (`#hiring`, «busca personal»), y cruce con las tarjetas brutas para detectar publicaciones con contenido incrustado y textos que aparecen como `quoted_text` de otra tarjeta.
- **Ruido de extracción**: patrones de cadenas de la interfaz de LinkedIn (Seguir, Ver traducción, barra de acciones, seguidores, «• 1 sem», Editado, texto alternativo), marca «(edited)», caracteres invisibles o de control, codificación rota, espacios al final de línea, saltos de línea múltiples, líneas con solo un símbolo, texto pegado tras los hashtags finales, líneas repetidas dentro de un post y parámetros de seguimiento en URL. Las coincidencias de palabras como «seguir», «comentar» o «enviar» dentro de frases normales no se cuentan como ruido.
- **Poco útiles**: texto de menos de 100 caracteres; texto formado solo por hashtags, enlaces o emojis (sin ninguna palabra al quitarlos); una línea sin sustancia (menos de 15 palabras tras quitar hashtags, enlaces y emojis); felicitaciones genéricas («felicidades», «enhorabuena», «congrats»).
- **Longitudes**: caracteres = `len(text)` (incluye emojis, saltos de línea y hashtags); palabras = fragmentos separados por espacios. Percentiles por interpolación lineal.
- **Tokens**: tiktoken 0.14.0, codificación cl100k_base, sobre el campo text.
- **Idioma**: heurística propia por palabras funcionales españolas e inglesas sobre el texto sin hashtags, enlaces ni emojis; «bilingüe» si hay al menos 3 palabras funcionales inglesas y suponen ≥ 25 % del total; «indeterminado» si no aparece ninguna. Se incluye `langdetect` solo como referencia, porque falla en textos cortos con nombres técnicos.
- **Recomendación**: «excluir» solo para copias posteriores de un duplicado exacto (se conserva la aparición más reciente); «revisar» si la publicación aparece en algún caso de revisión manual; «mantener» en el resto.

## 3. Estadísticas

### 3.1 Longitud en caracteres y palabras

| Medida | Caracteres | Palabras |
|---|---|---|
| Mínimo | 16 | 3 |
| p10 | 90,0 | 12,0 |
| p25 | 200,0 | 29,0 |
| Mediana | 542 | 84 |
| Media | 641,3 | 101,5 |
| p75 | 963,0 | 153,0 |
| p90 | 1.339,0 | 219,2 |
| Máximo | 2.879 | 426 |

- Publicaciones con menos de 100 caracteres: 33.
- Publicaciones con más de 2000 caracteres: 1.

Histograma de longitud en caracteres:

| Rango (caracteres) | Publicaciones | % | Gráfico |
|---|---|---|---|
| 0–99 | 33 | 13,3 % | █████████████████████████████████ |
| 100–199 | 29 | 11,6 % | █████████████████████████████ |
| 200–299 | 21 | 8,4 % | █████████████████████ |
| 300–499 | 32 | 12,9 % | ████████████████████████████████ |
| 500–749 | 40 | 16,1 % | ████████████████████████████████████████ |
| 750–999 | 36 | 14,5 % | ████████████████████████████████████ |
| 1000–1249 | 27 | 10,8 % | ███████████████████████████ |
| 1250–1499 | 16 | 6,4 % | ████████████████ |
| 1500–1999 | 14 | 5,6 % | ██████████████ |
| 2000–2999 | 1 | 0,4 % | █ |

### 3.2 Tokens

Método: tiktoken 0.14.0, codificación cl100k_base, sobre el campo text.

| Medida | Tokens |
|---|---|
| Total | 45.165 |
| Media | 181,4 |
| Mediana | 152 |
| p90 | 380,0 |
| Máximo | 717 |
| Mínimo | 5 |

### 3.3 Distribución por año

| Año (fecha decodificada del URN) | Publicaciones |
|---|---|
| 2022 | 5 |
| 2023 | 9 |
| 2024 | 5 |
| 2025 | 94 |
| 2026 | 68 |
| Sin fecha (`null`) | 68 |

Fecha relativa que mostraba LinkedIn para las publicaciones sin fecha:

| Fecha relativa | Publicaciones |
|---|---|
| 4 años | 38 |
| 3 años | 19 |
| 2 años | 10 |
| 1 año | 1 |

### 3.4 Cobertura de campos

| Campo | Con valor | `null` |
|---|---|---|
| `id` | 181 | 68 |
| `date` | 181 | 68 |
| `text` | 249 | 0 |
| `url` | 181 | 68 |
| `likes` | 249 | 0 |
| `comments` | 249 | 0 |
| `reposts` | 249 | 0 |

Métricas con valor 0 (puede ser un 0 real o un contador oculto):

| Métrica | Publicaciones con 0 |
|---|---|
| `likes` | 20 |
| `comments` | 201 |
| `reposts` | 184 |

### 3.5 Idioma

| Idioma (heurística) | Publicaciones |
|---|---|
| español | 244 |
| indeterminado (texto muy corto) | 4 |
| bilingüe es/en | 1 |

- Líneas clasificadas como bilingüe es/en: 21.

Referencia `langdetect` (poco fiable en textos cortos): es: 229, en: 13, fr: 4, it: 2, ro: 1.

## 4. Hallazgos por categoría

### 4.1 Duplicados

- Idénticos salvo la marca «(edited)»: líneas 199, 200.

- No hay duplicados exactos tras normalizar espacios y mayúsculas.

Casi duplicados (umbral ≥ 0,85):

| Línea A | Línea B | difflib | Jaccard 3-palabras |
|---|---|---|---|
| 199 | 200 | 0,984 | 0,977 |
| 194 | 197 | 0,930 | 0,828 |

Pares relacionados por debajo del umbral (informativo; suelen ser publicaciones distintas sobre el mismo tema o versiones reescritas):

| Línea A | Línea B | difflib | Jaccard 3-palabras | Extracto A | Extracto B |
|---|---|---|---|---|---|
| 218 | 232 | 0,809 | 0,067 | 🌐 Curso Google Earth Engine ⏎  ⏎ https://lnkd.in/d93dSkbp ⏎… | 🌍 Curso de Google Earth Engine ⏎  ⏎  ⏎ Mas información ⬇  ⏎… |
| 227 | 230 | 0,761 | 0,091 | 👨🏼‍🔬 Curso de Data Science ⏎  ⏎ https://lnkd.in/eCVP3S79 ⏎ … | Cursos online de Data Science ⬇ ⏎  ⏎ https://lnkd.in/e79usZ… |
| 224 | 229 | 0,756 | 0,083 | 🌍 Curso online de especialista en arcgis pro ⏎  ⏎ ➡ https:/… | Curso de especialista en QGis ⬇ ⏎  ⏎ https://lnkd.in/e3GRNe… |
| 186 | 207 | 0,750 | 0,000 | #Google y la #InteligenciaArtificial | El futuro, la #inteligenciaartifical |
| 222 | 229 | 0,708 | 0,250 | Curso de especialista en ArcGis ⏎  ⏎ ▶ https://cutt.ly/fFY9… | Curso de especialista en QGis ⬇ ⏎  ⏎ https://lnkd.in/e3GRNe… |
| 222 | 224 | 0,703 | 0,182 | Curso de especialista en ArcGis ⏎  ⏎ ▶ https://cutt.ly/fFY9… | 🌍 Curso online de especialista en arcgis pro ⏎  ⏎ ➡ https:/… |
| 181 | 182 | 0,698 | 0,439 | 🚀 ¡Hola a todos! ⏎ Explorando con Python y Streamlit, creé … | 🚀 ¡Hola a todos! ⏎  ⏎ Explorando con Python y Streamlit, he… |
| 186 | 210 | 0,696 | 0,000 | #Google y la #InteligenciaArtificial | WOW ⏎  ⏎  ⏎ #inteligenciaartifical #dalee |
| 207 | 210 | 0,696 | 0,000 | El futuro, la #inteligenciaartifical | WOW ⏎  ⏎  ⏎ #inteligenciaartifical #dalee |
| 216 | 217 | 0,684 | 0,143 | 🌐 Curso Online de Python en QGIS ⏎  ⏎ ➡ https://lnkd.in/eUP… | 🌏 Curso online de desarrollo de plugins con python en qgis … |
| 195 | 197 | 0,671 | 0,105 | 💼📲 Impulsa tu negocio con un chatbot inteligente diseñado p… | 📲💬 Sorprende a tus usuarios con un chatbot inteligente crea… |
| 196 | 197 | 0,643 | 0,061 | 💡📈 Transforma tu empresa con un chatbot inteligente a medid… | 📲💬 Sorprende a tus usuarios con un chatbot inteligente crea… |
| 212 | 217 | 0,631 | 0,000 | 🌐 Calculo de Ruta Optima con PgRouting en QGis ⏎  ⏎ https:/… | 🌏 Curso online de desarrollo de plugins con python en qgis … |
| 217 | 224 | 0,624 | 0,050 | 🌏 Curso online de desarrollo de plugins con python en qgis … | 🌍 Curso online de especialista en arcgis pro ⏎  ⏎ ➡ https:/… |
| 221 | 224 | 0,623 | 0,062 | 👨🏼‍🎓 Curso Online de Argis Pro ⏎  ⏎  ⏎  ⏎ ▶ https://lnkd.in… | 🌍 Curso online de especialista en arcgis pro ⏎  ⏎ ➡ https:/… |
| 224 | 236 | 0,617 | 0,062 | 🌍 Curso online de especialista en arcgis pro ⏎  ⏎ ➡ https:/… | 👨🏼‍💻 Curso Online de GVsig y sextante - Nivel Usuario ⏎  ⏎ … |
| 216 | 239 | 0,613 | 0,000 | 🌐 Curso Online de Python en QGIS ⏎  ⏎ ➡ https://lnkd.in/eUP… | 🗺 Curso online especialista en python con ArcGis Pro 🖥 ⏎  ⏎… |
| 224 | 228 | 0,607 | 0,000 | 🌍 Curso online de especialista en arcgis pro ⏎  ⏎ ➡ https:/… | 🌍Curso Online de Qgis aplicado al Medio Ambiente⬇ ⏎  ⏎  ⏎ h… |
| 224 | 239 | 0,604 | 0,000 | 🌍 Curso online de especialista en arcgis pro ⏎  ⏎ ➡ https:/… | 🗺 Curso online especialista en python con ArcGis Pro 🖥 ⏎  ⏎… |
| 227 | 229 | 0,600 | 0,000 | 👨🏼‍🔬 Curso de Data Science ⏎  ⏎ https://lnkd.in/eCVP3S79 ⏎ … | Curso de especialista en QGis ⬇ ⏎  ⏎ https://lnkd.in/e3GRNe… |

### 4.2 Textos truncados

- Finales en «…ver más», «...more», «… más» o similar: 0.
- Publicaciones con indicios de truncado: 1 (líneas 86).
  - Línea 86: último hashtag «#InteligenciaArtificia» es prefijo de #inteligenciaartificial (posible corte). Final del texto: «c




#Apple #IA #MCP #Automatización #InteligenciaArtificia».
- Diferencias entre el texto del dataset y la tarjeta bruta: 0.

Cómo termina cada texto (informativo):

| Final | Publicaciones |
|---|---|
| termina en línea de hashtags | 183 |
| termina sin puntuación | 20 |
| termina en emoji/símbolo | 18 |
| termina en puntuación | 18 |
| termina en URL | 10 |

Líneas que terminan sin puntuación: 32, 73, 75, 127, 135, 139, 157, 163, 165, 171, 185, 186, 187, 188, 193, 201, 205, 206, 207, 240. Terminar sin puntuación no implica truncado (puede ser un título, una llamada a la acción o una URL).

### 4.3 Contenido ajeno

- Publicaciones cuyo texto contiene artefactos de compartido («ha compartido», «reposted»): 0.
- Textos con formato de anuncio de empleo: 1 (líneas 211).
- Publicaciones con contenido incrustado o citado (`quoted_text` en la tarjeta bruta): 35. El texto incrustado **no** está dentro del campo `text`; el dataset solo guarda el comentario propio de Kike. Líneas: 19, 49, 75, 83, 87, 104, 117, 125, 128, 134, 137, 146, 147, 149, 150, 152, 158, 160, 169, 172, 177, 179, 183, 184, 185, 186, 187, 203, 205, 206, 207, 209, 210, 220, 231.
- Publicaciones del dataset cuyo texto aparece como `quoted_text` de otra tarjeta (es decir, Kike las volvió a compartir o citar más tarde): 10. Líneas: 66, 99, 120, 143, 159, 161, 162, 168, 174, 204. Son publicaciones propias, no contenido ajeno.

### 4.4 Ruido de extracción

Publicaciones con algún ruido: 120. Solo con ruido menor de formato (espacios al final de línea o 3 o más saltos seguidos): 97. Con algún otro tipo de ruido: 23 (líneas 20, 24, 48, 62, 65, 73, 75, 121, 122, 134, 136, 139, 146, 153, 164, 165, 175, 190, 200, 201, 219, 230, 240).

| Tipo de ruido | Publicaciones |
|---|---|
| 3 o más saltos de línea seguidos | 63 |
| espacios al final de línea | 59 |
| marca «(edited)» al final | 16 |
| espacio de ancho cero (U+200B) | 3 |
| saltos de línea \r\n | 2 |
| línea formada solo por espacio de ancho cero (U+200B) | 1 |
| línea con solo 🔗 sin enlace (posible enlace perdido) | 1 |
| texto pegado tras los hashtags finales: «Google DeepMind» | 1 |
| texto intercalado entre los hashtags finales: «TYC GIS Formación» | 1 |
| botón «Seguir» | 0 |
| «Ver traducción» | 0 |
| barra de acciones (Me gusta/Comentar/Compartir/Enviar) | 0 |
| nº de seguidores | 0 |
| fecha relativa de la UI («• 1 sem») | 0 |
| «Editado» de la UI | 0 |
| texto alternativo / «Activar para ver la imagen» | 0 |

- 3 o más saltos de línea seguidos: líneas 13, 31, 34, 42, 43, 45, 46, 50, 51, 52, 55, 56, 58, 62, 64, 65, 82, 86, 87, 90, 91, 96, 97, 98, 99, 101, 103, 104, 105, 106, 109, 110, 114, 118, 119, 120, 123, 128, 129, 130, 133, 135, 136, 138, 139, 140, 144, 152, 154, 157, 161, 166, 192, 210, 218, 219, 221, 228, 232, 237, 238, 242, 247.
- espacio de ancho cero (U+200B): líneas 65, 73, 139.
- espacios al final de línea: líneas 15, 16, 17, 19, 28, 31, 44, 48, 59, 62, 66, 71, 75, 76, 79, 80, 89, 90, 91, 95, 102, 105, 106, 111, 112, 113, 123, 136, 139, 143, 144, 148, 149, 151, 153, 154, 155, 156, 157, 169, 173, 176, 177, 178, 180, 189, 190, 191, 192, 194, 195, 196, 201, 202, 203, 220, 232, 237, 246.
- línea con solo 🔗 sin enlace (posible enlace perdido): líneas 146.
- línea formada solo por espacio de ancho cero (U+200B): líneas 65.
- marca «(edited)» al final: líneas 48, 62, 75, 121, 122, 134, 136, 139, 153, 164, 175, 190, 200, 201, 219, 230.
- saltos de línea \r\n: líneas 20, 24.
- texto intercalado entre los hashtags finales: «TYC GIS Formación»: líneas 240.
- texto pegado tras los hashtags finales: «Google DeepMind»: líneas 165.

Otros caracteres y elementos revisados (informativo, no se consideran ruido por sí solos):

- Publicaciones con cero-width joiner (U+200D, forma parte de emojis compuestos): 10.
- Publicaciones con espacio duro estrecho (U+202F, separador tipográfico): 2.
- Publicaciones con espacios dobles dentro de una línea: 10.
- Publicaciones con URL: 61; con enlaces acortados `lnkd.in`: 55. Son enlaces escritos por el autor, no restos de seguimiento.

Primera línea repetida en varias publicaciones (posibles cabeceras):

- «🚀 ¡Hola a todos!»: 2 veces
- «✨ ¿Estás buscando potenciar tu experiencia con ChatGPT?»: 2 veces

Última línea repetida en varias publicaciones (posibles pies):

- «#Python #DesarrolloWeb #Atardeceres #Streamlit»: 2 veces
- «#Chatbot #Python #ChatGPT»: 2 veces
- «#python #ChatGPT #chatbots»: 2 veces

### 4.5 Publicaciones poco útiles

| Criterio | Publicaciones |
|---|---|
| Texto muy corto (< 100 caracteres) | 33 |
| Solo hashtags, enlaces o emojis | 0 |
| Una línea sin sustancia (< 15 palabras sin hashtags/URL/emojis) | 45 |
| Felicitación genérica | 1 |
| **Total con algún criterio** | **47** |

- Muy cortas: 49, 125, 147, 183, 184, 185, 186, 187, 205, 207, 209, 210, 211, 212, 214, 216, 218, 220, 221, 222, 224, 227, 228, 229, 230, 231, 232, 235, 236, 243, 244, 246, 249.
- Solo hashtags, enlaces o emojis: ninguna.
- Una línea sin sustancia: 49, 147, 179, 183, 184, 185, 186, 187, 205, 207, 209, 210, 211, 212, 214, 216, 217, 218, 219, 220, 221, 222, 223, 224, 225, 227, 228, 229, 230, 231, 232, 233, 235, 236, 237, 238, 239, 242, 243, 244, 245, 246, 247, 248, 249.
- Felicitaciones: 138.

## 5. Casos para revisión manual

| Línea | id | Fecha | Problema | Extracto | Acción sugerida |
|---|---|---|---|---|---|
| 49 | urn:li:share:7440475492052434944 | 2026-03-19 | poco útil: texto muy corto (< 100 caracteres); comentario propio breve sobre una publicación incrustada (el contenido incrustado no está en el dataset) | Así empezó Biavent 🧠✨ ⏎  ⏎ El proyecto personal en el que estoy construyendo algo importante 👇 | revisar: excluir si se busca texto con sustancia; revisar: poco texto propio; decidir si aporta → revisar |
| 86 | urn:li:activity:7376638893615505408 | 2025-09-24 | texto truncado: último hashtag «#InteligenciaArtificia» es prefijo de #inteligenciaartificial (posible corte) | 🚀 Apple da un paso enorme hacia la integración de la IA en todos sus dispositivos. ⏎  ⏎ En las betas de iOS 26.1, iPadO… | revisar en LinkedIn y recuperar el texto completo si procede → revisar |
| 125 | urn:li:share:7321057563611934721 | 2025-04-24 | poco útil: texto muy corto (< 100 caracteres) | Si quieres aprender mas sobre angular 19 aquí mas información por parte de Nundu Desarrollos 👇🏻 | revisar: excluir si se busca texto con sustancia → revisar |
| 138 | urn:li:activity:7310639184489177088 | 2025-03-26 | poco útil: felicitación genérica | 🚀 Cuando una herramienta que usas todos los días consigue algo grande… se celebra. 🎉 ⏎  ⏎  ⏎ ¡n8n acaba de cerrar una r… | revisar: excluir si se busca texto con sustancia → revisar |
| 146 | urn:li:share:7303448553681518592 | 2025-03-06 | ruido de extracción: línea con solo 🔗 sin enlace (posible enlace perdido) | 🧠💻 La IA está cambiando la forma en que desarrollamos software ⏎  ⏎ Desde la generación de código hasta la optimización… | revisar (solo señalar; no se modifica el original) → revisar |
| 147 | urn:li:share:7302616511959998464 | 2025-03-04 | poco útil: texto muy corto (< 100 caracteres); comentario propio breve sobre una publicación incrustada (el contenido incrustado no está en el dataset) | La IA y el desarrollo de software mas informacion ⬇️ | revisar: excluir si se busca texto con sustancia; revisar: poco texto propio; decidir si aporta → revisar |
| 165 | sin id | sin fecha | ruido de extracción: texto pegado tras los hashtags finales: «Google DeepMind» | 🚀 ¿Quieres saber cómo Gemini 2.0 cambiará tu mundo? ⏎  ⏎ Google acaba de lanzar la IA más avanzada de la historia. No e… | revisar (solo señalar; no se modifica el original) → revisar |
| 179 | urn:li:share:7137364558381215744 | 2023-12-04 | poco útil: una línea sin sustancia (< 15 palabras sin hashtags/URL); comentario propio breve sobre una publicación incrustada (el contenido incrustado no está en el dataset) | 🐍 ¿Que es streamlit? ⏎  ⏎ #streamlit #python #datascience #teledetección #SIG #Python #GoogleEarthEngine | revisar: excluir si se busca texto con sustancia; revisar: poco texto propio; decidir si aporta → revisar |
| 183 | urn:li:share:7130595282584539136 | 2023-11-15 | poco útil: texto muy corto (< 100 caracteres); comentario propio breve sobre una publicación incrustada (el contenido incrustado no está en el dataset) | 🚀 Bienvenido Copilot ⏎  ⏎ #AI #Microsoft #Copilot | revisar: excluir si se busca texto con sustancia; revisar: poco texto propio; decidir si aporta → revisar |
| 184 | urn:li:share:7127245939081117696 | 2023-11-06 | poco útil: texto muy corto (< 100 caracteres); comentario propio breve sobre una publicación incrustada (el contenido incrustado no está en el dataset) | Como mola esta web, que recuerdos!! ⏎  ⏎ #windowsxp #web #tecnología | revisar: excluir si se busca texto con sustancia; revisar: poco texto propio; decidir si aporta → revisar |
| 185 | urn:li:ugcPost:7099310407131000832 | 2023-08-21 | poco útil: texto muy corto (< 100 caracteres); comentario propio breve sobre una publicación incrustada (el contenido incrustado no está en el dataset) | Las nuevas categorias de drones | revisar: excluir si se busca texto con sustancia; revisar: poco texto propio; decidir si aporta → revisar |
| 186 | urn:li:share:7104529795622817792 | 2023-09-04 | poco útil: texto muy corto (< 100 caracteres); comentario propio breve sobre una publicación incrustada (el contenido incrustado no está en el dataset) | #Google y la #InteligenciaArtificial | revisar: excluir si se busca texto con sustancia; revisar: poco texto propio; decidir si aporta → revisar |
| 187 | urn:li:share:7104404845058494464 | 2023-09-04 | poco útil: texto muy corto (< 100 caracteres); comentario propio breve sobre una publicación incrustada (el contenido incrustado no está en el dataset) | #Python uno de los lenguajes de programación mas usados en el día | revisar: excluir si se busca texto con sustancia; revisar: poco texto propio; decidir si aporta → revisar |
| 194 | sin id | sin fecha | casi duplicado de la línea 197 (difflib 0,930, Jaccard 0,828) | 📲💬 Sorprende a tus usuarios con un chatbot inteligente creado por ti  ⏎  ⏎ 🤖🐍 ¡Aprende cómo hacerlo con ChatGPT y Pytho… | revisar: conservar una versión o ambas si son publicaciones distintas → revisar |
| 197 | sin id | sin fecha | casi duplicado de la línea 194 (difflib 0,930, Jaccard 0,828) | 📲💬 Sorprende a tus usuarios con un chatbot inteligente creado por ti 🤖🐍 ⏎ ¡Aprende cómo hacerlo con ChatGPT y Python! ⏎… | revisar: conservar una versión o ambas si son publicaciones distintas → revisar |
| 199 | sin id | sin fecha | casi duplicado de la línea 200 (difflib 0,984, Jaccard 0,977); duplicado salvo la marca «(edited)» con línea(s) 200 | ✨ ¿Estás buscando potenciar tu experiencia con ChatGPT? ⏎  ⏎ ✏  Descubre cómo crear las mejores prompts y generar inter… | revisar: conservar una versión o ambas si son publicaciones distintas → revisar |
| 200 | sin id | sin fecha | casi duplicado de la línea 199 (difflib 0,984, Jaccard 0,977); duplicado salvo la marca «(edited)» con línea(s) 199 | ✨ ¿Estás buscando potenciar tu experiencia con ChatGPT? ⏎  ⏎ ✏  Descubre cómo crear las mejores prompts y generar inter… | revisar: conservar una versión o ambas si son publicaciones distintas → revisar |
| 205 | urn:li:share:7023036772246777856 | 2023-01-22 | poco útil: texto muy corto (< 100 caracteres); comentario propio breve sobre una publicación incrustada (el contenido incrustado no está en el dataset) | Esto es el futuro | revisar: excluir si se busca texto con sustancia; revisar: poco texto propio; decidir si aporta → revisar |
| 207 | urn:li:share:6987111149318078464 | 2022-10-15 | poco útil: texto muy corto (< 100 caracteres); comentario propio breve sobre una publicación incrustada (el contenido incrustado no está en el dataset) | El futuro, la #inteligenciaartifical | revisar: excluir si se busca texto con sustancia; revisar: poco texto propio; decidir si aporta → revisar |
| 209 | urn:li:share:6939620806259810304 | 2022-06-06 | poco útil: texto muy corto (< 100 caracteres); comentario propio breve sobre una publicación incrustada (el contenido incrustado no está en el dataset) | ¿Que es #Github? | revisar: excluir si se busca texto con sustancia; revisar: poco texto propio; decidir si aporta → revisar |
| 210 | urn:li:share:6935310095719272450 | 2022-05-25 | poco útil: texto muy corto (< 100 caracteres); comentario propio breve sobre una publicación incrustada (el contenido incrustado no está en el dataset) | WOW ⏎  ⏎  ⏎ #inteligenciaartifical #dalee | revisar: excluir si se busca texto con sustancia; revisar: poco texto propio; decidir si aporta → revisar |
| 211 | sin id | sin fecha | contenido ajeno: texto con formato de anuncio de empleo de otra persona; poco útil: texto muy corto (< 100 caracteres) | Santiago Pardini Hernanz busca personal, #hiring. ¿Conoces a alguien a quien podría interesarle? | revisar si el texto es propio de Kike; revisar: excluir si se busca texto con sustancia → revisar |
| 212 | sin id | sin fecha | poco útil: texto muy corto (< 100 caracteres) | 🌐 Calculo de Ruta Optima con PgRouting en QGis ⏎  ⏎ https://lnkd.in/eJpdz-pz ⏎  ⏎ #pgrouting #qgis | revisar: excluir si se busca texto con sustancia → revisar |
| 214 | sin id | sin fecha | poco útil: texto muy corto (< 100 caracteres) | 🐍 ¿Cómo crear un mapa isócrono con Python? ⏎  ⏎ https://lnkd.in/eD2c3wR4 ⏎  ⏎ #python | revisar: excluir si se busca texto con sustancia → revisar |
| 216 | sin id | sin fecha | poco útil: texto muy corto (< 100 caracteres) | 🌐 Curso Online de Python en QGIS ⏎  ⏎ ➡ https://lnkd.in/eUPE7peM ⏎  ⏎ #python #qgis #programacion #mapas | revisar: excluir si se busca texto con sustancia → revisar |
| 217 | sin id | sin fecha | poco útil: una línea sin sustancia (< 15 palabras sin hashtags/URL) | 🌏 Curso online de desarrollo de plugins con python en qgis ⏎  ⏎ ➡ https://lnkd.in/eEjyDtXY ⏎  ⏎ #python #qgis | revisar: excluir si se busca texto con sustancia → revisar |
| 218 | sin id | sin fecha | poco útil: texto muy corto (< 100 caracteres) | 🌐 Curso Google Earth Engine ⏎  ⏎ https://lnkd.in/d93dSkbp ⏎  ⏎  ⏎ #GoogleEarthEngine #Google | revisar: excluir si se busca texto con sustancia → revisar |
| 219 | sin id | sin fecha | poco útil: una línea sin sustancia (< 15 palabras sin hashtags/URL) | 🗺 Los plugins en Leaflet: “Magnifying glass” ⏎ ➡ https://lnkd.in/eHf_GFgk ⏎  ⏎  ⏎ #webmaping #javascript #html #WebGIS … | revisar: excluir si se busca texto con sustancia → revisar |
| 220 | urn:li:share:6923631575158898689 | 2022-04-23 | poco útil: texto muy corto (< 100 caracteres); comentario propio breve sobre una publicación incrustada (el contenido incrustado no está en el dataset) | 🤖Javascript vs Python  ⏎  ⏎ 🤔¿Con cual te quedas? ⏎  ⏎ ⬇️Te leo en los comentarios ⏎  ⏎ #javascript #python | revisar: excluir si se busca texto con sustancia; revisar: poco texto propio; decidir si aporta → revisar |
| 221 | sin id | sin fecha | poco útil: texto muy corto (< 100 caracteres) | 👨🏼‍🎓 Curso Online de Argis Pro ⏎  ⏎  ⏎  ⏎ ▶ https://lnkd.in/eJUv-w35 ⏎  ⏎ #arcgis #curso #online | revisar: excluir si se busca texto con sustancia → revisar |
| 222 | sin id | sin fecha | poco útil: texto muy corto (< 100 caracteres) | Curso de especialista en ArcGis ⏎  ⏎ ▶ https://cutt.ly/fFY9KqA | revisar: excluir si se busca texto con sustancia → revisar |
| 223 | sin id | sin fecha | poco útil: una línea sin sustancia (< 15 palabras sin hashtags/URL) | 👨🏼‍💻 Curso de Aplicaciones Web GIS con Open Layers y Leaflet ⏎  ⏎ ➡ https://lnkd.in/eNZ7eAXC ⏎  ⏎ #OpenLayers #Leaflet … | revisar: excluir si se busca texto con sustancia → revisar |
| 224 | sin id | sin fecha | poco útil: texto muy corto (< 100 caracteres) | 🌍 Curso online de especialista en arcgis pro ⏎  ⏎ ➡ https://lnkd.in/eCMyunFA | revisar: excluir si se busca texto con sustancia → revisar |
| 225 | sin id | sin fecha | poco útil: una línea sin sustancia (< 15 palabras sin hashtags/URL) | 🌍 Como crear un visor con Open Layers? ⏎  ⏎ ▶ https://lnkd.in/ee5grFti ⏎  ⏎ #cursosgis #openlayers #javascript #nodejs … | revisar: excluir si se busca texto con sustancia → revisar |
| 227 | sin id | sin fecha | poco útil: texto muy corto (< 100 caracteres) | 👨🏼‍🔬 Curso de Data Science ⏎  ⏎ https://lnkd.in/eCVP3S79 ⏎  ⏎ #datascience | revisar: excluir si se busca texto con sustancia → revisar |
| 228 | sin id | sin fecha | poco útil: texto muy corto (< 100 caracteres) | 🌍Curso Online de Qgis aplicado al Medio Ambiente⬇ ⏎  ⏎  ⏎ https://lnkd.in/eYup9CsJ | revisar: excluir si se busca texto con sustancia → revisar |
| 229 | sin id | sin fecha | poco útil: texto muy corto (< 100 caracteres) | Curso de especialista en QGis ⬇ ⏎  ⏎ https://lnkd.in/e3GRNeNw | revisar: excluir si se busca texto con sustancia → revisar |
| 230 | sin id | sin fecha | poco útil: texto muy corto (< 100 caracteres) | Cursos online de Data Science ⬇ ⏎  ⏎ https://lnkd.in/e79usZet ⏎  ⏎ #datascience (edited) | revisar: excluir si se busca texto con sustancia → revisar |
| 231 | urn:li:share:6909097672574443520 | 2022-03-14 | poco útil: texto muy corto (< 100 caracteres); comentario propio breve sobre una publicación incrustada (el contenido incrustado no está en el dataset) | ➡ ¿Que es Goolgle Colab? | revisar: excluir si se busca texto con sustancia; revisar: poco texto propio; decidir si aporta → revisar |
| 232 | sin id | sin fecha | poco útil: texto muy corto (< 100 caracteres) | 🌍 Curso de Google Earth Engine ⏎  ⏎  ⏎ Mas información ⬇  ⏎ https://lnkd.in/d93dSkbp ⏎  ⏎ #google #earthengine | revisar: excluir si se busca texto con sustancia → revisar |
| 233 | sin id | sin fecha | poco útil: una línea sin sustancia (< 15 palabras sin hashtags/URL) | 🌍🗺 Descarga cartografía digital de Europa y del resto de países del mundo. ⏎  ⏎ Enlace: https://lnkd.in/d95R_wS ⏎  ⏎ #S… | revisar: excluir si se busca texto con sustancia → revisar |
| 235 | sin id | sin fecha | poco útil: texto muy corto (< 100 caracteres) | 👨🏼‍💻Curso sobre visualización de datos con Tableau ⏎  ⏎ https://lnkd.in/ejfRAQy7 ⏎  ⏎ #tableau | revisar: excluir si se busca texto con sustancia → revisar |
| 236 | sin id | sin fecha | poco útil: texto muy corto (< 100 caracteres) | 👨🏼‍💻 Curso Online de GVsig y sextante - Nivel Usuario ⏎  ⏎ https://lnkd.in/eXDk3gn9 | revisar: excluir si se busca texto con sustancia → revisar |
| 237 | sin id | sin fecha | poco útil: una línea sin sustancia (< 15 palabras sin hashtags/URL) | 🚜 Curso de Pix4d Mapper pro aplicado a la topografía, ortoimagen y agricultura de precisión  ⏎  ⏎  ⏎ ▶ https://lnkd.in/… | revisar: excluir si se busca texto con sustancia → revisar |
| 238 | sin id | sin fecha | poco útil: una línea sin sustancia (< 15 palabras sin hashtags/URL) | ▶Curso de especialista en teledetección, gis y lidar aplicado al sector forestal con QGis ⏎  ⏎  ⏎ https://lnkd.in/e6DGn… | revisar: excluir si se busca texto con sustancia → revisar |
| 239 | sin id | sin fecha | poco útil: una línea sin sustancia (< 15 palabras sin hashtags/URL) | 🗺 Curso online especialista en python con ArcGis Pro 🖥 ⏎  ⏎ Mas información ⬇ ⏎ https://lnkd.in/e2vqY_NP ⏎  ⏎ #python #… | revisar: excluir si se busca texto con sustancia → revisar |
| 240 | sin id | sin fecha | ruido de extracción: texto intercalado entre los hashtags finales: «TYC GIS Formación» | 🌊 Curso Online de especialista en QGIS aplicado al Medio Marino🐟 ⏎  ⏎ Mas informacion ⬇ ⏎ https://lnkd.in/eyB7BVHA ⏎  ⏎… | revisar (solo señalar; no se modifica el original) → revisar |
| 242 | sin id | sin fecha | poco útil: una línea sin sustancia (< 15 palabras sin hashtags/URL) | 🌐 Taller de creacion de mapas con QGis 🗺 ⏎  ⏎  ⏎ ▶ https://lnkd.in/eH9NSyCa ⏎  ⏎ #qgis #mapas #creaciondemapas | revisar: excluir si se busca texto con sustancia → revisar |
| 243 | sin id | sin fecha | poco útil: texto muy corto (< 100 caracteres) | 🌲 Apliaciones de Teledetencion en el ambito forestal 🌲 ⏎ #teledetencion #forestal #aplicaciones | revisar: excluir si se busca texto con sustancia → revisar |
| 244 | sin id | sin fecha | poco útil: texto muy corto (< 100 caracteres) | 👨‍⚕️ Curso de tratamiento de datos lidar con ArcGis y QGis 🌍 ⏎  ⏎ ➡ https://lnkd.in/e4Vhy-rP | revisar: excluir si se busca texto con sustancia → revisar |
| 245 | sin id | sin fecha | poco útil: una línea sin sustancia (< 15 palabras sin hashtags/URL) | 🌍 Cusro online de especialista en ArcGis aplicado a ingenieria de energias renovables 🔋 ⏎  ⏎ ➡ https://lnkd.in/etP6xnhQ… | revisar: excluir si se busca texto con sustancia → revisar |
| 246 | sin id | sin fecha | poco útil: texto muy corto (< 100 caracteres) | 🌍 Taller de Arcgis Dashboards 🗺  ⏎  ⏎ https://lnkd.in/eNPDxkES ⏎  ⏎ #gis #arcgis #dashboards | revisar: excluir si se busca texto con sustancia → revisar |
| 247 | sin id | sin fecha | poco útil: una línea sin sustancia (< 15 palabras sin hashtags/URL) | Como crear un proyecto basico con reactjs ⤵ ⏎  ⏎  ⏎ #react #proyecto #basico #javascript #desarrolloweb #npm #nodejs | revisar: excluir si se busca texto con sustancia → revisar |
| 248 | sin id | sin fecha | poco útil: una línea sin sustancia (< 15 palabras sin hashtags/URL) | Como visualizar mapas con Javascript y la libreria Leaflet ⏎  ⏎ #javascript #leaflet #webmapping #gis #webdeveloper #de… | revisar: excluir si se busca texto con sustancia → revisar |
| 249 | sin id | sin fecha | poco útil: texto muy corto (< 100 caracteres) | Como visualizar #mapas con #Python y la libreria #folium, si quieres saber mas pincha aqui abajo ⬇ | revisar: excluir si se busca texto con sustancia → revisar |

## 6. Limitaciones

- La auditoría solo ve lo que hay en el dataset y en las tarjetas brutas. Un texto truncado en el propio origen (por ejemplo, un hashtag cortado al extraer) se detecta por indicios, pero no se puede recuperar sin volver a LinkedIn.
- 68 publicaciones no tienen `id`, `url` ni `date`; su año solo se conoce por la fecha relativa de la tarjeta bruta.
- Las métricas con valor 0 pueden ser contadores ocultos.
- Faltan las publicaciones anteriores a unos 5 años, porque la extracción se detuvo ahí. Además, parte de las tarjetas excluidas como vacías podrían ser publicaciones originales mal interpretadas; no forman parte de este dataset y no se han auditado.
- Los casi duplicados dependen del umbral y de la medida; las versiones reescritas de un mismo mensaje con otras palabras pueden quedar por debajo del umbral (se listan como relacionadas).
- La detección de contenido ajeno no puede saber quién escribió el contenido incrustado, porque las tarjetas brutas no guardan el autor del contenido citado.
- «Poco útil» es un criterio heurístico de longitud y forma; no valora la calidad del contenido.
- La clasificación de idioma es aproximada.
