# Runbook: corte recurrente del clasificador por embeddings

Procedimiento único para incorporar un lote nuevo de GDC al clasificador por embeddings. Desde la release v1.2.0 (ADR-006, AB#101570) el clasificador decide en modo `hibrido` en DEV, PRE y PRO; un corte cambia la versión del artefacto en DEV y **no** cambia el modo. Sustituye a la spec y el plan por corte que se hicieron en v2-v4: desde v5, cada corte es **un PBI más su sección en `INFORME.md`**. Diseño en el repo core, `docs/superpowers/specs/2026-11-18-runbook-cortes-embeddings-design.md` (AB#101421). Los precedentes de cada regla están en INFORME §13-§16.

Lo que este runbook **no** cambia: la puerta (`puerta_calidad.py`), la tolerancia de cal (0,5 pp, `--tolerancia-cal 0.005`), el mínimo del holdout nuevo (80 % TDN1), la definición de la cal ampliada (§16) ni la exclusión de FOTO-05. Tampoco la promoción a PRE/PRO, que va con la siguiente release (orden DEV → PRE → PRO de ADR-001), ni la medición del clasificador con tráfico real, que va aparte. Mientras la versión nueva no llegue a PRE y PRO, DEV deja de ser espejo de esos entornos: se anota en el traspaso para que la siguiente release lo tenga en cuenta (puerta 2, golden de PRE frente a DEV).

Cadencia: un lote cada 7-10 días (decisión del usuario, 2026-11-18).

## 1. Disparador y preparación

1. Aparece una carpeta `LoteN` nueva en `\\srbsfsp01\VARIOS\DOCIA\para embdeddings\` (sí, `embdeddings`, con esa errata). Lote1 fue la raíz del share (v2, 2026-11-03); Lote2 → v3; Lote3 → v4.
2. PBI hijo de la Feature AB#99948 creado **antes** de empezar, con sí del usuario (plantilla en el apartado 7). Ramas `feature/<id>-reentreno-embeddings-v<V>` desde `main` (Batch) y desde `develop` (core).
3. Copiar el lote a local: `C:/Users/ubf0238/source/repos/DocumentIA/corpus-embeddings-v<V>`. Inventariar por carpeta: nombre, número de ficheros, extensiones (`.pdf`, `.PDF`, `.jpg`, otros) y tamaño. Los nombres de fichero no importan (el inventario etiqueta por carpeta), pero las extensiones sí (apartado 4).
4. Todos los comandos se lanzan desde el clon de Batch, `C:/Users/ubf0238/source/repos/DocumentIA/DocumentIA.Batch/eval/clasificador-embeddings`, con `.venv/Scripts/python`: allí están el entorno y `out/` (ignorado por git, con los artefactos de todas las versiones). En un worktree no existen.
5. Antes de reapuntar la fila de DEV: foto de la versión vigente (en `hibrido` desde ADR-006; en `sombra` hasta v5) con `scripts/analysis/sombra-embeddings.sql` de core filtrado a su `VersionModelo`, **excluyendo el golden** (patrón `--` en `NombreArchivo` / `SubmittedBy` de format-verification). Si hay pocas ejecuciones reales, se dice el número y nada más (precedente: §15, sombra de v3).

## 2. Parámetros del corte

Con `N` el número de lote y `V = N + 1` la versión nueva:

| Parámetro | Regla | Lote4 |
|---|---|---|
| Versión nueva | `v<V>` | `v5` |
| Versión anterior | `v<N>` | `v4` |
| Holdout nuevo | `hold<V>` | `hold5` |
| Holdouts de la cal ampliada | `hold2` … `hold<N>` | `hold2`, `hold3`, `hold4` |
| Origen | `share-<AAAA-MM-DD>-lote<N>` (fecha en que GDC dejó el lote) | `share-<fecha>-lote4` |
| Corpus local | `C:/Users/ubf0238/source/repos/DocumentIA/corpus-embeddings-v<V>` | `corpus-embeddings-v5` |
| Inventario base | `CACHE/inventario_v<N>.csv` | `inventario_v4.csv` |
| Inventario salida | `CACHE/inventario_v<V>.csv` | `inventario_v5.csv` |
| Artefacto anterior / nuevo | `out/clasificador-embeddings-v<N>.json` / `-v<V>.json` | `-v4.json` / `-v5.json` |
| Script SQL de publicación | `07-modeloconfig-embeddings-modo-version.sql` con `@Version = 'v<V>'` y `@Modo` = el modo vigente (desde v6; hasta v5 había un script por versión, del 03 al 06) | v6: `@Version = 'v6'`, `@Modo = 'hibrido'` |
| Rollback | el mismo 07 con `@Version = 'v<N>'` y el mismo `@Modo` | v6: `@Version = 'v5'` |
| `--fuente-etiquetas` | la de la versión anterior con la fecha nueva añadida | `Documentos seleccionados y certificados por el equipo de GDC (share DOCIA, lotes 2026-11-03, 2026-11-04, 2026-11-18 y <fecha>)` |
| Sección del INFORME | la siguiente libre | §17 |

`CACHE` es `C:/Users/ubf0238/source/repos/DocumentIA/spike-embeddings-cache`.

## 3. Cadena de comandos

`PY=.venv/Scripts/python`. Las cachés de texto, DI y embeddings son reanudables por hash: **no se relanzan DI ni embeddings sobre lo ya cacheado** y no se borra nada de `CACHE`.

```text
# 3.1 Inventario (las filas base conservan partición y origen)
$PY inventario_manifiesto.py --corpus C:/Users/ubf0238/source/repos/DocumentIA/corpus-embeddings-v<V> \
    --base CACHE/inventario_v<N>.csv --salida CACHE/inventario_v<V>.csv \
    --origen share-<fecha>-lote<N> --holdout hold<V>

# 3.2 Texto desde BD (markdown ya persistido, por hash)
$PY texto.py --inventario CACHE/inventario_v<V>.csv

# 3.3 DI Layout: primero estimar; lanzar solo con sí del usuario (coste ~20 USD por lote)
$PY di_layout.py --corpus C:/Users/ubf0238/source/repos/DocumentIA/corpus-embeddings-v<V> --estimar
$PY di_layout.py --corpus C:/Users/ubf0238/source/repos/DocumentIA/corpus-embeddings-v<V> --lanzar --max-paginas 5

# 3.4 Refrescar texto_origen.csv con el markdown de DI (sin este paso, los embeddings leen el texto viejo)
$PY texto.py --sin-bd --inventario CACHE/inventario_v<V>.csv

# 3.5 Embeddings (sin argumentos: lee texto_origen.csv)
$PY embeddings.py

# 3.6 Entrenamiento
$PY exportar_modelo.py --inventario CACHE/inventario_v<V>.csv --tipologias out/tipologias-dev.json \
    --version v<V> --fuente-etiquetas "<fuente>"

# 3.7 Puerta de calidad: --cal-ampliada OBLIGATORIO desde v5
$PY puerta_calidad.py --anterior out/clasificador-embeddings-v<N>.json --nuevo out/clasificador-embeddings-v<V>.json \
    --inventario CACHE/inventario_v<V>.csv --holdout hold<V> --cal-ampliada --salida out/puerta-calidad-v<V>.json
```

`--holdout` es siempre el del corte **nuevo** (`hold<V>`). Si se quiere la cifra aislada de un holdout anterior como control (en §15, `hold3`), se lanza aparte con `--holdout hold<k> --salida out/puerta-calidad-v<V>-control-hold<k>.json`; en esa ejecución el `AVISO ... holdouts posteriores` es esperado y su veredicto no cuenta.

## 4. Comprobaciones de cada corte

Cada comprobación se hace siempre y su resultado va a la sección del INFORME, aunque sea "nada".

| Comprobación | Cuándo | Criterio | Acción |
|---|---|---|---|
| Revisión de `EXCLUIR_CARPETAS` (`inventario_manifiesto.py`) | tras 1.3 y otra vez tras 3.3 | Carpeta de imágenes (JPG/PNG/TIFF) o en la que DI devuelve vacío o menos de unos 200 caracteres en la mayoría de los documentos. Precedente FOTO-05 (§15): 27 de 28 fotos sin texto útil, pero los 10 con restos habrían dado vector. | Proponer la exclusión al usuario con el dato; con su sí, añadir la carpeta a `EXCLUIR_CARPETAS` con su test en `tests/test_inventario_manifiesto.py` y regenerar el inventario (3.1). Las ya excluidas (hoy `ESIN-AI`, `FOTO-05`) se repasan: si GDC vuelve a mandar la carpeta, sigue fuera. |
| Clases por debajo del mínimo | salida de 3.1 | `MIN_DOCS = 5`; con menos de `MIN_HOLDOUT = 10` la clase no aporta holdout | Las excluye el inventario (`bajo_minimo`); se anotan. |
| Duplicados y ya conocidos | salida de 3.1 | Mismo SHA256 dentro del lote (`duplicado`: se queda una copia; `conflicto_hash`: el mismo fichero en carpetas de TDN2 distinto, el inventario los saca todos) o ya presente en un corte anterior (`ya_en_v1`) | Se anotan. No se tocan las exclusiones a mano: `EXCLUIR_FICHEROS` compara `CARPETA/fichero` sin el lote y, con nombres como `CODIGO_ (n).pdf`, excluiría ficheros distintos de lotes futuros. Los `ya_en_v1` cuyo TDN2 en el lote difiere del de su fila base se listan y se llevan a GDC: el inventario conserva la etiqueta antigua sin avisar. |
| Ficheros que no son documentos | salida de 3.1 | `Thumbs.db` y similares | Fuera; se anotan. |
| Ficheros Office | tras 1.3 | `EXTENSIONES` admite `.pdf`, `.jpg`, `.jpeg`, `.png`, `.pptx` y `.xlsx` (DI Layout analiza PPTX y XLSX con la misma llamada); `.xls` binario y `.docx` quedan fuera por extensión | Los `.xls` se convierten a PDF con Excel (`ExportAsFixedFormat`) en copias `CARPETA_ (n)-xls.pdf` dentro del corpus local y los originales se dejan (salen por extensión). Dos `.xls` distintos pueden tener el mismo contenido y PDF con hash distinto (metadatos de exportación): comparar el texto de las copias (`caracteres` en `texto_origen.csv`) y retirar a mano la repetida antes del inventario definitivo. Precedente §17 (INLI-03). |
| Códigos TDN2 que no existen en `CatalogoTdn2` de DEV | antes de 3.6 | El alta solo clasificación toma nombre y descripción del catálogo; si el código tampoco está ahí, el script lo omite | Pedir al usuario la fila del glosario TDN2 de Gestión Documental (código, nombre, descripción; el nivel LOPD no se guarda) e insertarla en `CatalogoTdn2` bajo su TDN1 en el mismo script de alta, con sí (precedente `seed-tipologias-ab101564.sql`, §17, CERJ-71). La fila de catálogo no viaja por ConfigSeed: se anota como pendiente para PRE y PRO. Si el lote no trae documentos de ese código, la versión nueva no lo cubre y se dice en el INFORME. |
| Ficheros truncados o con error de DI | salida de 3.3 | HTTP 400 de DI o PDF ilegible (precedente `Lote2/ESCR-06/ESCR-06_39.pdf`) | Se excluyen, se anota el fichero y se avisa a GDC. Los errores de restos antiguos sin fichero en el corpus nuevo (ESIN-34 de v1, ESCR-06_39) son esperados. |
| Códigos TDN2 del lote que no existen en DEV | antes de 3.6 | Todos los códigos de carpeta deben estar en `out/tipologias-dev.json` | Si falta alguno: alta en DEV como tipología solo de clasificación (precedente `fiav.06`, §13; con sí, es escritura en BD) y regenerar `out/tipologias-dev.json` con `sql/tipologias-pares-tdn.sql`. |
| Puerta lanzada como toca | salida de 3.7 | La salida imprime la fila `cal_ampl.` y **no** imprime `AVISO: el inventario tiene holdouts posteriores ...`; en `out/puerta-calidad-v<V>.json`, `"condicion_cal": "cal_ampliada"` y `"holdout": "hold<V>"`. El AVISO solo se calcula con `--cal-ampliada`, así que su ausencia no prueba nada sin las otras dos marcas. | Si falta cualquiera, la puerta no vale: corregir `--holdout` o `--cal-ampliada` y repetir. |

## 5. Lectura de la puerta

- **Condición**: `PUERTA: PASA` exige TDN1 en la cal ampliada (`cal` ∪ `hold2` … `hold<N>`) no inferior al anterior en más de 0,5 pp, y TDN1 en `hold<V>` ≥ 80 %. Si `FALLA`, no se publica: análisis documento a documento de los que cambian (precedentes `analisis-cal-perdidos-v3.txt` y `-v4.txt` en core) y se lleva al usuario.
- **Serie de `cal` original** (no es condición, se vigila a mano por la dilución de §16): se añade el valor nuevo a la serie (v1 87,25 / v2 87,37 / v3 87,06 / v4 86,68 %) y el acumulado desde v2. Si la caída solo en `cal` de este corte pasa de 0,5 pp, o el acumulado sigue creciendo, se señala al usuario en la propuesta de publicación con el dato; la decisión es suya.
- **Clases flojas del holdout nuevo**: las TDN2 por debajo del 80 % en `hold<V>`, con su `n`, van a la sección del INFORME (precedente §15: CULC-03, PRYT-11, PRPE-07).
- **ECE**: se anota; `calibrado` sigue en `false` y el corte no cambia el modo.

## 6. Publicación en DEV (con sí del usuario)

La mecánica está en el repo core, `scripts/migrations/clasificador-embeddings/README.md` (blob primero, script SQL después; la app recoge el cambio en 5 minutos o menos; las versiones anteriores se conservan en el blob). Lo que añade cada corte:

1. Sin script nuevo: se usa el 07 de core (`scripts/migrations/clasificador-embeddings/07-modeloconfig-embeddings-modo-version.sql`). Antes, leer el modo vigente de la fila 1026 (`$.Modo` y `$.Restringido.Modo`); el corte no lo cambia. Copiar el 07 a `docs/auxiliares/temps/<fecha>/` de core con `@Version = 'v<V>'` y `@Modo` = el modo leído; el fichero versionado no se edita.
2. Subida al blob con `--overwrite false` y comprobación de MD5:
   `az storage blob upload --auth-mode login --account-name srbstgdevdocai --container-name documentai --name modelos/clasificador-embeddings/v<V>/clasificador-embeddings-v<V>.json --file out/clasificador-embeddings-v<V>.json --overwrite false` (lo mismo con `paridad-v<V>.json`), y `az storage blob show ... --query properties.contentSettings.contentMd5 -o tsv`.
3. La copia del 07 con `scripts/database/apply-sql-dev.ps1 -ScriptPath <copia>` (sin `-Server`: DEV por defecto). Esperado: `Destino: Modo=<modo> | BlobPath=...v<V>...`, backup `ModeloConfigs__bak_<fecha>` y `1 fila(s) actualizada(s)`. Comprobación: `Artefacto.BlobPath` de la fila 1026 con la ruta `v<V>` y `Modo` y `Restringido.Modo` iguales que antes.
4. Una ejecución de verificación en DEV pasados 5 minutos (sintético `tests/e2e-postdeploy/corpus/generico/escritura-compraventa-sintetica.pdf`) con `VersionModelo = v<V>` y sin error en el bloque Embeddings.
5. Rollback: la misma copia del 07 con `@Version = 'v<N>'`.

## 7. Cierre del corte

**Sección del INFORME** (`## <n>. Reentreno v<V> con el Lote<N> del share DOCIA (<fecha>, AB#<id>)`), con la estructura de §15:

1. Corpus: ficheros, carpetas, extensiones, fecha del share, códigos nuevos frente al train anterior.
2. Inventario: comando, exclusiones con motivo (resultado de cada comprobación del apartado 4), documentos nuevos y reparto train / `hold<V>`.
3. Texto: reutilizados de BD, DI (páginas, coste estimado, vacíos, errores), embeddings (documentos, tokens).
4. Entrenamiento: documentos de train, familias y tipologías cubiertas, cortes del manifiesto, `fuenteEtiquetas`.
5. Puerta: tabla anterior/nuevo de `cal`, cal ampliada y `hold<V>`; veredicto; serie de `cal` original con el acumulado; clases flojas.
6. Foto de la versión saliente (apartado 1.5), con el modo en que estaba.
7. Publicación: blobs con tamaño y MD5, script y backup, ejecución de verificación, rollback.
8. Reproducir: la cadena del apartado 3 con los valores del corte y SHA256 de todo lo que queda fuera de git (inventario, artefacto, paridad, JSON de la puerta).

Evidencias (salida de la puerta, JSON, análisis) en core, `docs/auxiliares/temps/<fecha>/`.

**PBI** (hijo de AB#99948), título `Reentreno v<V> del clasificador por embeddings con el Lote<N> del share DOCIA`. Criterios de aceptación tipo:

1. Artefacto `v<V>` publicado en DEV con el modo vigente (hoy `hibrido`), con `<V>` cortes en el manifiesto y una ejecución de verificación con `VersionModelo = v<V>`.
2. Puerta con `--cal-ampliada`: `PASA`, sin `AVISO` de holdouts posteriores, con la serie de `cal` original anotada.
3. Comprobaciones del apartado 4 hechas y anotadas.
4. Sección del INFORME escrita con el apartado «Reproducir» y los SHA256.

Integración: merge de las ramas en `main` (Batch) y `develop` (core) con sí del usuario; push con sí aparte.

Si un corte trae un caso que este runbook no resuelve, se decide con el usuario y la regla se añade aquí en el mismo PBI.
