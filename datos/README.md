# Datos del proyecto

Datos de las tres piezas del proyecto (historias 2, 4 y 5). Cada cifra que aparece en las piezas debe poder rastrearse hasta una fila de estos CSV y, desde ahí, hasta su fuente en `csv/fuentes.csv`.

Los datos están en formato tidy (una observación por fila), en la carpeta `csv/`.

## Archivos

- `envejecimiento_provincias.csv` — grado de envejecimiento (% de población de 60 años o más) por provincia, serie completa 2017-2024 de la tabla 3 del informe de la ONEI, más la media nacional de 2015 y 2024. Nota del informe: a partir de 2021 los datos corresponden a la población efectiva.
- `poblacion_serie.csv` — población al cierre de 2016, 2020, 2023 y 2024, con el tipo de población declarado en cada fila (residente o efectiva). No mezclar ambos tipos sin avisar.
- `demografia_2024.csv` — nacimientos, defunciones, fecundidad, dependencia y extremos municipales.
- `turismo_visitantes.csv` y `turismo_extra.csv` — serie de visitantes y datos de mercados emisores.
- `mipymes.csv` — conteos del registro del MEP, distribución sectorial, empleo y perfil de los socios.
- `fuentes.csv` — registro de fuentes con institución, documento, año, URL cuando existe y fecha de consulta.

## Convenciones

- Los CSV usan punto decimal (formato legible por máquina). En los textos de las piezas se escribe con coma, como corresponde en español.
- Los valores calculados por la autora (porcentajes de caída, restos hasta 100, diferencias) llevan la nota «cálculo de la autora» en la fila correspondiente.
- Fecha de corte de esta base: 2026-11-20.
