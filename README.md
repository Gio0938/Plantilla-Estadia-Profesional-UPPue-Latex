# 📄 Plantilla Oficial en LaTeX: Proyecto de Estadía Profesional (UPPuebla)

Repositorio que contiene la plantilla base modular en **LaTeX** y la guía de estructura documental para la elaboración del reporte de **Estadía Profesional** de la carrera de **Ingeniería en Tecnologías de la Información** de la **Universidad Politécnica de Puebla (UPPuebla)**.

## 🎯 Propósito del Repositorio

Proporcionar a los estudiantes próximos a realizar su estadía profesional un formato estandarizado en **LaTeX** que cumpla con los lineamientos académicos, metodológicos y de presentación exigidos por la universidad, facilitando la gestión automática de índices, citas y formato tipográfico mediante una estructura organizada en múltiples archivos `.tex`.

* **Institución:** Universidad Politécnica de Puebla (Juan C. Bonilla, Puebla, México).
* **Programa Educativo:** Ingeniería en Tecnologías de la Información.
* **Área temática del CONACYT:** VII - Ingenierías y tecnologías.

## 📁 Estructura de Archivos del Proyecto (LaTeX)

La plantilla está dividida de forma modular en carpetas y archivos `.tex` para separar la configuración, los elementos preliminares y los capítulos del reporte. Todos se integran en el archivo principal `main.tex`:

```text
📦 plantilla-estadia-uppuebla/
├── 📄 main.tex                      # Archivo principal (ensambla toda la estructura del documento)
├── 📄 preambulo.tex                 # Configuración de paquetes, márgenes, fuentes y estilos
├── 📄 references.bib                # Base de datos BibTeX con las referencias bibliográficas
├── 🖼️ logo.png                      # Logotipo institucional de la UPPuebla
├── 📂 figuras/                      # Carpeta para almacenar todas las imágenes, diagramas y capturas
├── 📂 secciones/                    # Elementos preliminares y finales del documento
│   ├── 📄 portada.tex               # Diseño de la portada oficial y datos institucionales
│   ├── 📄 resumen.tex               # Apartado para el resumen ejecutivo
│   ├── 📄 indice.tex                # Configuración del índice general
│   ├── 📄 indice_figuras.tex        # Configuración del índice de figuras
│   ├── 📄 indice_tablas.tex         # Configuración del índice de tablas
│   └── 📄 contraportada.tex          # Contraportada institucional y licencia Creative Commons
└── 📂 capitulos/                    # Contenido principal dividido por capítulos
    ├── 📄 01_introduccion.tex       # Problema, justificación, objetivo general y específicos
    ├── 📄 02_metodologia.tex        # Metodología empleada y herramientas tecnológicas
    ├── 📄 03_resultados.tex         # Evidencia y resultados por cada etapa
    ├── 📄 04_conclusiones.tex       # Hallazgos, cumplimiento de objetivos y recomendaciones
    ├── 📄 05_anexos.tex             # Documentos sustentatorios y código fuente (opcional)
    └── 📄 06_referencias.tex        # Apartado de impresión de referencias bibliográficas
```

*(Nota: Si necesitas omitir algún apartado opcional como los anexos, basta con comentar la línea correspondiente a `capitulos/05_anexos` dentro de `main.tex`).*

## 🗂️ Contenido del Documento

El reporte generado consta de las siguientes secciones obligatorias y opcionales:

1. **Portada Oficial (`secciones/portada.tex`):** Incluye logotipos institucionales, título del proyecto, área CONACYT, datos del estudiante, asesores (técnico y académico), ubicación y fecha de término de cuatrimestre.
2. **Resumen (`secciones/resumen.tex`):** Síntesis ejecutiva del trabajo (máximo 3,000 palabras / 1 página recomendada). *Se redacta al finalizar el proyecto.*
3. **Índices (`secciones/indice*.tex`):**
   * Índice general (con capítulos y subsecciones).
   * Índice de figuras (numeración independiente).
   * Índice de tablas (numeración independiente).
4. **Capítulo 1. Introducción (`capitulos/01_introduccion.tex`):**
   * *1.1. Descripción del problema o necesidad.*
   * *1.2. Justificación* (respondiendo a preguntas clave sobre impacto, relevancia y herramientas).
   * *1.3. Objetivo General y Específicos* (redactados con verbos operativos y criterios medibles).
5. **Capítulo 2. Metodología y herramientas (`capitulos/02_metodologia.tex`):**
   * *2.1. Metodología empleada* (fundamentación teórica y fases).
   * *2.2. Herramientas tecnológicas* (características, ventajas, desventajas y justificación de uso).
6. **Capítulo 3. Resultados (`capitulos/03_resultados.tex`):** Evidencia detallada del cumplimiento de cada etapa planteada en la metodología, apoyada con imágenes y capturas.
7. **Capítulo 4. Conclusiones y recomendaciones (`capitulos/04_conclusiones.tex`):** Hallazgos principales, validación del cumplimiento de objetivos, aportación a la empresa/sociedad y recomendaciones para trabajos futuros.
8. **Capítulo 5. Anexos (`capitulos/05_anexos.tex`) *(Opcional)*:** Documentos sustentatorios numerados por letras (A, B, C...). *Nota: El código fuente incluido aquí debe ir en fuente Courier New (o equivalente monoespaciada) tamaño 8 o 10.*
9. **Capítulo 6. Referencias bibliográficas (`capitulos/06_referencias.tex` y `references.bib`):** Fuentes consultadas bajo los criterios de formato de la universidad.
10. **Contraportada (`secciones/contraportada.tex`):** Cierre institucional con datos del proyecto y aviso de licencia Creative Commons.

## 📋 Lineamientos y Reglas Importantes

Al utilizar esta plantilla, toma en cuenta las siguientes restricciones establecidas en el documento:

* **Fuentes Bibliográficas:** No se aceptarán trabajos que contengan **más del 50% de referencias de internet**. La mayoría de las citas deben provenir de libros o artículos científicos (aunque sean consultados en formato electrónico).
* **Formato de Código en Anexos:** Si se incluye código en `05_anexos.tex`, debe formatearse estrictamente con letra **Courier New** (o monoespaciada) en tamaño **8 o 10 puntos**.
* **Uso de Secciones Opcionales:** Si el proyecto no requiere el apartado de *Anexos*, este deberá comentarse en `main.tex` para que no aparezca en el índice general.

## 🚀 Cómo usar esta plantilla (LaTeX en Overleaf)

1. Descarga este repositorio como un archivo `.zip` (botón **Code** > **Download ZIP**).
2. Inicia sesión en [Overleaf](https://www.overleaf.com/).
3. Haz clic en **New Project** > **Upload Project** y selecciona el archivo `.zip` descargado.
4. Edita `secciones/portada.tex` y `secciones/contraportada.tex` con tus datos personales, título del proyecto y nombres de tus asesores.
5. Redacta el contenido de cada capítulo en los archivos correspondientes dentro de la carpeta `capitulos/` y guarda tus imágenes dentro de `figuras/`.
6. Agrega tus fuentes bibliográficas en `references.bib`.
7. Asegúrate de tener seleccionado `main.tex` como documento principal en Overleaf y haz clic en **Recompile** (usando el compilador `pdfLaTeX`).

### 📑 Generación Automática de Índices

La plantilla ya incluye los archivos y comandos configurados dentro de la carpeta `secciones/` para que los tres índices se generen y actualicen automáticamente al compilar en Overleaf:

* **Índice General (`secciones/indice.tex`):** Utiliza `\tableofcontents`. Se alimenta automáticamente cada vez que utilizas comandos de jerarquía como `\chapter{...}`, `\section{...}` y `\subsection{...}` dentro de los archivos en `capitulos/`. *(Si deseas que una sección no aparezca en el índice, agrega un asterisco, por ejemplo: `\chapter*{Resumen}`)*.
* **Índice de Figuras (`secciones/indice_figuras.tex`):** Utiliza `\listoffigures`. Para que una imagen guardada en `figuras/` aparezca listada con su número de página, debes insertarla dentro de un entorno `figure` y asignarle un título usando `\caption{Descripción de la figura}`.
* **Índice de Tablas (`secciones/indice_tablas.tex`):** Utiliza `\listoftables`. Toda tabla incluida dentro de un entorno `table` que cuente con su respectivo `\caption{Descripción de la tabla}` se agregará automáticamente.

> **Nota:** Overleaf ejecuta múltiples pasadas de compilación de forma automática, por lo que la numeración de páginas en los índices siempre se mantendrá sincronizada tras hacer clic en **Recompile**.

## 📄 Licencia

Este documento y la plantilla asociada se distribuyen bajo los términos de la **Licencia 2.5 Creative Commons (CC-BY-NC-ND 2.5 MX)** — *Atribución-NoComercial-SinDerivadas 2.5 México*.
