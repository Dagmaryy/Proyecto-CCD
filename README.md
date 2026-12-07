# Un país que cambia — Proyecto CCD

Proyecto transmedia de Comunicación en Ciencia de Datos, basado en las cinco historias de [Dagmaryy/Un-pais-que-cambia](https://github.com/Dagmaryy/Un-pais-que-cambia).

**Web del proyecto:** https://dagmaryy.github.io/Proyecto-CCD/

## El mundo

Un país que cambia de motor: el país envejece, el motor viejo se apaga y un motor nuevo arranca.

La pregunta que queda sin respuesta: ¿alcanzará el auge a cubrir la caída?

El dato que cruza las tres piezas: en 2024 nacieron 71.358 personas y murieron 128.098; llegaron 2,2 millones de visitantes internacionales; y en marzo de 2025 había 9.550 mipymes abiertas.

## Las piezas

| Pieza | Formato | Historia | Qué aporta |
|---|---|---|---|
| 1. Los que no nacen y los que envejecen | Web interactiva | Historia 2 | La balanza de nacimientos y defunciones, el mapa del envejecimiento por provincias y la cuenta en tu propia familia. |
| 2. El turismo en Cuba, con cifras | Tarjetas | Historia 5 | La caída del turismo: de 4,6 millones de visitantes en 2018 a 2,2 millones en 2024, los que sí vienen y lo que se pierde con cada avión vacío. |
| 3. Los que se quedaron y emprendieron | Reel (Instagram) | Historia 4 | El auge de las mipymes: de 0 en septiembre de 2021 a 9.550 en marzo de 2025, con 262.000 trabajadores y 183.000 puestos nuevos. |

El [mapa del mundo](piezas/mapa-del-mundo.html) es el esquema que une las piezas, no una pieza más.

- Pieza 1: [piezas/web-envejecimiento.html](piezas/web-envejecimiento.html)
- Pieza 2: [piezas/tarjetas-turismo.html](piezas/tarjetas-turismo.html)
- Pieza 3: [Reel en Instagram](https://www.instagram.com/reel/DglqzrmSPk9/)

## Documentos

- [Informe de Resultados de Campaña](Informe_Resultados_Campana_Un_pais_que_cambia.pdf): qué pasó con las piezas publicadas, con las cifras reales de Instagram del 4 al 7 de diciembre de 2026.

## Estructura del repositorio

```
├── README.md
├── index.html
├── Informe_Resultados_Campana_Un_pais_que_cambia.pdf
├── datos/
│   ├── README.md
│   └── csv/
├── piezas/
│   ├── web-envejecimiento.html
│   ├── tarjetas-turismo.html
│   └── mapa-del-mundo.html
└── archivados/
```

Las piezas del proyecto transmedia anterior, basado en el Proyecto ICD (mercado de vehículos ligeros en La Habana: 1,200 anuncios de Revolico y 30 entrevistas, sep.–oct. 2026), están archivadas sin cambios en la carpeta [`archivados/`](archivados/).

## Fuentes

Los datos en formato CSV están en la carpeta [`datos/`](datos/), con su registro de fuentes en [`datos/csv/fuentes.csv`](datos/csv/fuentes.csv).

- ONEI, Anuario Demográfico de Cuba 2024.
- ONEI, *El envejecimiento de la población. Cuba y sus territorios 2024*.
- ONEI, componentes del cambio poblacional y población efectiva 2024.
- ONEI / CEPDE, estudios sobre fecundidad y dinámica demográfica.
- ONEI, estadísticas de turismo y llegada de visitantes internacionales (2018–2024).
- Agencia EFE, balance turístico de Cuba en 2024.
- Ministerio de Turismo, mercados emisores 2024.
- MEP, registro de mipymes (dic. 2024 y mar. 2025).
- ONEI, distribución sectorial y empleo de los nuevos actores económicos.
- Límites provinciales: GeoJSON abierto de Covid19CubaData.

## Limitaciones

- Las tres piezas cubren las historias 2, 4 y 5. Las historias 1 (mujeres en la ciencia) y 3 (emigración) no entran en estas piezas.
- La web no tiene analítica instalada, así que no hay cifras de visitas que reportar.
- El alcance de la campaña fue pequeño: del 4 al 7 de diciembre de 2026, el reel tuvo 189 visualizaciones y las tarjetas 57 en Instagram.
- El afiche no se realizó por falta de tiempo.

## Autora

Dagmary Pérez Aguiar — Ciencia de Datos, MATCOM, Universidad de La Habana.
