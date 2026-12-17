# Revisión manual de citas — A16

Fecha: 16 de diciembre de 2026.

Se han leído las afirmaciones de la memoria y los pasajes pertinentes de las fuentes disponibles, contrastando métodos, cifras y alcance. Esto no equivale a declarar que se ha leído íntegramente cada página de todas las publicaciones. La comprobación de metadatos se ha realizado por separado, con editoriales, PMLR, arXiv, páginas institucionales y registros DOI. Un resultado de búsqueda o una coincidencia de título no se ha tratado como lectura del artículo.

**Cobertura:** 32 registros; 28 citados y 4 reservados. De los 28 citados, 25 se contrastaron en pasajes de textos completos disponibles y 3 tienen acceso parcial: Hsu, Estrada-Real e ISO. No hay claves citadas inexistentes ni claves duplicadas. Las cuatro reservas se conservan; no aparecen en la bibliografía del PDF mientras no se citen.

## Correcciones bibliográficas aplicadas

- Completados DOI o enlaces de localización en los 32 registros; páginas y datos editoriales cuando se han comprobado. No se han inventado DOI ni páginas ausentes.
- FaceOracle: publicación de las actas en **2025**, aunque el congreso es ECCV 2024; se conserva la clave interna para no romper citas.
- Paginación de una edición concreta: Sarıtaş **1–10** (IEEE; manuscrito consultado de 9 páginas); FaceLLM **3736–3746** (IEEE; CVF 3677–3687); IJB-B **592–600** (IEEE; CVF 90–98); ViT-FIQA **5994–6004**.
- Añadidos datos de PMLR a CLIP y Q-Align y datos de NeurIPS a LLaVA; completada autoría de CLIP e IJB-B; V. S. Vibashan normalizado según el registro editorial.
- Se conservan las correcciones de SER-FIQ de A15. SCface mantiene 2011 como año del volumen, distinto de su publicación online en 2009.

## Incidencias de contenido y límites

### R01 — 3.3, FaceOracle

El texto atribuye todas las referencias a OFIQ, pero las respuestas conceptuales de tipo 2 tienen referencias formuladas por los autores. TSA y ARD evalúan componentes distintos.

**Estado:** sin modificar cambio previamente rechazado. Distinguir selección de herramientas (97 %) y similitud de respuestas conceptuales; acotar la referencia OFIQ a las preguntas sobre imágenes.

### R02 — 2.3, 3.1 y 3.4

Superlativo de exhaustividad y conclusiones universales sin búsqueda sistemática. La superioridad de Qwen72B frente a tres baselines corresponde a cortes concretos; la ausencia de utilidad biométrica se comprobó en el preprint del survey, no en la edición final.

**Estado:** pendiente aprobacion. Referirse al estudio central y a los modelos/protocolos revisados; identificar la versión del survey y limitar las comparaciones al alcance documentado.

### R03 — 2.1.2, clasificación FR/RR/NR

Zhang menciona métodos con/sin referencia y RR para otros contenidos, pero el preprint no desarrolla la definición triple de imágenes del párrafo citado. Wang 2004 sí lo hace explícitamente en la primera página.

**Estado:** pendiente aprobacion. Añadir Wang_2004_TIP como respaldo directo de la clasificación, manteniendo el texto. No se ha añadido todavía.

### R04 — 3.3, alucinaciones

El modelo mayor del análisis de consistencia es Qwen2.5-32B frente a 7B, pero el estudio general también evalúa 72B. La expresión «modelo de mayor tamaño analizado» puede confundir ambos subconjuntos.

**Estado:** pendiente aprobacion. Precisar «En esta prueba, Qwen2.5-32B muestra una mayor consistencia entre sus puntuaciones y sus etiquetas». No cambia la conclusión aprobada en A11.

### R05 — 3.2–3.3

Las cifras son reproducidas correctamente, pero siguen sin añadirse condiciones de latencia ni citas locales a las tablas, de acuerdo con los rechazos A13 y A14.

**Estado:** sin modificar cambios previamente rechazados. Se registra la limitación de trazabilidad y no se modifican esos pasajes.

### R06 — Hsu, Estrada-Real e ISO

No se obtuvo texto completo de estas tres fuentes. Se contrastaron, respectivamente, presentación y Schlett; resumen institucional; alcance oficial público.

**Estado:** limitacion documentada. Mantener la distinción de acceso. Para certificar lectura del original de Hsu, de los experimentos de Estrada-Real o de las cláusulas de ISO se necesita su texto completo.

### R07 — Sarıtaş, sección III y tabla I

La ecuación define una pAUC normalizada por el límite de rechazo; las tablas se rotulan como área parcial acumulada y sus valores aumentan con el límite.

**Estado:** observacion sobre fuente no cambio de resultados. Conservar las cifras como valores publicados de tabla I y no presentarlas como FNMR puntual ni derivar de ellas una normalización propia. A10 ya distingue área y error puntual.

## Comprobación por referencia

Los números de página se refieren a la versión consultada indicada. El archivo JSON complementario conserva las ubicaciones de cada cita en el LaTeX, las fuentes y las huellas SHA-256 de los PDF consultados.

### 1. `Hsu_2006_BCC`

**Uso:** citada. **Versión:** Presentación de los autores; contraste secundario con Schlett, p. 17. No se obtuvo el artículo completo.

**Pasajes comprobados:** PDF de diapositivas, pp. 6–7 (diapositivas 11–14); Schlett, p. 17.

La presentación confirma la fusión de medidas y su relación con puntuaciones genuinas; Schlett confirma los 27 factores y la red neuronal. La afirmación tiene respaldo, pero el número de factores se ha verificado mediante una fuente secundaria, no directamente en el artículo.

[Fuente consultada](https://pdfs.semanticscholar.org/0867/60e36698e38be54a86a0b9fac93748a11049.pdf).

### 2. `Saritas_2026_FG`

**Uso:** citada. **Versión:** Manuscrito completo de los autores, camera-ready de 9 páginas; metadatos de la edición IEEE de 10 páginas.

**Pasajes comprobados:** Introducción; secciones III–V; tablas I–V; figuras 3–6; pp. 1–7 del PDF consultado.

Comprobados siete modelos, cuatro baselines, cuatro datasets, tres reconocedores, FMR, prompts, distancias, latencia y cifras de detección. Tabla I: 0,00624 frente a 0,00622 al 10 %; al 20 % Qwen72B queda por delante de ViT-FIQA, FaceQAN y eDifFIQA. La afirmación general de superioridad necesita ceñirse a esos cortes. Consistencia de 32B se estudia frente a 7B, no frente a 72B. Véanse incidencias R02 y R04.

[Fuente consultada](https://lmi.fe.uni-lj.si/wp-content/uploads/2026/04/VLM_FIQA_FG26__camera_ready__compressed.pdf).

### 3. `EstradaReal_2026_IWBF`

**Uso:** citada. **Versión:** Resumen y ficha bibliográfica institucional de DTU. Sin acceso al texto completo.

**Pasajes comprobados:** Resumen público y metadatos de publicación.

El resumen respalda estudiar detección de defectos, feedback comprensible y consistencia con FIQA. La memoria ya avisa de la falta de texto completo y no atribuye cifras ni conclusiones experimentales. No se certifica el resto del artículo.

[Fuente consultada](https://orbit.dtu.dk/en/publications/exploring-capabilities-of-vision-language-models-to-perform-expla/).

### 4. `Kabbani_2024_ECCVW`

**Uso:** citada. **Versión:** Preprint completo arXiv:2501.07202v1; ficha editorial del capítulo publicado en 2025 en actas ECCV 2024.

**Pasajes comprobados:** Secciones 3–5; pp. 6–12; tabla 4 y figura 3 del preprint.

Respaldados herramientas OFIQ, RAG, gpt-3.5-turbo y ejemplo de la figura 3 (90/85 frente a 59/61). La evaluación distingue 1000 preguntas sobre imágenes y 100 conceptuales: TSA=0,97 corresponde a herramientas y ARD=0,081 frente a 0,23 a respuestas conceptuales. El párrafo actual confunde estas referencias; A12 fue rechazado y no se cambia. Se corrige el año bibliográfico a 2025; la clave interna conserva 2024.

[Fuente consultada](https://arxiv.org/pdf/2501.07202).

### 5. `Chen_2024_CVPR`

**Uso:** citada. **Versión:** Versión abierta CVF completa.

**Pasajes comprobados:** Resumen e introducción; sección 2.1, pp. 2931–2932.

Respalda calidad perceptual, MOS, transformers y atención guiada por landmarks de ojos y boca. El artículo distingue expresamente GFIQA de calidad biométrica. Su uso como contrapunto perceptual en texto y tabla es adecuado.

[Fuente consultada](https://openaccess.thecvf.com/content/CVPR2024/papers/Chen_DSL-FIQA_Assessing_Facial_Image_Quality_via_Dual-Set_Degradation_Learning_and_CVPR_2024_paper.pdf).

### 6. `Zhang_2025_TOMM`

**Uso:** citada. **Versión:** Preprint completo arXiv:2409.00031v1, 2024, 28 páginas. Metadatos de la publicación TOMM de 2025, 31 páginas, verificados por separado.

**Pasajes comprobados:** Secciones 2 y 4–5; tabla 4; pp. 3–5 y 11–16 del preprint.

Tabla 4 respalda aproximadamente 0,6 para Emu2-Chat y 0,35/0,37 para CLIP. La taxonomía de enfoques y las tres perspectivas futuras coinciden con el texto. Las menciones a retratos son perceptuales. El preprint no desarrolla la clasificación FR/RR/NR como definición en el pasaje invocado: conviene añadir una referencia directa, como Wang 2004. No se atribuye lectura a la edición final de 31 páginas ni se certifica una ausencia absoluta de FIQA en ella.

[Fuente consultada](https://arxiv.org/pdf/2409.00031).

### 7. `Schlett_2022_CSUR`

**Uso:** citada. **Versión:** Artículo completo con maquetación y referencia ACM.

**Pasajes comprobados:** Secciones 2.1–2.3, 5.1 y 6.2; pp. 3–6, 17, 33–35 y 39.

Respalda calidad como utilidad, diferencia frente a percepción, evaluación mediante rechazo y necesidad de feedback interpretable. El apartado histórico de la p. 17 confirma 27 factores de Hsu y fusión mediante red neuronal. Define calidad respecto del sistema y distingue referencia biométrica de referencia IQA.

[Fuente consultada](https://biometrics.eps.uam.es/fierrez/files/2022_CSUR_FaceQsurvey_Torsten.pdf).

### 8. `Ou_2024_CVPR`

**Uso:** citada. **Versión:** Versión abierta CVF completa.

**Pasajes comprobados:** Introducción; secciones 3.1–3.3 y 4.1–4.2; tablas 1–4; pp. 1694–1701.

Confirmados cinco niveles de calidad y cinco factores; los factores no tienen todos cinco categorías. Comprobados aprendizaje conjunto, distribuciones marginales, MLP de factores, divergencia Jensen–Shannon y calibración. Ocho datasets y tres reconocedores; resultados mayoritariamente mejores con excepciones. Tabla 4 respalda la aportación adicional de calibración. No prueba explicaciones textuales fieles.

[Fuente consultada](https://openaccess.thecvf.com/content/CVPR2024/papers/Ou_CLIB-FIQA_Face_Image_Quality_Assessment_with_Confidence_Calibration_CVPR_2024_paper.pdf).

### 9. `Babnik_2022_ICPR`

**Uso:** citada. **Versión:** Manuscrito completo de los autores; metadatos de la edición IEEE.

**Pasajes comprobados:** Resumen y secciones II–III, pp. 1–3 del PDF.

Respalda perturbaciones adversarias, estabilidad de embeddings y uso de un reconocedor y sus gradientes. No exige entrenamiento adicional ni etiquetas de calidad. La síntesis breve de 2.1 es adecuada.

[Fuente consultada](https://lmi.fe.uni-lj.si/wp-content/uploads/2022/06/ICPR_2022___paper-17.pdf).

### 10. `Babnik_2024_TBIOM`

**Uso:** citada. **Versión:** Manuscrito completo de los autores, 16 páginas; revista y paginación final verificadas por DOI.

**Pasajes comprobados:** Resumen y sección 3, especialmente destilación y optimización de etiquetas, pp. 1–2 y 5–6.

Confirma difusión/reconstrucción para perturbar imágenes y medir cambios de embeddings. eDifFIQA destila pseudoetiquetas en un regresor y las ajusta mediante posición respecto de los centroides de identidad. La cabecera de plantilla que dice 2015 no es la fecha del artículo.

[Fuente consultada](https://lmi.fe.uni-lj.si/wp-content/uploads/2024/03/TBIOM___DifFIQAv2.pdf).

### 11. `Atzori_2025_ICCVW`

**Uso:** citada. **Versión:** Versión abierta CVF completa.

**Pasajes comprobados:** Resumen y metodología, pp. 5994–5996.

Confirma token de calidad aprendible, autoatención sobre parches y aprendizaje conjunto con reconocimiento. El objetivo combina CosFace y regresión de calidad basada en CR-FIQ. La descripción de 2.1 es coherente. DOI y páginas 5994–6004 contrastados.

[Fuente consultada](https://openaccess.thecvf.com/content/ICCV2025W/CV4BIOM/papers/Atzori_ViT-FIQA_Assessing_Face_Image_Quality_using_Vision_Transformers_ICCVW_2025_paper.pdf).

### 12. `Wu_2024_ICML`

**Uso:** citada. **Versión:** Artículo completo de PMLR.

**Pasajes comprobados:** Secciones 3.1–3.3, especialmente 3.2, pp. 4–5 del PDF.

Confirma entrenamiento con niveles textuales y conversión a puntuación mediante softmax y media ponderada en inferencia. IQA se evalúa frente a opinión humana; no se presenta una evaluación de utilidad biométrica. Coincide con ambos usos en 2.3.

[Fuente consultada](https://raw.githubusercontent.com/mlresearch/v235/main/assets/wu24ah/wu24ah.pdf).

### 13. `You_2024_ECCV`

**Uso:** citada. **Versión:** Preprint completo arXiv:2312.08962v3 con material adicional; metadatos del capítulo ECCV.

**Pasajes comprobados:** Resumen, introducción y descripción de tareas y entrenamiento, pp. 1–4.

Confirma DepictQA como adaptación de MLLMs a evaluación de calidad con descripciones y comparaciones. Se usa solo como ejemplo de modelo adaptado; no se le atribuye FIQA biométrica ni rendimiento facial.

[Fuente consultada](https://arxiv.org/pdf/2312.08962).

### 14. `Radford_2021_ICML`

**Uso:** citada. **Versión:** Artículo completo de PMLR.

**Pasajes comprobados:** Resumen, figura 1 y sección 2.2, pp. 1–3.

Respalda codificadores independientes, espacio compartido, similitud coseno y objetivo contrastivo entre pares correspondientes y no correspondientes. Autoría completa de 12 autores contrastada con PMLR.

[Fuente consultada](https://proceedings.mlr.press/v139/radford21a/radford21a.pdf).

### 15. `Liu_2023_NeurIPS`

**Uso:** citada. **Versión:** Preprint completo arXiv:2304.08485v2; ficha NeurIPS y BibTeX editorial.

**Pasajes comprobados:** Resumen y sección 4.1, p. 4.

La arquitectura usa un codificador visual CLIP y una proyección aprendible al espacio del LLM. Respalda el ejemplo de VLM generativo en 2.2. Se completan las páginas y el DOI de NeurIPS.

[Fuente consultada](https://arxiv.org/pdf/2304.08485).

### 16. `Bai_2025_arXiv`

**Uso:** reserva no citada. **Versión:** Informe completo arXiv:2502.13923v1. Entrada no citada.

**Pasajes comprobados:** Portada, resumen y descripción general de arquitectura.

Identidad del informe, año y autoría inicial contrastados. No hay afirmación de la memoria que comprobar bajo esta clave; se conserva como material de trabajo y no se fuerza su aparición en la bibliografía final.

[Fuente consultada](https://arxiv.org/pdf/2502.13923).

### 17. `Chaubey_2026_WACV`

**Uso:** citada. **Versión:** Artículo completo CVF.

**Pasajes comprobados:** Introducción y contribuciones, pp. 2648–2649.

Confirma adaptación mediante datos de instrucciones faciales y arquitectura con información de landmarks. Respalda el único uso como ejemplo de modelo adaptado a caras. El texto no le atribuye evaluación FIQA.

[Fuente consultada](https://openaccess.thecvf.com/content/WACV2026/papers/Chaubey_Face-LLaVA_Facial_Expression_and_Attribute_Understanding_through_Instruction_Tuning_WACV_2026_paper.pdf).

### 18. `Shahreza_2025_ICCVW`

**Uso:** citada. **Versión:** Preprint completo arXiv:2507.10300v1; metadatos de IEEE.

**Pasajes comprobados:** Resumen e introducción, p. 1.

Respalda FaceLLM como modelo entrenado para comprensión facial. Se corrige la paginación a 3736–3746 para la edición IEEE identificada por DOI; no se mezcla con la paginación CVF 3677–3687.

[Fuente consultada](https://arxiv.org/pdf/2507.10300).

### 19. `Narayan_2026_TBIOM`

**Uso:** reserva no citada. **Versión:** Preprint completo aceptado para TBIOM, arXiv:2501.10360v3, con suplemento. Entrada no citada.

**Pasajes comprobados:** Portada y resumen; metadatos de la revista.

Identidad del benchmark confirmada; publicación final 8(3), 354–364 y DOI verificados. Se normaliza el nombre de V. S. Vibashan según el registro editorial. No se atribuyen resultados a la memoria porque no lo cita.

[Fuente consultada](https://arxiv.org/pdf/2501.10360).

### 20. `Shahreza_2026_ICASSP`

**Uso:** citada. **Versión:** Preprint completo arXiv:2510.14866v1; participación en ICASSP 2026 confirmada por el programa oficial.

**Pasajes comprobados:** Resumen, protocolo y tablas 1–2; conclusión; pp. 1–4.

Respalda la inferior precisión de los MLLMs frente a IResNet-50 en los benchmarks estudiados. No demuestra inferioridad semántica general ni superioridad experimental de sistemas híbridos; la memoria distingue ambas cosas. Se conserva URL arXiv y no se inventan DOI ni páginas de actas no comprobados.

[Fuente consultada](https://arxiv.org/pdf/2510.14866).

### 21. `Sony_2026_IWBF`

**Uso:** citada. **Versión:** Preprint completo arXiv:2603.16629v3; metadatos IEEE.

**Pasajes comprobados:** Resumen, planteamiento y análisis de explicaciones; pp. 1–4.

Confirma que decisiones de verificación correctas pueden acompañarse de atributos no verificables o alucinados, y que aportar información de FR no garantiza explicaciones fieles. La memoria delimita correctamente que se estudia comparación facial, no FIQA directamente.

[Fuente consultada](https://arxiv.org/pdf/2603.16629).

### 22. `Ma_2025_ICCVW`

**Uso:** citada. **Versión:** Artículo completo CVF.

**Pasajes comprobados:** Resumen, introducción y definición del reto/datos, pp. 3448–3450.

Confirma el objetivo perceptual y la comparación con puntuaciones subjetivas del reto. Respalda el uso como ejemplo perceptual; no es prueba de utilidad biométrica. Se conserva la URL CVF sin adjudicar un DOI no verificado.

[Fuente consultada](https://openaccess.thecvf.com/content/ICCV2025W/VQualA/papers/Ma_VQualA_2025_Challenge_on_Face_Image_Quality_Assessment_Methods_and_ICCVW_2025_paper.pdf).

### 23. `Wang_2004_TIP`

**Uso:** reserva no citada. **Versión:** Manuscrito completo de los autores; metadatos de TIP. Entrada no citada.

**Pasajes comprobados:** Introducción, primera página.

Define directamente FR, NR y RR según la información de referencia. Es una fuente más precisa para la clasificación de 2.1.2 que el pasaje actualmente citado de Zhang. Se propone añadir esa cita en R03, pendiente de decisión; todavía no está citada en la memoria.

[Fuente consultada](https://ece.uwaterloo.ca/~z70wang/publications/ssim.pdf).

### 24. `Mittal_2012_TIP`

**Uso:** reserva no citada. **Versión:** Artículo completo, copia de los autores con maquetación IEEE. Entrada no citada.

**Pasajes comprobados:** Primera página y resumen.

Confirmados título, autores y datos de publicación de BRISQUE; el objetivo es calidad perceptual sin referencia. No se usa actualmente para fundamentar ninguna afirmación del manuscrito.

[Fuente consultada](https://live.ece.utexas.edu/publications/2012/TIP%20BRISQUE.pdf).

### 25. `ISO_29794_5`

**Uso:** citada. **Versión:** Ficha y alcance oficial públicos de ISO. No se ha leído la norma completa de pago.

**Pasajes comprobados:** Abstract/scope público, edición 1, fecha 2025-04.

La fuente confirma medidas de propiedades de imágenes faciales y sus casos de uso. Su alcance excluye evaluar rendimiento de algoritmos FIQA y comparar pares de imágenes. Respalda la distinción de A05, pero no autoriza certificar conformidad con cláusulas no consultadas.

[Fuente consultada](https://www.iso.org/standard/81005.html).

### 26. `Huang_2008_ECCVW`

**Uso:** citada. **Versión:** Artículo completo del sitio del autor.

**Pasajes comprobados:** Resumen e introducción, p. 1.

Confirma imágenes reales con variaciones naturales de pose, iluminación, accesorios y oclusión. La autoría de la versión de workshop 2008 es Huang, Mattar, Berg y Learned-Miller; no debe confundirse con la del informe técnico de 2007.

[Fuente consultada](https://cics.umass.edu/~elm/papers/Huang_eccv2008-lfw.pdf).

### 27. `Whitelam_2017_CVPRW`

**Uso:** citada. **Versión:** Artículo completo CVF y metadatos IEEE.

**Pasajes comprobados:** Resumen e introducción, p. 1.

Respalda IJB-B como benchmark de reconocimiento no restringido. Se completa la autoría de 12 personas y se usa paginación IEEE 592–600 con su DOI; la versión CVF muestra 90–98.

[Fuente consultada](https://openaccess.thecvf.com/content_cvpr_2017_workshops/w6/papers/Whitelam_IARPA_Janus_Benchmark-B_CVPR_2017_paper.pdf).

### 28. `Grgic_2011_MTAP`

**Uso:** citada. **Versión:** Artículo completo enlazado desde la web oficial de SCface.

**Pasajes comprobados:** Resumen y sección 2.1; pp. 863–867.

Confirma cámaras de vigilancia de distinta calidad y tres distancias: 4,20, 2,60 y 1,00 m. El volumen de revista es de 2011 aunque la publicación online fue en 2009; se conserva 2011.

[Fuente consultada](https://scface.org/SCface%20-%20Surveillance%20Cameras%20Face%20Database.pdf).

### 29. `Karras_2018_ICLR`

**Uso:** citada. **Versión:** Artículo completo arXiv:1710.10196v3, versión ICLR 2018.

**Pasajes comprobados:** Sección 6.3, p. 7; apéndice C.

Confirma CelebA-HQ como versión de alta calidad de 30000 imágenes a 1024×1024. Las degradaciones experimentales descritas en la memoria proceden de Sarıtaş, no de Karras. La cita identifica el dataset correctamente.

[Fuente consultada](https://arxiv.org/pdf/1710.10196).

### 30. `Ou_2021_CVPR`

**Uso:** citada. **Versión:** Preprint completo arXiv:2103.05977v1 y metadatos IEEE.

**Pasajes comprobados:** Figura 2, secciones 3.1–3.3, pp. 2–5.

Confirma distribuciones intra/interclase, distancia de Wasserstein, pseudoetiquetas y regresor con pérdida Huber. El carácter no supervisado se refiere a etiquetas de calidad; la identidad se utiliza para construir las distribuciones, tal como ya precisa A06.

[Fuente consultada](https://arxiv.org/pdf/2103.05977).

### 31. `Terhorst_2020_CVPR`

**Uso:** citada. **Versión:** Artículo completo de la edición IEEE.

**Pasajes comprobados:** Secciones 3–5; pp. 5652–5658.

Confirma Monte Carlo Dropout, dispersión de embeddings, FaceNet/ArcFace, Adience/LFW y mejora mayoritaria en rechazo de baja calidad. Se mantienen apellido Terhörst y paginación 5650–5659 aprobados en A15.

[Fuente consultada](https://conferences.computer.org/cvpr/pdfs/CVPR2020-1XMljIyuXWg2zC9bnL19Tw/716800f650/716800f650.pdf).

### 32. `Bai_2023_arXiv`

**Uso:** citada. **Versión:** Informe completo arXiv:2308.12966v3.

**Pasajes comprobados:** Sección 2, pp. 2–3.

Confirma codificador visual, LLM y adaptador con atención cruzada que comprime características visuales. Respalda la descripción de modelo generativo y también muestra que las tres familias arquitectónicas no son excluyentes.

[Fuente consultada](https://arxiv.org/pdf/2308.12966).

## Validación y estado de edición

Se validaron las 32 entradas con BibTeX en una compilación auxiliar que usa `nocite{*}` y se comprobó que las 28 claves de la memoria existen. Las decisiones previas A12–A14 se mantienen. Al cerrar A16, el PDF principal estaba pendiente de recompilación. Posteriormente se recompiló para revisar la maquetación aprobada en A23: el estado actualizado figura en `decisiones-auditoria.json`. Los contextos de este informe corresponden a la instantánea revisada en A16, anterior al bloque de cambios A18/A21/A23/A24. La auditoría inicial también se conserva como instantánea.
