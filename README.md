# Regresión logística condicional vs regresión de Cox

Este repositorio muestra, con ejemplos reproducibles en R, la relación entre:

- Regresión logística condicional (`clogit`)
- Regresión de riesgos proporcionales de Cox (`coxph`)

El material principal explica cuándo usar cada enfoque y demuestra su equivalencia matemática en un caso específico.

## Objetivo

Comparar ambos modelos desde una perspectiva práctica y didáctica:

- Cuándo se usa cada uno.
- Qué modela cada técnica.
- Por qué `clogit()` del paquete `survival` está implementado sobre el motor de `coxph()`.
- Demostración con simulación de datos y ajuste de modelos.

## Contenido del repositorio

- `reg condicional vs reg cox.Rmd`: documento fuente con explicación teórica y código en R.
- `reg-condicional-vs-reg-cox.html`: versión HTML renderizada del análisis.
- `README.md`: descripción del proyecto.

## Requisitos

- R (recomendado 4.2 o superior)
- Paquetes de R:
  - `survival`
  - `rmarkdown` (para renderizar)

Instalación rápida de paquetes en R:

```r
install.packages(c("survival", "rmarkdown"))
```

## Cómo ejecutar

1. Abrir el archivo `reg condicional vs reg cox.Rmd` en RStudio o VS Code.
2. Ejecutar los chunks para reproducir los resultados.
3. Renderizar el informe (opcional) para regenerar salidas HTML/PDF.

Renderizado desde consola de R:

```r
rmarkdown::render("reg condicional vs reg cox.Rmd", output_format = "html_document")
```

Para PDF (requiere distribución LaTeX instalada):

```r
rmarkdown::render("reg condicional vs reg cox.Rmd", output_format = "pdf_document")
```

## Idea clave del análisis

- `clogit()` se usa en estudios emparejados (casos-controles).
- `coxph()` se usa en análisis de supervivencia con tiempo y censura.
- Si se construye un tiempo constante para todos los sujetos y se usan estratos adecuados, ambos enfoques producen el mismo estimador en el escenario equivalente.

## Autor

Jesús F García Gavilán
