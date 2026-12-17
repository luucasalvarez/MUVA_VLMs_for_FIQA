# Aplicación de las propuestas de extensión y equilibrio

Fecha: 17 de diciembre de 2026. Aplicación autorizada por Lucas mediante «realiza esas propuestas». Alcance: secciones 1–3 y actualización del planteamiento interno. Se mantienen los nueve apartados principales del índice del profesor.

## Cambios realizados

- **1.1:** abreviados el antecedente de Hsu y la transición sobre CLIB-FIQA. Se conserva 1.2 íntegro.
- **2.1:** añadido 2.1.3, «Calidad biométrica y métodos especializados»; unificados los párrafos de NR-IQA y abreviados SER-FIQ y SDD-FIQA, manteniendo sus mecanismos y el matiz de supervisión de SDD-FIQA. Se conservan las definiciones de FMR y FNMR antes de la primera figura.
- **2.2:** conservado íntegro.
- **2.3:** eliminada la comparación numérica de IQA general del survey; resumido Q-Align sin perder los niveles textuales, su diferencia con Q-Bench ni la primera expansión de LMMs. El mecanismo de CLIB-FIQA permanece aquí y sus resultados pasan a 3.2.
- **3.1:** abreviado a tres frases el ejemplo de FaceOracle, conservando ambas figuras. Añadida una remisión breve a la adaptación supervisada. La tabla conserva sus columnas y se suprime la fila sobre quién calcula calidad, ya representada en el esquema.
- **3.2:** sustituida la segunda explicación de EvR por una remisión a 2.1.3. Incorporados los resultados y la ablación de CLIB-FIQA y enlazados con la distinción entre rechazo, detección y aprendizaje de atributos. Se explicita que los protocolos no permiten comparar directamente las cifras de ambos estudios.
- **3.3:** añadida la diferencia entre estabilidad absoluta y de ordenación, con su consecuencia para EvR y el control del prompt. Abreviados Sony y Shahreza, manteniendo resultados, alcance y la primera expansión de MLLMs. Los párrafos de coste y evaluación de FaceOracle se conservan íntegros.
- **3.4:** reducida la reiteración del alcance de los estudios complementarios y concretada una evaluación futura que conecte atributo controlado, descripción, puntuación y rendimiento del reconocedor. No se presenta como un experimento realizado.
- **Contexto:** actualizado el reparto entre apartados para reflejar esta organización.

La sección 4 conserva exactamente sus bytes respecto de la copia previa a estos cambios (SHA-256: `2e1b25db529d823c6d93f29d7f7ca33402f4a1dd56167e0c52201c88b2c00c51`). Se mantienen las formulaciones solicitadas por Lucas sobre prompts, «hermano mayor» y «los modelos alucinan». No se incorporan nuevas fuentes ni resultados.

## Extensión antes y después

| Medida | Antes | Después |
|---|---:|---:|
| Palabras aproximadas de prosa, secciones 1–3 | 4615 | 4138 |
| Páginas equivalentes de secciones 1–3 | 12.05 | 11.42 |
| Páginas físicas del PDF completo | 18 | 17 |

Reducción neta: 477 palabras (10.3 %). El ahorro supera ligeramente el intervalo orientativo de 200–400 palabras propuesto en el análisis; procede de condensar contexto y reiteraciones, sin eliminar los apartados exigidos. No se modifica la tipografía. El traslado de resultados refuerza el peso de 3.2, que pasa de 443 a 508 palabras de prosa.

Las mediciones utilizan el mismo procedimiento aproximado del análisis inicial: excluyen títulos, citas numéricas, pies, figuras y tabla. Las páginas equivalentes incluyen los elementos gráficos y los espacios de composición. El PDF completo incluye portada, resumen, índice, conclusiones y bibliografía.

## Validación

Recompilación con pdfLaTeX y BibTeX, sin advertencias de LaTeX/BibTeX, referencias ausentes ni desbordamientos de cajas. Se conservan 28 claves citadas existentes. Revisadas visualmente las 17 páginas en hojas de contacto y a tamaño legible los apartados reorganizados, las figuras, la tabla, 3.3 y 3.4. No se observan solapamientos ni recortes.

La revisión de claves y compilación no sustituye la revisión manual de fuentes A16 ya documentada. La frase sobre ausencia de utilidad biométrica en la edición de Zhang de 2025 sigue pendiente según A17 y no se modifica ni se da por verificada. Las decisiones pendientes de auditoría continúan pendientes; este ajuste editorial no equivale a aprobación final de entrega.

Mediciones: [antes](metricas-extension-2026-12-17.json) y [después](metricas-extension-despues-2026-12-17.json). Informe inicial: [análisis de extensión](analisis-extension-2026-12-17.md).
