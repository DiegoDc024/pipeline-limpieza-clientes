# Pipeline de limpieza de clientes

Este proyecto limpia una exportación de clientes en CSV que trae los problemas habituales: teléfonos con 121 patrones distintos (`999-999-999`, `+99 999 999 999`…), fechas en varios formatos, tildes rotas por la codificación, textos como `N/A` o `desconocido` en lugar de un vacío y personas repetidas con datos que no coinciden. El resultado es una tabla con una fila por persona, validada, en la que se puede seguir cada valor hasta la línea del archivo de la que salió.

Todos los datos son sintéticos. Los nombres, DNI, teléfonos y correos son inventados, y el «sistema CRM» que firma el pie del archivo es parte del dataset. Algunos tienen un formato válido y podrían coincidir por casualidad con los de alguien real: no deben usarse para contactar con nadie.

| | Archivo original | Datos limpios |
| --- | --- | --- |
| Filas | 10.000 | 8.560 |
| Celdas con espacios sobrantes, saltos de línea o caracteres invisibles | 5.072 | 0 |
| Patrones distintos en el teléfono | 121 | 2 |
| Patrones distintos en la fecha de nacimiento | 116 | 1 |
| Valores distintos en la ciudad | 261 | 20 |
| Registros sin teléfono | 5,02 % | 12,42 % |

Las 1.440 filas de diferencia se fusionaron con otra de la misma persona. El porcentaje sin teléfono empeora porque los números inválidos dejan de contar como dato. Los valores inválidos no se pierden: los 3.503 están en `cuarentena.parquet`, con el motivo y el texto original. El resto de cifras está en el [informe de calidad](datos/oro/informe_calidad.md).

## Recorrido

Uso Polars para transformar, DuckDB para leer los CSV y consultar con SQL, Pandera para validar y Splink para encontrar duplicados. Cada etapa parte de lo que dejaron las anteriores, y los datos pasan por tres capas: bronce (tal como llegaron), plata (limpios) y oro (los que se entregan).

| Etapa | Qué hace |
| --- | --- |
| [1. Ingesta](notebooks/etapa_1_ingesta.ipynb) | Copia el CSV con todas las columnas como texto y aparta 4 líneas que no son registros |
| [2. Perfilado](notebooks/etapa_2_perfilado.ipynb) | Mide nulos, patrones y duplicados, y elige 14 filas centinela para seguirlas hasta el final |
| [3. Validación de entrada](notebooks/etapa_3_validacion.ipynb) | Decide si el archivo tiene la estructura esperada |
| [4.1. Codificación](notebooks/etapa_4_1_codificacion.ipynb) y [4.2. Normalización](notebooks/etapa_4_2_normalizacion.ipynb) | Reparan las tildes rotas (mojibake), quitan espacios sobrantes y caracteres invisibles, y pasan a nulo textos como `N/A` |
| 4.3. Parseo: [códigos](notebooks/etapa_4_3a_codigos.ipynb), [fecha](notebooks/etapa_4_3b_fecha_nac.ipynb), [teléfono](notebooks/etapa_4_3c_telefono.ipynb), [email](notebooks/etapa_4_3d_email.ipynb), [texto](notebooks/etapa_4_3e_texto.ipynb) y [cruces](notebooks/etapa_4_3f_cruces.ipynb) | Convierte cada campo a su tipo, lo valida y anota por qué se descarta o se corrige un valor |
| [4.4. Claves de matching](notebooks/etapa_4_4_matching.ipynb) | Prepara columnas auxiliares para comparar registros |
| 5. Duplicados: [exactos](notebooks/etapa_5_1_dedup_exacta.ipynb), [modelo](notebooks/etapa_5_2a_modelo.ipynb) y [clústeres](notebooks/etapa_5_2b_clusters.ipynb) | Agrupa las filas que son de la misma persona |
| [6. Consolidación](notebooks/etapa_6_consolidacion.ipynb) | Deja un registro por persona, eligiendo el mejor valor de cada campo |
| [7. Validación de salida](notebooks/etapa_7_validacion.ipynb) | Pasa 261 comprobaciones y publica en la capa oro |
| [8. Salidas](notebooks/etapa_8_salidas.ipynb) | Genera la cuarentena, el mapa de duplicados, el informe y los metadatos |

Los catálogos y los umbrales de decisión están en `config/`, fuera del código. En [docs/decisiones.md](docs/decisiones.md) explico las reglas más discutibles y el motivo de cada una.

## Qué hay en `datos/oro/`

| Archivo | Contenido |
| --- | --- |
| `clientes.parquet` | Una fila por persona (8.560 × 56). Cada campo indica de qué registro salió y qué regla lo eligió |
| `clientes_valores.parquet` | Todos los `id_cliente` de cada persona, con sus teléfonos y emails válidos |
| `cuarentena.parquet` | Las 4 líneas apartadas en la ingesta y los 3.503 valores inválidos |
| `mapa_duplicados.parquet` | En qué persona terminó cada una de las 10.000 filas |
| `informe_calidad.md`, `metadatos_ejecucion.json` | Cifras de la ejecución, versiones y SHA-256 |

El archivo original está en `datos/raw/`, y en `registro/` hay varios CSV con comprobaciones, cambios y pares de duplicados de distintas etapas.

## Cómo ejecutarlo

Lo he ejecutado con Python 3.14.7 en Windows; no lo he probado en otros sistemas ni versiones. Desde la raíz del proyecto, en PowerShell:

```powershell
python -m venv .venv
.venv\Scripts\Activate.ps1
pip install -r requirements.txt

foreach ($n in Get-ChildItem notebooks\etapa_*.ipynb -Exclude etapa_2_informe.ipynb | Sort-Object Name) {
    jupyter nbconvert --to notebook --execute --inplace $n.FullName
    if ($LASTEXITCODE -ne 0) { break }
}
```

En bash, el entorno se activa con `source .venv/bin/activate` (`.venv/Scripts/activate` en Windows) y el bucle equivalente es:

```bash
for n in notebooks/etapa_*.ipynb; do
    case "$n" in *informe*) continue ;; esac
    jupyter nbconvert --to notebook --execute --inplace "$n" || break
done
```

Tarda unos cuatro minutos y medio, y casi la mitad se va en la etapa 5.2a, que entrena el modelo de Splink. `etapa_2_informe` es opcional y queda fuera del bucle porque necesita `fg-data-profiling` y una versión de pandas anterior a la 3, en un entorno aparte.

Las capas bronce y plata no están en el repositorio y se generan al ejecutar, igual que los informes HTML de Splink, que van a `registro/`. Tampoco está `clientes_oro.duckdb`, una base con vistas sobre los Parquet que crea la etapa 8: guarda rutas absolutas y solo sirve en el equipo donde se genera.

## Limitaciones

No hay una medida independiente de la precisión del modelo de duplicados, porque los pares de prueba se etiquetaron con una regla que mira campos que el modelo ya usa. Además, varios catálogos y algunas cifras del informe están escritos para este archivo. El detalle está en [las limitaciones](docs/decisiones.md#limitaciones).
