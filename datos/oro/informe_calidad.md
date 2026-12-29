# Informe de calidad: capa oro

- **Ejecución**: `2026-11-11_3d7833cbef24`
- **Archivo origen**: `datos/raw/dataset_sucio.csv` (`1.508.088` bytes · SHA-256 `3d7833cbef247e2e…`)
- **Fecha de carga**: `2026-11-11` · **Fecha de exportación del origen**: `2026-09-01`
- **Validaciones**: Etapa 3 `97/97` ok · Etapa 7 `261/261` ok · Etapa 8 `cuarentena` + `mapa_duplicados` ok.

## 1. Flujo de filas por etapa

| etapa | entra | sale | diferencia | explicacion |
| --- | --- | --- | --- | --- |
| 1. Ingesta en crudo | 10004 | 10000 | -4 | 4 líneas que no son datos, en cuarentena (nivel fila) |
| 3. Validación de entrada | 10000 | 10000 | 0 | Lote aceptado (97/97 ok); 4 columnas renombradas |
| 4.1 Codificación (ftfy) | 10000 | 10000 | 0 | 222 celdas cambiadas (220 filas): 189 reparadas, 28 reconstruidas y 5 que conservan un � |
| 4.2 Normalización genérica | 10000 | 10000 | 0 | 5.020 celdas normalizadas + 1.373 nulos disfrazados |
| 4.3 Parseo y validación | 10000 | 10000 | 0 | 3.503 valores inválidos en cuarentena (3.058 filas); tipos finales |
| 5.1 Deduplicación exacta | 10000 | 10000 | 0 | 0 eliminadas (id_cliente es clave de negocio) |
| 5.2 Duplicados con Splink | 10000 | 10000 | 0 | 1.529 pares unidos → 8.560 clústeres (1.351 de 2–3 filas) |
| 6. Consolidación | 10000 | 8560 | -1440 | 1.440 filas fusionadas con otra (tipo splink en mapa_duplicados) |
| 7. Validación de salida | 8560 | 8560 | 0 | Salida aceptada (261/261 ok); publicada en datos/oro/ |
| 8. Salidas y auditoría | 8560 | 8560 | 0 | cuarentena (3.507) + mapa_duplicados (10.000) + informe + metadatos |

> Pendiente: el pie del archivo declara `9.998` registros y se leen `10.000` filas de datos. Ningún conteo del pipeline da `9.998`, así que la diferencia queda sin explicar.

## 2. Inválidos y correcciones por campo (etapa 4.3 / cuarentena)

Total en `datos/oro/cuarentena.parquet`: **3.507** entradas (**4** de nivel `fila` de la etapa 1 + **3.503** de nivel `valor` de la etapa 4.3, en **3.058** registros).

| campo | con_dato_4_2 | invalidos_4_3 | pct_inv | motivos | corregidos | correcciones |
| --- | --- | --- | --- | --- | --- | --- |
| telefono | 9742 | 1068 | 10.96 | numero_no_asignado (573), valor_de_relleno (244), numero_imposible (199), notacion_cientifica (52) | 150 | varios_numeros (112), quitar_decimal (38) |
| activo | 9836 | 889 | 9.04 | valor_ambiguo (889) | 0 | — |
| dni | 9721 | 481 | 4.95 | letra_incorrecta (349), faltan_cifras (132) | 0 | — |
| fecha_nac | 9729 | 406 | 4.17 | valor_de_relleno (146), fecha_invalida (135), fuera_de_rango (75), fecha_incompleta (50) | 408 | siglo_inferido (376), serial_excel (32) |
| importe_total | 9793 | 301 | 3.07 | importe_negativo (301) | 0 | — |
| email | 9688 | 249 | 2.57 | valor_de_relleno (85), sin_tld (45), caracter_invalido (42), sin_arroba (41), sin_dominio (36) | 587 | dominio_corregido (359), varios_emails (152), arroba_doble (38), coma_por_arroba (38) |
| codigo_postal | 9957 | 101 | 1.01 | valor_de_relleno (101) | 1100 | cero_inicial (1100) |
| nombre | 10000 | 5 | 0.05 | letra_perdida (5) | 1596 | mayusculas_unificadas (1501), nombre_apellido_intercambiados (74), mayusculas_unificadas; nombre_apellido_intercambiados (19), mojibake_tardio (1) |
| apellido | 10000 | 3 | 0.03 | letra_perdida (3) | 849 | mayusculas_unificadas (756), nombre_apellido_intercambiados (87), mayusculas_unificadas; nombre_apellido_intercambiados (6) |
| ciudad | 9814 | 0 | 0.0 | — | 497 | ciudad_variante (497) |
| direccion | 10000 | 0 | 0.0 | — | 0 | — |
| fecha_alta | 9804 | 0 | 0.0 | — | 0 | — |
| fuente | 10000 | 0 | 0.0 | — | 0 | — |

La columna `correcciones` muestra las cuatro combinaciones más frecuentes de cada campo.

## 3. Perfil antes (bronce, etapa 2) y después (oro, etapa 7)

| columna | ausente_bronce_% | nulo_oro_% | distintos_bronce | distintos_oro | patrones_bronce | patrones_oro | anomalias_bronce | anomalias_oro |
| --- | --- | --- | --- | --- | --- | --- | --- | --- |
| id_cliente | 0.0 | 0.0 | 10000 | 8560 | 1 | 1 | 0 | 0 |
| nombre | 0.0 | 0.06 | 4944 | 3045 | 203 | 12 | 1586 | 0 |
| apellido | 0.0 | 0.04 | 3459 | 2219 | 109 | 5 | 676 | 0 |
| telefono | 5.02 | 12.42 | 8990 | 7497 | 121 | 2 | 487 | 0 |
| email | 3.87 | 4.88 | 8956 | 8133 | 210 | 5 | 1013 | 0 |
| fecha_nac | 4.14 | 5.92 | 8522 | 6837 | 116 | 1 | 463 | 0 |
| ciudad | 1.85 | 1.54 | 261 | 20 | 57 | 2 | 642 | 0 |
| codigo_postal | 1.44 | 1.13 | 7188 | 6871 | 2 | 1 | 0 | 0 |
| dni | 2.79 | 6.81 | 8904 | 7977 | 16 | 1 | 0 | 0 |
| direccion | 0.0 | 0.0 | 9457 | 8306 | 40 | 1 | 86 | 0 |
| fecha_alta | 1.96 | 1.68 | 7542 | 6492 | 2 | 1 | 0 | 0 |
| importe_total | 2.07 | 4.74 | 9008 | 8145 | 26 | 5 | 0 | 0 |
| activo | 1.64 | 9.12 | 18 | 2 | 12 | 2 | 0 | 0 |
| fuente | 0.0 | 0.0 | 8 | 5 | 7 | 4 | 119 | 0 |

- Anomalías de escritura (`\t`, `\xa0`, `\u200b`, `\n`, bordes, dobles espacios): **5.072 → 0**.
- Conflictos residuales marcados en `clientes.parquet`: `conflicto_cp_ciudad` **25** (0,30 % de 8.332 comparables, umbral ≤ 1,0 %); `conflicto_alta_nac` **108** (1,36 % de 7.953 comparables, umbral ≤ 2,0 %).

## 4. Almacenamiento: CSV frente a Parquet

Sobre exactamente el mismo contenido (`clientes`, 8.560 × 56), Parquet ocupa **599.613** bytes frente a **5.454.500** bytes en CSV (ahorro del **89 %**), conservando tipos (`Date`, `Decimal(12,2)`, `Boolean`, `List(String)`).

- `datos/plata/dataset_sucio_4_4_match.parquet` (462.314 bytes) se conserva en plata para poder auditar las comparaciones de Splink.
