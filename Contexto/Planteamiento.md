# Planteamiento del proyecto

## Contexto y objetivo

Este repositorio (`MUVA_VLMs_for_FIQA`) contiene el trabajo de la asignatura Biometría Informática del Máster Universitario en Visión Artificial (URJC), correspondiente al tema 4: **Modelos de visión-lenguaje para analizar la calidad biométrica de imágenes faciales**.

El objetivo es estudiar el estado del arte de la evaluación de calidad de imágenes faciales (Face Image Quality Assessment, FIQA), con especial atención a los modelos de visión-lenguaje (Vision-Language Models, VLMs), y analizar en qué medida estos modelos permiten estimar la calidad biométrica y explicar los factores que la condicionan.

La pregunta central del trabajo es: **¿pueden los VLMs evaluar y explicar la calidad de una imagen facial de manera que sus resultados se correspondan con su utilidad real para el reconocimiento biométrico, y no únicamente con su calidad perceptual?**

Se trata de un trabajo teórico de revisión narrativa de la literatura científica. El documento final tendrá aproximadamente 15 páginas, con formato de artículo científico y referencias bibliográficas, acompañado de una presentación de unas 20 diapositivas.

## Objetivos específicos

1. Clasificar los enfoques utilizados para evaluar la calidad facial mediante VLMs.
2. Comparar sus resultados teniendo en cuenta los protocolos de evaluación empleados en los trabajos revisados.
3. Sintetizar sus aportaciones y limitaciones en utilidad biométrica, consistencia y fidelidad de las explicaciones.

## Metodología y alcance

La revisión narrativa toma como punto de partida el artículo *Employing Vision-Language Models for Face Image Quality Assessment*, de Sarıtaş et al. A partir de este artículo, la revisión ha consistido en buscar trabajos fundamentales en tres ámbitos: la evaluación de calidad biométrica facial (FIQA), los modelos de visión-lenguaje (VLMs) y la explicabilidad de sus resultados.

La comparación se apoya en resultados publicados por los autores de los trabajos revisados. El alcance actual no incluye la ejecución de experimentos propios. Cualquier ampliación de ese alcance deberá acordarse expresamente y distinguirse de los resultados de la literatura.

## Estructura del trabajo

El índice refleja la reorganización de la memoria según la propuesta del tutor. Describe el contenido previsto y no implica que todos los apartados estén terminados. El resumen y la bibliografía acompañan a las cuatro secciones principales.

### 1. Introducción

#### 1.1. Contexto y motivación

- Presentar el problema de calidad de las imágenes faciales y su relación con los errores de reconocimiento.
- Distinguir calidad perceptual y utilidad biométrica e introducir los antecedentes de FIQA.
- Motivar el uso de VLMs para estimar calidad y ofrecer explicaciones.

#### 1.2. Objetivos y alcance del trabajo

- Formular la pregunta de investigación y los tres objetivos específicos.
- Explicar el punto de partida y el enfoque de revisión narrativa.
- Delimitar el análisis a la evidencia publicada y presentar la organización de la memoria.

### 2. Fundamentos y estado del arte

#### 2.1. Evaluación de calidad de imagen y calidad biométrica facial

- Introducir IQA y las perspectivas de fidelidad, calidad perceptual y calidad funcional.
- Distinguir evaluación subjetiva y objetiva y los métodos FR-IQA, RR-IQA y NR-IQA.
- Organizar 2.1 en conceptos generales, métodos con y sin referencia, y calidad biométrica y métodos especializados (2.1.3).
- Explicar la utilidad biométrica, las curvas de error frente a rechazo y las métricas necesarias para interpretar los resultados.
- Contextualizar la calidad perceptual facial con trabajos como DSL-FIQA.
- Describir los métodos especializados SER-FIQ, SDD-FIQA, FaceQAN, eDifFIQA y ViT-FIQA, y las limitaciones de las puntuaciones escalares.

#### 2.2. Modelos de visión-lenguaje: fundamentos y arquitecturas

- Explicar las representaciones visuales y textuales y los enfoques contrastivos, de fusión multimodal y generativos.
- Presentar CLIP, LLaVA y Qwen-VL como ejemplos.
- Distinguir zero-shot, few-shot in-context y fine-tuning, así como modelos generalistas, adaptados a caras y sistemas híbridos.

#### 2.3. Aplicación de los VLM a la evaluación de calidad de imagen facial

- Organizar los enfoques de evaluación de calidad mediante VLMs y contextualizar el survey de Zhang et al.
- Describir el mecanismo de CLIB-FIQA y su calibración de confianza; reservar sus resultados experimentales para 3.2.
- Presentar Q-Align como antecedente de calidad perceptual y delimitar su comparabilidad con FIQA biométrica.

### 3. Análisis de los VLM para la evaluación de calidad biométrica facial

#### 3.1. Métodos y enfoques representativos

- Analizar VLMs generalistas en zero-shot, con el estudio de Sarıtaş et al. como referencia central.
- Identificar la adaptación supervisada mediante CLIB-FIQA, remitiendo a su mecanismo en 2.3.
- Presentar los datasets y protocolos empleados en los estudios revisados.
- Examinar FaceOracle como sistema híbrido y comparar conceptualmente los enfoques.

#### 3.2. Capacidad para identificar degradaciones y estimar la calidad biométrica

- Comparar la utilidad biométrica mediante los resultados de reconocimiento publicados.
- Contrastar la evidencia de estimación zero-shot y adaptación supervisada, incorporando los resultados y la ablación de CLIB-FIQA sin comparar directamente cifras de protocolos diferentes.
- Analizar la sensibilidad a las condiciones de vigilancia y la detección de degradaciones.
- Identificar las condiciones de cada métrica, dataset y reconocedor antes de comparar cifras.

#### 3.3. Explicabilidad, robustez y limitaciones

- Distinguir consistencia interna, fidelidad visual y utilidad biométrica.
- Analizar sensibilidad al prompt, alucinaciones, coste y limitaciones de cada enfoque.
- Distinguir estabilidad de las puntuaciones absolutas y de la ordenación de imágenes.
- Examinar la evidencia relacionada de Sony et al. y Shahreza y Marcel, distinguiendo reconocimiento facial y FIQA.

#### 3.4. Discusión y perspectivas futuras

- Sintetizar la respuesta a la pregunta de investigación y los límites de la evidencia.
- Discutir adaptación a FIQA, sistemas híbridos, evaluación de explicaciones, privacidad y sesgos.
- Proponer como evaluación futura degradaciones controladas que permitan contrastar descripción, puntuación de calidad y rendimiento del reconocedor.
- Revisar este apartado tras completar y validar los fundamentos y el análisis.

### 4. Conclusiones

- Responder a la pregunta central a partir de la evidencia revisada.
- Resumir las aportaciones y limitaciones de los VLMs para estimar y explicar utilidad biométrica.
- Cerrar con la idea principal del trabajo, sin introducir resultados nuevos.

## Criterios de comparación

- Registrar las fuentes, versiones de los modelos, datasets, preprocesamiento, reconocedores y protocolos relevantes.
- Distinguir calidad perceptual, utilidad biométrica, consistencia y fidelidad de las explicaciones.
- Comparar cifras solo cuando sus protocolos sean compatibles; explicar las diferencias cuando no lo sean.
- Atribuir los resultados a sus publicaciones y separar de ellos las interpretaciones y perspectivas propias.
- Presentar las limitaciones y la falta de evidencia cuando corresponda, sin inventar resultados.

## Artículo de referencia

Sarıtaş, E., Onaran, E., Štruc, V. y Ekenel, H. K. (2026). *Employing Vision-Language Models for Face Image Quality Assessment*. IEEE International Conference on Automatic Face and Gesture Recognition (FG).

- Artículo: https://arxiv.org/abs/2605.17489
- Código: https://github.com/ThEnded32/VLM4FIQA

Este trabajo constituye el punto de partida, no la única fuente del proyecto. Compara VLMs generalistas con métodos FIQA especializados y estudia la utilidad biométrica, la detección de degradaciones, la consistencia de las explicaciones y la robustez frente a variaciones del prompt. Se ampliará la revisión con trabajos fundamentales y recientes para contextualizar y contrastar sus resultados.

## Directrices para colaboradores y agentes

- Mantener el foco en la calidad **biométrica facial**; la IQA general y los fundamentos de los VLMs sirven para contextualizar el problema.
- Respetar la estructura acordada y evitar desarrollar apartados ajenos al objetivo principal, como la detección de deepfakes o el reconocimiento de identidad como temas independientes.
- Priorizar artículos científicos originales, revisiones relevantes y documentación oficial de datasets y modelos. Registrar autores, año, publicación y DOI o enlace verificable.
- Distinguir entre calidad perceptual, utilidad biométrica, consistencia de las explicaciones y exactitud de las explicaciones: no son propiedades equivalentes.
- No inventar referencias, resultados ni experimentos. Indicar cuándo una afirmación procede de la literatura, cuándo es una interpretación y cuándo constituye una hipótesis o propuesta futura.
- Mantener una terminología coherente a lo largo del documento y definir las siglas en su primera aparición.
- Este planteamiento es una guía de contexto compartido para el repositorio. Podrá actualizarse conforme avance la revisión y se acuerde el índice definitivo con el profesor.
