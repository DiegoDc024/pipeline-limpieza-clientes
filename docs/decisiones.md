# Decisiones del proyecto

Las cifras de este documento son de la ejecución publicada en el repositorio. Las listas, los catálogos y los umbrales que se citan están en `config/`.

## El archivo de entrada

El CSV son dos exportaciones pegadas una detrás de otra, de 5.000 registros cada una. La cabecera se repite en la línea 5.048 y al final hay un pie de tres líneas: una vacía, un total y la fecha de exportación. Ninguna de las cuatro es un registro y todas van a la cuarentena.

Contar líneas no sirve para contar registros, porque en 86 hay un salto de línea dentro de la dirección. Por eso la etapa 1 los cuenta recorriendo los bytes del archivo y respetando las comillas. Salen 10.004 sin la primera cabecera, los mismos que DuckDB lee o rechaza. Quitadas las cuatro líneas, quedan 10.000 filas.

## Problemas y reglas

| Problema | Regla | Alcance |
| --- | --- | --- |
| Tildes y eñes rotas (`CerdÃ¡n`) | ftfy, solo en los valores con síntomas, y reconstrucción de la letra perdida cuando hay una única opción | 222 celdas |
| Espacios sobrantes, saltos de línea, caracteres invisibles y tildes sueltas (forma NFD) | Se normalizan sin tocar las mayúsculas ni la ortografía | 5.020 celdas |
| Nulos disfrazados (`N/A`, `s/d`, `desconocido`) | Lista cerrada, comparada después de normalizar | 1.373 celdas |
| Valores de relleno (`00000`, `600000000`, `1900-01-01`) | Lista por columna; el valor queda nulo | 576 valores |
| Código postal de 4 cifras | Se añade el cero inicial | 1.100 filas |
| DNI con una letra que no corresponde | Inválido, sin intentar corregirlo | 349 filas |
| DNI de 7 cifras | Inválido | 132 filas |
| Fechas de nacimiento guardadas como número de Excel | Se convierten a fecha | 32 filas |
| Teléfonos de un rango sin asignar | Inválidos según phonenumbers | 573 filas |
| Dominios de email con erratas (`gmial.com`) | Diccionario cerrado de 13 erratas | 359 filas |
| Ciudades con alias o erratas (`BCN`, `Madird`) | Catálogo de 20 ciudades | 497 filas |
| Nombre y apellido intercambiados | Se ponen en su sitio cuando el email indica el orden contrario | 93 filas |

Un valor inválido no elimina la fila. Se conserva el original, el valor canónico (el que se publica) queda nulo y el motivo se guarda en una columna aparte.

Las 5.020 celdas de la segunda fila no son las 5.072 del README, que salen del perfilado. La 4.1 ya había arreglado 39, hay 59 que solo tenían una tilde suelta (el perfilado no las medía) y 72 acabaron como nulo disfrazado.

## Casos que los datos no resuelven

- **Importes negativos** (301 filas). Podrían ser devoluciones o errores. Los trato como inválidos porque nada en el archivo permite distinguirlos.
- **La `X` de `activo`** (889 filas). Por año de alta, importes negativos y fuente, esas filas no se parecen más a las del sí que a las del no. La dejo como valor ambiguo.
- **Años de dos cifras.** Del 00 al 26 los leo como 20xx, y el resto como 19xx. La duda afecta a 27 filas, todas entre 00 y 04. Los nacimientos válidos escritos con cuatro cifras llegan justo hasta 2004, así que leer esas 27 como 20xx encaja con el resto.
- **Teléfonos extranjeros** (55, todos de México). Los doy por válidos y guardo el país.
- **Dos valores en un campo.** Pasa en 113 teléfonos y 152 emails. El primero válido es el principal y el otro, si también es válido, se guarda aparte: ocurre en 79 teléfonos y en todos los emails.
- **Espacios dentro del email** (42 filas). No lo corrijo, porque el espacio podía ser un punto, un guion o nada, y el email queda como inválido. Sí corrijo `@@` y la coma en lugar de la arroba, que tienen una sola lectura razonable.
- **`tienda` y `tienda_fisica`** (121 filas la segunda). No sé si son la misma fuente. Se reparten igual por fecha y por tramo del archivo, así que no parece un cambio de nombre, pero nada lo confirma. Las dejo separadas porque siempre se pueden agrupar después.
- **Ciudad que falta.** Un código postal da la provincia, no la ciudad. Solo se rellena si aparece en otra fila de la misma persona.
- **`id_cliente`.** Hay 400 parejas de filas idénticas salvo por este identificador. Lo trato como clave de negocio, así que no las borro como copias exactas: pasan a la etapa 5.2, donde el modelo las une. Los dos identificadores se conservan en `clientes_valores.parquet`.

## Duplicados

Comparar todas las filas entre sí daría 49.995.000 pares. Siete reglas de blocking (mismo DNI, mismo apellido y año de nacimiento…) los dejan en 2.182. La séptima, misma dirección y código postal, no añade ningún par en esta carga. Se mantiene porque en otra podría encontrar a alguien que no coincida en DNI, teléfono ni email. Para comprobar que no se escapaban duplicados se puntuaron otros 42.899 pares con reglas más laxas, y ninguno llegó a una probabilidad de 0,0004.

El modelo compara nombre, apellido, DNI, teléfono, email, fecha de nacimiento, código postal y dirección. La ciudad queda fuera porque dos personas al azar coinciden en ella el 5 % de las veces y casi repite lo que ya dice el código postal.

Lo que pesa cada campo depende de dos probabilidades: que coincida entre registros de la misma persona (m) y que coincida por azar (u). La u se mide con pares al azar y la m se estima con dos sesiones de EM. Con cuatro, el modelo descartaría casi siempre a quien cambiara de DNI, código postal o dirección. Aquí se unirían los mismos pares, porque no hay ningún caso así, pero en datos reales la gente se muda, y por eso dejé dos.

El modelo también necesita saber cuántos duplicados esperar. Se calcula suponiendo que tres reglas simples (mismo apellido y mismo DNI, teléfono o email) encuentran el 80 %. No hay forma de medir ese porcentaje aquí, pero apenas influye: con el 40 % y con el 100 % se unen los mismos pares.

Desde una probabilidad de 0,999 el par se une. Es un umbral alto porque fusionar a dos personas distintas es el error más caro. Entre 0,5 y 0,999 va a una cola de revisión, y por debajo se descarta. Casi todo cae en los extremos: 1.529 pares aceptados, 12 en la cola y 641 descartados.

Los 12 de la cola y una muestra al azar de 30 aceptados se etiquetaron con una regla fija que no usa la probabilidad del modelo. Es «sí» cuando coinciden nombre, apellido, calle y número y además el DNI, el teléfono o el email, y «no» cuando no coincide ninguno de esos tres y la dirección es otra. Los 30 aceptados salieron «sí». Los 12 de la cola, homónimos con el mismo código postal, salieron «no» y no se unen.

## Consolidación y publicación

De los 8.560 clústeres, 1.351 tienen dos o tres filas. En vez de elegir la mejor fila, se elige el mejor valor de cada campo: primero uno válido, después las reglas propias del campo y, si sigue el empate, el del registro con el identificador menor. `clientes.parquet` guarda para cada campo de qué registro salió y qué regla lo decidió.

El orden de las reglas importa. Si la fecha de alta se eligiera solo por antigüedad y una fila la tuviera anterior al nacimiento, ganaría siempre esa. Por eso antes se exige que las dos fechas sean coherentes. El importe no se suma: las filas de una misma persona nunca traen dos importes válidos distintos, lo que apunta a copias del mismo dato.

Antes de publicar, la etapa 7 pasa 261 comprobaciones. Los archivos se escriben en una carpeta temporal, se releen, se validan otra vez y solo entonces se mueven a `datos/oro/`. Si algo falla antes de moverlos, la versión anterior sigue en su sitio.

## Limitaciones

La precisión de los duplicados no está medida de forma independiente. La regla de etiquetado mira campos que el modelo ya usa, así que el 30 de 30 es el acuerdo entre los dos y una cota optimista de la precisión. Para estimarla de verdad haría falta que alguien revisara los pares sin usar esa regla.

La exhaustividad está medida sobre casos fáciles. El modelo recupera los 563 pares que ya se conocían, los que son iguales en todo menos en `id_cliente`, tal como llegaron o después de limpiarlos. Todos comparten DNI, teléfono o email. No sé cuántos encontraría sin ninguna de esas claves.

Hay valores que son inferencias. En la 4.1 se reconstruyeron 25 valores a los que les faltaba alguna letra, solo cuando había una única opción que ya existiera en la misma columna. En los 349 DNI con la letra mal, las 8 cifras se usan para comparar registros, aunque ese DNI no se publica.

También quedan contradicciones sin resolver: 25 personas cuyo código postal no es de la provincia de su ciudad y 108 con el alta anterior al nacimiento. Los datos no dicen cuál de los dos valores falla, así que se publican los dos con una marca.

El pie del archivo declara 9.998 registros y hay 10.000. Se probaron 61 recuentos de la tabla, como las filas sin copias o los valores válidos de cada columna, y ninguno da esa cifra. No sé a qué corresponde.

Por último, hay partes escritas para este archivo. Con otra carga habría que revisar el catálogo de 20 ciudades, las 13 erratas de dominio y varios recuentos del informe de la etapa 8.
