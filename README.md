# TFG – Business Analytics

## Aprendizaje activo para la clasificación de vulnerabilidades informáticas: eficiencia del etiquetado y generalización temporal

Universidad Francisco de Vitoria – Curso 2026–2027.

## Objetivo del repositorio

Este repositorio contiene muestras de las bases de datos reales que se utilizarán para desarrollar el Trabajo Fin de Grado.

## Archivos disponibles

| Archivo | Contenido | Registros |
|---|---|---:|
| CVE_2022_2023.csv | Vulnerabilidades publicadas en 2022 y 2023 | 100 |
| CVE_2024.csv | Vulnerabilidades publicadas en 2024 | 100 |
| CVE_2025.csv | Vulnerabilidades publicadas en 2025 | 100 |
| MITRE_CWE_4.13.csv | Categorías de debilidades y sus definiciones | 90 |

## Fuentes originales

- [CVE List – Archivo histórico de 2023](https://github.com/CVEProject/cvelistV5/releases/tag/cve_2023-12-31_0000Z)
- [CVE List – Archivo histórico de 2024](https://github.com/CVEProject/cvelistV5/releases/tag/cve_2024-12-31_0000Z)
- [CVE List – Archivo histórico del 31/12/2025](https://github.com/CVEProject/cvelistV5/releases/tag/cve_2025-12-31_0000Z)
- [MITRE CWE – Versión 4.13](https://cwe.mitre.org/data/xml/cwec_v4.13.xml.zip)

Los datos correspondientes al cierre de 2026 se descargarán en enero de 2027.

## Variables de las muestras CVE

- **cve_id:** identificador único de la vulnerabilidad.
- **date_published:** fecha de publicación.
- **description_en:** descripción de la vulnerabilidad en inglés.
- **cwe_cna:** categoría CWE asignada originalmente.
- **cna_source:** organización responsable del registro.

## Preparación de las muestras

Las muestras se han extraído mediante Python en Google Colab, utilizando una selección aleatoria reproducible con semilla 42. Se han seleccionado registros publicados oficialmente, con descripciones en inglés de al menos 50 caracteres y un único código CWE numérico.

Las muestras conservan las descripciones y etiquetas originales. No se han utilizado datos sintéticos ni etiquetas generadas mediante inteligencia artificial.

Se ha identificado un código, CWE-264, sin correspondencia entre las debilidades individuales extraídas del catálogo MITRE CWE 4.13.

Estas muestras tienen carácter preliminar. La limpieza, integración y selección definitiva de los datos se realizarán durante el desarrollo del TFG.

## Condiciones de uso de los datos

Los datos proceden de CVE Program y MITRE CWE y están sujetos a sus respectivas condiciones de uso:

- [Condiciones de uso de CVE](https://cveproject.github.io/docs/terms.html)
- [Condiciones de uso de CWE](https://cwe.mitre.org/about/termsofuse.html)
