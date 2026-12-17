# Memoria

Memoria de revisión narrativa basada en `../Contexto/Planteamiento.md` y adaptada de `../Plantilla_Latex/tfg.tex`.

Abre la carpeta del repositorio en VS Code y `memoria.tex` como documento principal en LaTeX Workshop. Los archivos de `secciones/` contienen la introducción, los fundamentos, el análisis y las conclusiones, junto con el resumen. El cierre está redactado y continúan pendientes las decisiones de auditoría registradas en `../Revision/decisiones-auditoria.json`. Los datos de autor, profesor y curso se editan en `configuracion.tex`.

Se conserva la identidad visual de la plantilla (logo, portada, colores de enlaces, geometría y estilo IEEE de bibliografía), adaptando la clase `report` a `article` para la extensión prevista de unas 15 páginas. Se eliminan los ejemplos de TFG, agradecimientos, apéndices y páginas en blanco. La extensión de este borrador no representa la memoria final.

## Compilación

Desde esta carpeta, con una distribución LaTeX instalada:

Las extensiones de VS Code no incluyen el compilador: se necesita MiKTeX o TeX Live. Tras instalarlo, reinicia VS Code para que reconozca el nuevo `PATH`. La configuración compartida en `../.vscode/settings.json` usa PDFLaTeX directamente, sin requerir Perl o latexmk. En LaTeX Workshop, selecciona la receta `PDFLaTeX (borrador sin citas)`; cuando haya citas, selecciona `PDFLaTeX y BibTeX (con citas)`.

```powershell
pdflatex -interaction=nonstopmode -halt-on-error memoria.tex
pdflatex -interaction=nonstopmode -halt-on-error memoria.tex
```

Cuando se añadan referencias y citas a `bibliografia.bib`, ejecutar:

```powershell
pdflatex -interaction=nonstopmode -halt-on-error memoria.tex
bibtex memoria
pdflatex -interaction=nonstopmode -halt-on-error memoria.tex
pdflatex -interaction=nonstopmode -halt-on-error memoria.tex
```

La [revisión manual de citas](../Revision/verificacion-citas-a16.md) registra el respaldo de cada afirmación, los metadatos y la versión consultada. De las 28 referencias citadas, 25 se han contrastado leyendo los pasajes pertinentes de textos completos disponibles; Hsu, Estrada-Real e ISO tienen acceso parcial, detallado en el informe. Esto no equivale a una lectura íntegra de todas las publicaciones. Las cuatro entradas no citadas se conservan como material de trabajo. El [registro JSON](../Revision/verificacion-citas-a16.json) permite localizar cada cita y sus incidencias pendientes.

Los recursos necesarios están copiados en esta carpeta: la memoria no depende de la carpeta ignorada `Plantilla_Latex`. La licencia de la plantilla se conserva en `LICENSE-plantilla.txt`.
