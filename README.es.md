# Práctica 3: Trabajo de investigación

[English version](README.md)
![Neural network](assets/cover.webp)

La realización de esta práctica será en **grupos de 3 o 4 estudiantes**.

Para completar esta práctica evaluable será necesario desarrollar una implementación utilizando uno de los datasets indicados al final del documento, dependiendo del tipo de aplicación que se pretenda realizar.

## Enfoques posibles

Se deberá elegir **uno** de los siguientes enfoques:

- Implementación de **una** de las redes propuestas en los **últimos 7 años** (pueden haber sido mencionadas en clase).
- Utilización de **transfer learning** con **3 redes distintas** propuestas en los **últimos 5 años**.

## Uso de código de terceros

- Se puede utilizar código de terceros (esto **NO** incluye LLMs).
- **No** se puede emplear código de proyectos que utilicen directamente el dataset elegido (esto será **penalizado**).
- Se recomienda citar adecuadamente cualquier fuente de código utilizada.

## Entregables

En ambos enfoques será necesaria la entrega de:

1. **Código** utilizado.
2. **Memoria** que incluya:
   - Información sobre el tema elegido.
   - El desarrollo.
   - La comparación de resultados entre los modelos seleccionados, si corresponde, o simplemente la presentación de resultados.
3. **Diapositivas** en formato `.pptx` o `.pdf` (en una entrega previa) para la presentación presencial en clase.

## Presentación

- Duración: **4 minutos por miembro del equipo**, más **5 minutos adicionales** para preguntas.
- Se valorará individualmente: el dominio del tema, la claridad de las explicaciones y el control del tiempo por parte de cada integrante.

## Evaluación

| Parte | Puntos | Tipo | Peso en la nota final de la asignatura | Apartado |
|-------|:------:|------|:--------------------------------------:|----------|
| Presentación | 4 | Individual | 10 % | Participación en clase |
| Código y memoria | 6 | Grupal | 15 % | Prácticas y trabajos |

## Datasets para la implementación

| Tarea | Tema | Dataset |
|-------|------|---------|
| Clasificación | Acciones humanas | CRCV (Center for Research in Computer Vision, University of Central Florida, ucf.edu) |
| Segmentación | Diagnóstico médico 3D (**seleccionar solo un tipo de tumor**) | Medical Segmentation Decathlon |
| Detección y clasificación | Diferentes temáticas | Dark Image Dataset |
| Generación | Videojuegos | Downloads – Pokédex (veekun) |

> Todos los datasets vienen etiquetados.

# Instalación
- Descargar el código fuente del repositorio.
- Descagar el dataset (https://drive.google.com/file/d/1BHmPgu8EsHoFDDkMGLVoXIlCth2dW6Yx/view) y colocarlo en el mismo directorio que el archivo **main.py**
- (Recomendado) crear un entorno virtual.
- Instalar las dependencias, listadas en el documento **"requirements.txt"** ($$ pip install -r "requirements.txt")