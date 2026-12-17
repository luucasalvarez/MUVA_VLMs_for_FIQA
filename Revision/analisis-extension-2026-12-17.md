# Extensión, equilibrio y redundancias respecto del índice del profesor

Fecha: 17 de diciembre de 2026. Alcance: secciones 1–3 de la versión actual. La sección 4, Conclusiones, queda fuera del análisis. Se toma como referencia el índice facilitado expresamente por Lucas, sin convertir las ampliaciones del planteamiento interno en requisitos adicionales del profesor.

Este informe propone cambios; no modifica la memoria ni sustituye las decisiones de auditoría ya registradas.

## Medición

El PDF completo tiene 18 páginas físicas. Las secciones 1–3 ocupan aproximadamente **12 páginas equivalentes**, incluidas figuras, tabla y espacios de composición. No se computan como contenido analizado la portada, el resumen, el índice, las conclusiones finales ni la bibliografía.

La prosa de las secciones 1–3 contiene aproximadamente **4615 palabras**: 599 en la introducción, 2083 en fundamentos y estado del arte y 1933 en análisis. Se excluyen del recuento títulos, comandos, citas numéricas, pies, tabla y texto dibujado en figuras; se conservan términos ingleses y cifras. Es un recuento orientativo, no una medida editorial normativa.

Las páginas equivalentes se estiman con las posiciones de los encabezados del PDF y la altura útil de composición. No son un recuento de páginas independientes por apartado: varios apartados comparten página y las figuras flotan. Los datos se conservan en `metricas-extension-2026-12-17.json`.

| Apartado | Palabras de prosa aprox. | Páginas equivalentes aprox. | Cobertura y ajuste recomendado |
|---|---:|---:|---|
| 1.1 Contexto y motivación | 403 | 0,77 | Cubierto. Acortar el antecedente de Hsu y el cierre sobre espacio de características; mantener la motivación del problema. |
| 1.2 Objetivos y alcance | 196 | 0,55 | Cubierto y proporcionado. Mantener pregunta, objetivos y revisión narrativa; no requiere ampliación general. |
| 2.1 IQA/FIQA y FR/RR/NR | 1081 | 2,88 | Cubierto, con mayor extensión relativa. FR/RR/NR ya es breve; recortar las descripciones y resultados generales de métodos especializados, especialmente SER-FIQ. |
| 2.2 Fundamentos de VLMs | 437 | 1,06 | Cubierto: arquitecturas, CLIP, generación, zero-shot, few-shot, ajuste, modelos generalistas y adaptados, e híbridos. Mantener extensión. |
| 2.3 Aplicaciones a calidad facial | 523 | 1,07 | Cubierto. Reforzar su función de puente hacia FIQA; abreviar el contexto de IQA general y trasladar resultados de CLIB-FIQA a 3.2. |
| 3.1 Métodos representativos | 494 | 2,34 | Cubierto, con dos figuras y una tabla además de la prosa. Acortar el relato del ejemplo de FaceOracle; el esquema de procesos y la tabla tienen funciones parcialmente distintas. |
| 3.2 Degradaciones y utilidad | 443 | 0,88 | Cubierto, pero merece mayor peso comparativo. Incorporar el párrafo de resultados de CLIB-FIQA desde 2.3 y contrastar el alcance de las evaluaciones. |
| 3.3 Explicabilidad y robustez | 600 | 1,37 | Cubierto: prompt, consistencia, alucinaciones, coste y limitaciones. Abreviar reiteraciones interpretativas y desarrollar brevemente la diferencia entre robustez de puntuaciones y de ordenación. |
| 3.4 Discusión y perspectivas | 376 | 0,80 | Cubierto y proporcionado. Mantener síntesis y propuestas propias; una concreción breve sobre cómo comprobar la relación entre atributos descritos y utilidad biométrica sería suficiente. |

Hay además 62 palabras de apertura de las secciones 2 y 3. Los fundamentos representan alrededor del 45 % de la prosa y el análisis el 42 %; por espacio compuesto, el análisis ocupa algo más debido a sus ilustraciones.

## Cobertura del índice y cambios de organización

**No falta ninguno de los nueve apartados del índice del profesor.** Tampoco faltan los conceptos que este exige explícitamente: FR/RR/NR, zero-shot, VLMs generalistas, sistemas híbridos, degradaciones, utilidad biométrica, sensibilidad al prompt, consistencia y alucinaciones. Esto acredita cobertura temática, no exhaustividad de resultados o fuentes.

Mantendría las secciones y subsecciones principales. Los siguientes ajustes respetan su finalidad:

1. **Separar mejor IQA y FIQA dentro de 2.1.** Ahora el subapartado 2.1.2, «Métodos con y sin referencia», también contiene evaluación biométrica, EvR, DSL-FIQA y todos los métodos especializados. Su título resulta demasiado estrecho para lo que abarca. Un 2.1.3 titulado «Calidad biométrica y métodos especializados» podría comenzar antes de «Calidad perceptual frente a utilidad biométrica». Esta jerarquía adicional no introduce una temática ajena al índice.
2. **Mantener mecanismo de CLIB-FIQA en 2.3 y llevar resultados a 3.2.** El estado del arte explica el enfoque; el análisis compara la evidencia. No sería un error conservar un resultado breve en 2.3, pero la separación facilita seguir el razonamiento y da más contenido propio a 3.2 sin añadir palabras.
3. **Identificar brevemente en 3.1 la adaptación supervisada como otra vía**, remitiendo a CLIB-FIQA en 2.3. Bastaría una frase; no hace falta volver a describir su arquitectura. Los dos enfoques actualmente desarrollados en 3.1 son estimación directa y sistema híbrido. Como alternativa para dar más foco a la tabla existente, podría sustituirse su columna de DSL-FIQA por CLIB-FIQA: quedarían representados el VLM generalista, el modelo contrastivo adaptado y el sistema híbrido. El contraste con calidad perceptual seguiría en 2.1 y 2.3. Esta alternativa cambia el énfasis de la comparación y requiere una decisión editorial; no es una exigencia del índice del profesor.

No añadiría capítulos independientes de historia de FIQA, reconocimiento de identidad o arquitectura de LLMs: el índice los necesita como contexto, no como nuevos objetivos. Tampoco exige experimentos propios.

## Recortes con mayor utilidad

### 1.1: antecedentes y cierre

Hsu cumple una función histórica que conviene conservar. El detalle de 27 medidas y su fusión puede quedar en una frase más breve. El párrafo final sobre el espacio de características anticipa CLIB-FIQA, cuyo mecanismo se desarrolla en 2.3. Puede reducirse a una transición o integrarse en la motivación de los VLMs. Ahorro orientativo conjunto: 40–70 palabras.

### 2.1: métodos especializados

Es el mayor candidato a recorte. Conviene conservar qué señal usa cada método y cómo se relaciona con el reconocedor: estabilidad de embeddings en SER-FIQ, distribuciones intra/interclase en SDD-FIQA, perturbaciones adversarias en FaceQAN, difusión y destilación en eDifFIQA y token de calidad en ViT-FIQA.

SER-FIQ recibe bastante más espacio que los demás. Parte de su párrafo vuelve a explicar que rechazar imágenes de baja calidad reduce errores y que los embeddings aportan información útil. Eso ya se entiende por el fundamento de EvR y por el mecanismo descrito. El matiz sobre identidades y pseudoetiquetas de SDD-FIQA es importante, pero puede integrarse en su descripción. Los párrafos de dificultad y pertinencia de NR-IQA también admiten una transición conjunta. Ahorro orientativo: 150–220 palabras, preservando la distinción entre ausencia de referencia y objetivo perceptual o biométrico.

### 2.3: IQA general

El survey y Q-Align son antecedentes pertinentes, pero el resultado general de correlación 0,6 frente a 0,35 no informa directamente sobre utilidad biométrica facial. Puede resumirse o suprimirse si se busca concisión. Mantendría el mecanismo de niveles textuales de Q-Align y la distinción respecto de Q-Bench en una descripción más breve. Ahorro orientativo: 50–90 palabras. El traslado de resultados de CLIB-FIQA es adicional y no supone por sí mismo ahorro global.

La afirmación sobre ausencia de utilidad biométrica en la edición de Zhang de 2025 sigue pendiente de comprobación, tal como registra A17. Este análisis de extensión no la valida ni la modifica.

### 3.1: ejemplo y material visual de FaceOracle

El texto relata la petición, las dos respuestas y sus cuatro valores; la figura muestra esas mismas respuestas. Bastan dos o tres frases que expliquen qué demuestra el ejemplo y remitan a la imagen. Ahorro orientativo: 50–80 palabras.

El esquema explica el flujo de cálculo; la figura original ilustra una interacción concreta y la tabla compara objetivos y riesgos. No son tres copias exactas de una misma información. Sin embargo, las filas de la tabla sobre quién calcula y qué explica se solapan con el esquema. Si fuese necesario reducir espacio adicional, revisaría ese solapamiento antes de incorporar nuevas ilustraciones. Las figuras no sustituyen una validación de utilidad biométrica.

## Ampliaciones o redistribuciones útiles

### 3.2: comparación e interpretación

Los resultados numéricos de utilidad, vigilancia y degradaciones están presentes; la síntesis depende principalmente del artículo central. Incorporar la evaluación de CLIB-FIQA desde 2.3 permitiría contrastar estimación zero-shot y adaptación supervisada. No debe convertirse en una comparación numérica directa entre estudios con protocolos distintos.

La ampliación útil sería explicar qué demuestra cada evaluación y qué no demuestra: mejorar rechazo de baja calidad, acertar degradaciones y aprovechar atributos durante entrenamiento no son evidencias intercambiables. Parte de esta distinción ya está escrita al final de 3.2, por lo que bastaría enlazarla con CLIB-FIQA. No requiere una nueva tabla de protocolos ni repetir las condiciones de latencia, cambios que ya fueron rechazados.

Pose y oclusión están mencionadas, pero no cuentan con el mismo respaldo experimental de explicaciones que las degradaciones sintéticas. Eso constituye una limitación de la evidencia revisada, no un apartado del índice que se haya omitido. No habría que rellenarlo con resultados supuestos.

### 3.3: robustez al prompt

El análisis de prompt es breve frente al espacio dedicado a estudios complementarios de comparación facial. Puede ganar profundidad con dos o tres frases que distingan cambios de puntuación absoluta de cambios de ordenación de imágenes, vinculándolo a las curvas EvR. También sería útil explicar la consecuencia para el uso del evaluador: una formulación del prompt debe mantenerse controlada si se quiere interpretar la estabilidad de sus resultados.

Sony y Shahreza aportan contexto relevante y conviene conservarlos. Sus párrafos pueden ser más breves si la explicación repetida de que no estudian FIQA directamente se concentra en una delimitación clara. Las consecuencias para investigación futura pertenecen a 3.4, no necesitan volver a desarrollarse aquí.

### 3.4: perspectivas

No necesita una ampliación general. Puede añadirse una concreción breve sobre comprobar si los factores descritos se relacionan con el rendimiento del reconocedor, además de estar presentes visualmente. Sería una propuesta futura propia, sin atribuir a los artículos resultados que no evalúan.

## Repetición funcional y redundancia

- **Calidad perceptual y utilidad:** 1.1 motiva, 2.1 define, 2.3 delimita antecedentes y 3.4 interpreta. Esa recurrencia es útil; lo que sobra es volver a explicar extensamente la misma distinción en cada lugar.
- **Puntuación, detección y explicación:** 3.2 presenta el contraste experimental, 3.3 examina consistencia y alucinaciones y 3.4 sintetiza sus consecuencias. Mantendría esa secuencia. Se pueden abreviar remates repetidos sobre que coherencia no garantiza corrección, evitando borrar el argumento central.
- **Híbridos:** tras A19, el reparto entre definición, funcionamiento, evaluación y perspectivas es más claro. No es actualmente la primera prioridad de recorte.
- **EvR:** se explica el fundamento en 2.1 y se vuelve a introducir el procedimiento en 3.2. En 3.2 podría bastar una remisión al fundamento y el detalle específico de cómo se agregan los resultados.
- **Ejemplo de FaceOracle:** la repetición entre prosa e imagen es el solapamiento más concreto que puede recortarse con poca pérdida.

## Prioridad editorial propuesta

Recomiendo una reducción moderada: aproximadamente 300–450 palabras de repetición y contexto secundario, con unas 50–100 palabras nuevas de interpretación si son necesarias. El traslado de CLIB-FIQA no altera la extensión total. La reducción neta orientativa sería de 200–400 palabras, alrededor del 4–9 % de la prosa analizada; su efecto en páginas depende de la composición y las figuras.

El objetivo sería que los fundamentos preparen mejor el análisis y que 3.2 tenga mayor peso comparativo. La cantidad de contenido ya permite cubrir el índice del profesor. No se propone reducir la tipografía, eliminar las definiciones necesarias, introducir nuevas áreas temáticas ni aplicar automáticamente ninguno de estos cambios.

## Aplicación posterior

Lucas aprobó estas propuestas y se aplicaron el 17 de diciembre de 2026. Este análisis conserva las mediciones previas; el resultado y la validación están en [Aplicación de las propuestas](aplicacion-extension-2026-12-17.md).
