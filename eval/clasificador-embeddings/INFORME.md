# Informe: clasificador documental por embeddings frente a GPT (AB#100719)

Prueba fuera de línea sobre DEV, sin escrituras. Especificación: `docs/superpowers/specs/2026-09-25-clasificador-embeddings-design.md` (§5, regla de decisión).
Fecha del informe: 2026-09-28. Referencia: `eval/runs/BASELINE-GPT4OMINI-DEV` (golden de 467, TDN1 55,89 %, TDN2 33,40 %).

Ejecuciones de origen (no versionadas, en `eval/runs/`):

- A, B, híbridos y GPT baseline: `20260928-180316-clasificador-embeddings/` (`metricas.json`, `resultados.csv`).
- C (logprobs): `20260928-175630-logprobs-gpt/` (`metricas.json`, `resultados.csv`; 0 errores, 0 etiquetas fuera de catálogo).

Procedencia de las cifras: las de A, B, híbridos, GPT y C salen de los `metricas.json` de los dos runs; las demás las regenera `eval/clasificador-embeddings/analisis_informe.py` (solo lee esos runs y la caché), salvo el coste GPT, que sale de `coste_gpt_golden.sql`. Cada tabla indica su fuente.

Enfoques: **A** = embeddings + regresión logística jerárquica; **B** = kNN sobre embeddings; **H-A / H-B** = híbrido (el modelo decide si su probabilidad calibrada ≥ umbral de calibración; si no, respuesta del baseline GPT); **C** = gpt-4.1-mini con logprobs y prompt compacto de catálogo TDN1; **GPT** = baseline.

## 1. Resultado

**Decisión: PARA.** Falla O3 (cobertura con acierto TDN1 ≥ 90 %) en A y en B, y la regla de §5 dice "para" si falla O1 u O3. Además falla O2 en todos los enfoques y el híbrido no mejora a GPT (O4).

### Vista `todas` (n = 467)

Fuente: `metricas.json` de los dos runs; McNemar de C y máximos de O3, `analisis_informe.py` (§1 y §4 de su salida); O5, §5 de este informe.

| Objetivo | A | B | H-A | H-B | C | GPT baseline |
|---|---|---|---|---|---|---|
| O1 TDN1 / TDN2 | 50,96 % / 25,70 % — zona gris | 45,40 % / 22,48 % — ❌ | 55,03 % / 33,62 % — ✅ | 52,25 % / 29,34 % — zona gris | 58,67 % / n/a — ✅ (solo TDN1) | 55,89 % / 33,40 % — ✅ (referencia) |
| O2 ECE TDN1 | 0,219 — ❌ | 0,223 — ❌ | n/a (1) | n/a (1) | 0,387 bruta, 0,145 calibrada — ❌ | 0,324 — ❌ |
| O3 cobertura con acierto ≥ 90 % | 0 % — ❌ (2) | 0 % — ❌ (2) | n/a (1) | n/a (1) | 0 % (umbral ∞) — ❌ | 0 % (ni con umbral fijado en el golden) — ❌ |
| O4 frente a GPT (McNemar b/c, p) | n/a (3) | n/a (3) | −0,86 pp (35/39, p = 0,73) — ❌ | −3,64 pp (31/48, p = 0,071) — ❌ | +2,78 pp (49/36, p = 0,19), informativo | referencia |
| O5 coste / latencia p95 | ≈ 4-5 % ✅ / 48,9 s ❌ (4) | ≈ 4-5 % ✅ / 48,9 s ❌ (4) | n/a | n/a | no medido | referencia |

### Vista `sin_procedencia` (n = 395, sin los 72 documentos PROCEDENCIA)

Fuente: `metricas.json` del run de A/B; C sin procedencia y su McNemar, `analisis_informe.py` (§1).

| Objetivo | A | B | H-A | H-B | C | GPT baseline |
|---|---|---|---|---|---|---|
| O1 TDN1 / TDN2 | 55,19 % / 27,85 % — zona gris | 49,62 % / 25,32 % — ❌ | 61,27 % / 37,47 % — ✅ | 58,99 % / 33,42 % — ✅ | 66,58 % / n/a — ✅ (solo TDN1) | 63,80 % / 37,97 % — ✅ (referencia) |
| O2 ECE TDN1 | 0,185 — ❌ | 0,188 — ❌ | n/a (1) | n/a (1) | 0,309 bruta — ❌ (calibrada no calculada) | 0,245 — ❌ |
| O3 cobertura con acierto ≥ 90 % | 0 % — ❌ (2) | 0 % — ❌ (2) | n/a (1) | n/a (1) | 0 % — ❌ | 0 % — ❌ |
| O4 frente a GPT (McNemar b/c, p) | n/a (3) | n/a (3) | −2,53 pp (25/35, p = 0,25) — ❌ | −4,81 pp (27/46, p = 0,034) — ❌ | +2,78 pp (42/31, p = 0,24), informativo | referencia |
| O5 | igual que en `todas` | igual | n/a | n/a | no medido | referencia |

Umbrales aplicados (los de §5, absolutos, en las dos vistas): O1 ✅ ≥ 53,9 % TDN1 y ≥ 31,4 % TDN2, ❌ < 50,9 % TDN1, zona gris entre medias (interpretación añadida: §5 define O1 solo para A o B; aquí se aplica también a H-A y H-B como referencia); O2 ✅ ≤ 0,05, ❌ > 0,10; O3 ✅ ≥ 40 %, ❌ < 20 %; O4 ✅ ≥ +3 pp con p < 0,05, ❌ por debajo del baseline; O5 ✅ < 10 % del coste GPT y p95 < 1 s. En `sin_procedencia` el baseline sube a 63,80 %: medido contra ese baseline (−2 pp = 61,8 %, −5 pp = 58,8 %), A quedaría en fracaso de O1.

Notas:

1. El híbrido no tiene una confianza propia única (mezcla la del modelo y la de GPT); O2 y O3 se miden en A y B, que son los que fijan el umbral.
2. Con el umbral fijado en calibración (A 0,5; B 0,486) la cobertura es 75,2 % (A) y 66,4 % (B), pero el acierto cubierto es 56,4 % y 53,2 % (en `sin_procedencia`, 62,2 % y 59,6 %), lejos del 90 %. No hay ningún umbral que dé ≥ 90 % en el golden: con cualquier umbral que cubra al menos 10 documentos, el máximo es 69,6 % (A) y 63,3 % (B); en `sin_procedencia`, 75,8 % y 69,1 % (`analisis_informe.py`, §4). La cobertura válida es 0 %.
3. O4 se define sobre el híbrido. Signo: b = acierta el híbrido y falla GPT, c = al revés. H-B en `sin_procedencia` es significativamente **peor** que GPT.
4. Ver §5 (coste real y latencia). La latencia es una cota superior pesimista y no es concluyente; O5 no bloquea la decisión.

## 2. Decisión razonada

Regla de §5: **sigue** si se cumplen O1, O2 y O3; **para** si falla O1 u O3; **zona gris** en otro caso.

- **O3 falla sin ambigüedad** en A y B, en las dos vistas: el umbral fijado en calibración no transfiere al golden (56 % de acierto cubierto frente al 90 % exigido), y ni siquiera un umbral elegido a posteriori sobre el golden llega al 90 % (máximo 69,6 % para A con cualquier umbral que cubra al menos 10 documentos).
- **O1**: A queda 0,06 pp por encima del fracaso en TDN1 y por debajo del éxito en TDN2 (zona gris); B fracasa.
- **O2**: ningún enfoque está calibrado en el golden (ECE 0,19-0,39). El GPT baseline tampoco (0,324).
- **O4**: los híbridos no mejoran a GPT; H-B empeora de forma significativa en `sin_procedencia`.

Lo que dice el **golden** es inequívoco: **para**. Lo que sugiere **calibración** es distinto (siguiente apartado), pero la regla se fijó antes de ver los datos y el árbitro acordado es el golden.

## 3. Hallazgo: el golden y la distribución del corpus no son la misma población

Fuente: `analisis_informe.py`, apartado §3 de su salida (A reentrenado con la misma partición train que `evaluar.py`):

| Conjunto | n | Acierto TDN1 de A | Acierto 1-NN | Similitud máxima a train p50 / p90 | Con vecino ≥ 0,98 en train |
|---|---|---|---|---|---|
| cal (20 % estratificado del corpus) | 1.576 | 0,872 | 0,859 | 0,914 / 0,980 | 10,1 % |
| golden | 467 | 0,510 | 0,518 | 0,848 / 0,955 | 2,8 % |

En calibración (dentro de muestra, porque el calibrador se ajusta sobre ese mismo conjunto) el umbral 0,5 cubre el 94,2 % con un 91,0 % de acierto. En el golden, el mismo umbral da 56 %.

Lectura:

- El golden es un conjunto estratificado (tope de 15 documentos por TDN1, 43 familias) y más difícil que el corpus, que está muy sesgado hacia ESIN, SERE, ESCR y NOTS. Es coherente con la divergencia ya conocida de unos 20 pp entre el golden y la medición operativa (AB#100003).
- La diferencia no se explica por casi duplicados: solo el 10 % de cal tiene un vecino ≥ 0,98, y el 1-NN acierta casi lo mismo que A en los dos conjuntos.
- **No hay medición de GPT sobre cal**, así que no se puede comparar A con GPT en la distribución del corpus. Es posible que en esa distribución A esté cerca de GPT; con los datos actuales no se puede afirmar.

## 4. Detalle de A en el golden (todas)

Fuente de todo este apartado: `analisis_informe.py`, §4 de su salida.

Fiabilidad (confianza calibrada por intervalos):

| Intervalo | n | Confianza media | Acierto |
|---|---|---|---|
| 0,0-0,1 | 18 | 0,000 | 0,389 |
| 0,1-0,2 | 42 | 0,194 | 0,357 |
| 0,2-0,3 | 2 | 0,285 | 0,500 |
| 0,3-0,4 | 20 | 0,308 | 0,250 |
| 0,4-0,5 | 34 | 0,410 | 0,353 |
| 0,5-0,6 | 68 | 0,501 | 0,426 |
| 0,6-0,7 | 34 | 0,684 | 0,500 |
| 0,7-0,8 | 51 | 0,795 | 0,412 |
| 0,8-0,9 | 94 | 0,885 | 0,649 |
| 0,9-1,0 | 104 | 0,978 | 0,673 |

Cobertura frente a acierto (umbrales descriptivos sobre el golden; no sirven para fijar umbral):

| Umbral | Cobertura | Acierto cubierto |
|---|---|---|
| 0,50 (el de calibración) | 75,2 % | 56,4 % |
| 0,60 | 60,6 % | 59,7 % |
| 0,70 | 53,3 % | 61,0 % |
| 0,80 | 42,4 % | 66,2 % |
| 0,90 | 22,3 % | 67,3 % |
| 0,95 | 15,0 % | 61,4 % |

Los 10 pares de confusión TDN1 más frecuentes de A (esperado → predicho; entre paréntesis, los mismos errores del GPT baseline):

| # | Esperado → predicho | A | GPT |
|---|---|---|---|
| 1 | FICH → CERJ | 12 | 3 |
| 2 | INRG → NOTS | 12 | 7 |
| 3 | PRPI → ESIN | 11 | 10 |
| 4 | DEAC → DOCA | 9 | 0 |
| 5 | PLAP → ESIN | 9 | 9 |
| 6 | CORR → COMU | 8 | 4 |
| 7 | PBLO → SERE | 8 | 1 |
| 8 | FOTO → DOSS | 7 | 0 |
| 9 | NOVA → CNCV | 6 | 1 |
| 10 | empate a 4: ACUI → PRPE, CEDU → CERT, CUAD → CERA, DOCA → COMU, NOVA → ESCR | 4 cada uno | 4, 0, 0, 2, 2 |

INRG → NOTS y PRPI → ESIN son los conflictos de etiqueta y de familia por procedencia ya conocidos, compartidos con GPT. FICH → CERJ, DEAC → DOCA, PBLO → SERE y FOTO → DOSS son propios de A: familias con contenido parecido que el modelo resuelve por vecindad temática.

Familias excluidas del entrenamiento por tener menos de 5 ejemplos en train (12): ACUI, BORR, DOCT, DOCU, ESTT, FIAV, INCO, INGR, INLI, MEMO, PLAO, SEGU. Afectan a 12 documentos del golden (ACUI 9, PLAO 2, INLI 1), que A y B fallan siempre (2,6 pp del golden).

## 5. Coste real y latencia (O5)

Fuente: `analisis_informe.py` (§5 de su salida) para tokens, relación de coste y latencia; `coste_gpt_golden.sql` para el coste GPT.

**Embeddings** (`CACHE/embeddings_uso.csv`, una fila por llamada): 523 llamadas, 8.356 textos (522 lotes de 16 y uno de 4), **20.085.002 tokens**, 2.403,7 tokens por documento. El fichero contiene exactamente los 8.356 documentos con texto una vez: no aparecen filas de intentos abortados (antes de la corrección del volcado del CSV de uso, esos intentos no llegaban a escribirse).

**Precios** (Azure Retail Prices API, `https://prices.azure.com/api/retail/prices`, consulta del 2026-09-28, `armRegionName eq 'westeurope'`; tipo de deployment leído con `az cognitiveservices account deployment list`):

| Medidor | Deployment | SKU | USD / 1K tokens | EUR / 1K tokens (API, redondeado) |
|---|---|---|---|---|
| text-embedding-3-large-glbl | text-embedding-3-large-010650 | GlobalStandard | 0,00013 | 0,0001 |
| gpt 4.1 mini Inp regnl | gpt-4o-mini (sirve gpt-4.1-mini) | Standard | 0,000528 | 0,0005 |
| gpt 4.1 mini cached Inp regnl | ídem | Standard | 0,000132 | 0,0001 |
| gpt 4.1 mini Outp regnl | ídem | Standard | 0,002112 | 0,0018 |

- Coste de embeddings: 20.085.002 × 0,00013 / 1.000 = **2,61 USD** en total; **0,00031 USD por documento** (0,00024 EUR con el precio en EUR de la API).
- **Coste GPT de clasificación** del baseline: medido en `DocumentoEjecuciones` de DEV (AB#100224), `SELECT` sobre la ventana de la golden del 22/09 (10:12-11:36 UTC, `SubmittedBy` de la consola de evaluación): 459 ejecuciones de 467 (8 sin fila, no investigado), `CosteEstimado = 0` en todas, `CosteClasificacionEur` total 2,6357 EUR, **media 0,00574 EUR por documento**, mediana 0,00460 EUR, 24.665 `TokensIA` de media (11.321.259 / 459).
- Relación: 0,00024 / 0,00574 = **4,2 %** (precio EUR de la API); tratando los USD como EUR, 5,4 % (6,8 % frente a la mediana). **< 10 % → ✅**.
- No verificado: `CosteClasificacionEur` incluye todas las llamadas de clasificación (TDN1 y TDN2), no solo la de fase 1; el desglose por fase no está en la tabla. Si la fase 1 fuera bastante menos de la mitad del total, la relación podría pasar del 10 %. Los precios del catálogo de DEV no se han contrastado con la factura en esta prueba.

**Latencia** (resolución del controlador: p95 de la llamada de embeddings + p95 del modelo): p95 por llamada 48,88 s (p50 1,72 s, máximo 59,36 s) + p95 del modelo (A 0,0017 s; B 0,0043 s) = **48,9 s → ❌** con esa medida. Es una cota superior muy pesimista: cada llamada es un lote de 16 documentos de hasta 24.000 caracteres y el tiempo incluye las esperas por 429 (`Retry-After`) de una carga masiva de 20 M tokens contra 250K TPM. **La latencia de un documento aislado no se ha medido**: O5-latencia queda no concluyente.

## 6. Origen del texto y acierto por origen (golden)

Fuente: `analisis_informe.py`, §6 de su salida.

| origen_texto | Documentos | A | B | GPT |
|---|---|---|---|---|
| bd_dev (markdown ya generado en DEV) | 463 | 51,2 % | 45,4 % | 56,4 % |
| di_dev (DI Layout de DEV, recorte 3 páginas) | 4 | 25,0 % | 50,0 % | 0,0 % |
| bd_pro | 0 | — | — | — |
| sin texto | 0 | — | — | — |

Corpus completo (8.358 únicos por hash): bd_dev 4.540, bd_pro 1.352, di_dev 2.464, sin texto 2. Con 4 documentos, el acierto de di_dev no es significativo.

## 7. Desviaciones de la especificación

- **Prompt de C**: no es el de producción (vive en `PromptTemplates` de BD y depende del pipeline). Es un prompt compacto con el catálogo TDN1 de `eval/catalogotdn1.json` (código, nombre y descripción), markdown recortado a 40.000 caracteres, pidiendo solo el código con logprobs. C mide si las logprobs dan una confianza calibrada, no el acierto del prompt real. Resultado: su confianza está concentrada en 1,0 (71 % de los documentos, `analisis_informe.py` §1), ECE bruta 0,387 y 0,145 tras calibrar; no hay umbral con acierto ≥ 90 %.
- **Documentos sin texto**: 2 PDF de train (ESIN) devuelven HTTP 400 en DI y son ilegibles también para el inventario; se quedan sin texto y fuera del entrenamiento. En el golden no hay ninguno.
- **Alcance de DI autorizado**: la especificación preveía DI solo tras enseñar recuento y coste. El usuario autorizó el 2026-09-28 DI de todo el corpus sin texto (2.466 documentos) con recorte de 3 páginas en el DI de DEV (`srbdidevdocai`), con una estimación de 6.596 páginas y 65,96 USD (10 USD / 1K páginas, S0 westeurope). Se procesaron 2.464 (dos ejecuciones: 1.615 + 849; la primera perdió 851 por caducidad del token, los 401 no se facturan). **Páginas y coste facturados reales: no verificados.** El recorte de 3 páginas es el de código y `appsettings.json`; un posible override en las app settings de DEV no se pudo leer (sin permiso). El baseline se ejecutó con 10 páginas.
- **Embedding**: se usa el markdown normalizado y recortado a 24.000 caracteres (media 2.404 tokens), no "los primeros ~8.000 tokens"; no se probó la variante de media de fragmentos.
- **TDN2**: los modelos aprenden una clase "no cubierto" por familia para que el híbrido pase a GPT los subtipos no cubiertos; las familias TDN1 con menos de 5 ejemplos quedan excluidas (las dos cosas, según §3.2 de la especificación).
- **Híbrido**: se evalúan los dos (H-A y H-B) en lugar de solo el del mejor modelo.

## 8. Comprobación de cero cambios en DEV (criterio 4 del PBI)

Comando (solo lectura), ejecutado el 2026-09-28:

```bash
SUB=$(az account list --query "[?starts_with(id,'8764f9ff')].id | [0]" -o tsv)
for a in srbaisrv01devdocai srbaisrv02devdocai; do az cognitiveservices account deployment list -g SRBRGDEVDOCSAI -n $a --subscription "$SUB" --query "[].{d:name,m:properties.model.name,v:properties.model.version,cap:sku.capacity}" -o tsv; done
```

Salida:

```text
== srbaisrv01devdocai
gpt-4o	gpt-4o	2024-11-20	250
gpt-4o-mini	gpt-4.1-mini	2025-04-14	150
gpt-4.1-715420	gpt-4.1	2025-04-14	150
gpt-4.1-mini-622960	gpt-4.1-mini	2025-04-14	250
text-embedding-3-large-030358	text-embedding-3-large	1	150
gpt-5-mini	gpt-5-mini	2025-08-07	50
== srbaisrv02devdocai
gpt-4.1-892749	gpt-4.1	2025-04-14	250
gpt-4.1-mini-590191	gpt-4.1-mini	2025-04-14	250
text-embedding-3-large-010650	text-embedding-3-large	1	250
```

Idéntica a la del 2026-09-25: **sin cambios** en los deployments. En BD solo se ejecutaron `SELECT`.

## 9. Siguiente paso propuesto

Con la decisión "para", según §7 de la especificación:

- Borrar la caché local `C:/Users/ubf0238/source/repos/DocumentIA/spike-embeddings-cache/` (contiene markdown de PRO). Pendiente de confirmación del usuario.
- La rama queda como registro o se borra, con confirmación.

Propuesta opcional, sin crear nada: si se quiere saber si el resultado cambia en la distribución real del corpus, medir el GPT baseline sobre una muestra de cal (o sobre ejecuciones operativas) y comparar con A en esa misma muestra. Solo tendría sentido junto con la revisión de la divergencia golden/operación de AB#100003; no cambia la decisión de esta prueba.

## 10. Anexo: C frente a A sobre todo cal (2026-09-28, posterior a la decisión)

A petición del usuario, tras el informe, se midió el enfoque C sobre los 1.576 documentos de cal (solo inferencia en DEV, 0 errores) para comparar A con un GPT en la distribución del corpus. Fuentes: `logprobs_cal.py` (ejecución, reanudable; salida en `eval/runs/cal-logprobs-gpt/resultados.csv`) y `comparar_cal.py` (comparación; A reentrenado con la partición train de `evaluar.py`).

| cal (n = 1.576) | A | C |
|---|---|---|
| Acierto TDN1 | **0,872** | 0,789 |
| ECE bruta | **0,029** | 0,192 |
| Confianza ≥ 0,9: cobertura / acierto | **61,7 % / 97,9 %** | 94,0 % / 81,0 % |
| Confianza ≥ 0,99: cobertura / acierto | 13,8 % / 100 % | 87,6 % / 83,5 % |

- McNemar A frente a C: solo A acierta en 203 documentos y solo C en 72; p = 1,3·10⁻¹⁵.
- Sin casi duplicados de train (vecino < 0,98, n = 1.417): A 0,863 y C 0,784; A con confianza ≥ 0,9 cubre el 60,1 % con un 97,9 % de acierto. Con vecino < 0,95 (n = 1.197): A 0,845, C 0,775, cobertura 57,4 % al 97,4 %.
- Familias con n ≥ 10 donde más gana A: ESCR (97 % frente a 66 %), TASA (98 % frente a 73 %), DOCN (97 % frente a 69 %), CERJ (74 % frente a 55 %), DOCA (62 % frente a 6 %). C no supera a A en más de 4 pp en ninguna.

Lectura:

- En la distribución del corpus, A cumple lo que O2 y O3 piden (ECE ≤ 0,05; cobertura ≥ 40 % con acierto ≥ 90 %) y supera a C. En el golden no: la decisión de §2 (**para**, con el árbitro acordado) no cambia, pero queda acotada al golden.
- Límites: C es el prompt compacto, no el GPT de producción (cuya medición operativa ronda el 86 % en AB#100003, otro conjunto y no comparable directamente); las etiquetas de cal y de train salen de la misma fuente (carpeta), así que A puede estar aprendiendo en parte el criterio de archivo; los umbrales 0,9 y 0,99 se aplican sobre la confianza bruta de A, sin calibrador.
- Siguiente paso acordado: medir el GPT de producción (pipeline completo en DEV) sobre cal y comparar con A en los mismos documentos, en una prueba aparte.

## 11. GPT de producción frente a A sobre todo cal (2026-09-29, AB#100775)

Cierra el límite principal de §10: se midió el GPT de producción con el pipeline completo de DEV sobre los mismos 1.576 documentos de cal. Montaje idéntico al de la golden `BASELINE-GPT4OMINI-DEV`: consola `DocumentIA.Batch.Evaluation`, recorte de 10 páginas, paralelismo 2, `ForceReprocess` (842 de los 1.576 hashes ya tenían ejecución en DEV y la deduplicación habría devuelto la clasificación antigua) y nombre de fichero sin prefijo de etiqueta. Run `eval/runs/20260928-215126-gpt-cal` (`eval/cal.csv`, lanzado con `eval/run_cal_dev.ps1`): 1.576 OK en dos pasadas, 0 × 429 y 12 documentos sin tipología, que cuentan como fallo. Comparación con `comparar_cal.py --gpt`.

| cal (n = 1.576) | A | GPT de producción |
|---|---|---|
| Acierto TDN1 | **0,872** | 0,839 |
| Acierto TDN2 | 0,615 | 0,600 |
| ECE bruta (TDN1) | **0,029** | 0,067 |
| Confianza ≥ 0,9: cobertura / acierto | **61,7 % / 97,9 %** | 89,6 % / 86,2 % |
| Confianza ≥ 0,7: cobertura / acierto | 79,9 % / 95,6 % | 98,0 % / 85,0 % |

- McNemar TDN1: solo A acierta en 139 documentos y solo el GPT en 86; p = 0,0005. TDN2: 183 frente a 160, p = 0,23 (sin diferencia).
- Sin casi duplicados de train: con vecino < 0,98 (n = 1.417), A 0,863 y GPT 0,832; con vecino < 0,95 (n = 1.197), A 0,845 y GPT 0,817.
- Familias (n ≥ 10) donde más gana A: TASA (98 % frente a 35 %; el GPT la clasifica como CERJ en 36 de 63), DOCA (62 % frente a 25 %; 10 como DEAC), DOCN (97 % frente a 66 %; 11 como ESCR), CERJ (74 % frente a 59 %). Donde más gana el GPT: PBLO (78 % frente a 61 %) y PRPE (94 % frente a 83 %).
- Coste real del GPT (`coste_gpt_cal.sql`): 1.562 ejecuciones persistidas, 39,7 M tokens y 9,16 EUR (0,0059 EUR por documento). El coste de DI no se ha leído (Cost Management de DEV con retraso); estimado ≈ 89 USD para 8.908 páginas facturables, sin reutilizar markdown porque `ForceReprocess` lo ignora.
- Incidencia: el worker de DEV cayó por OutOfMemory a mitad del run (tramo ESIN, PDF de más de 20 MB) y se recuperó solo en unos 30 minutos; el run se reanudó con `--resume` sin repetir documentos.

Lectura:

- En la distribución del corpus, A supera también al GPT de producción en TDN1 (3,3 pp, significativo) y empata en TDN2. La ventaja frente a C (8,3 pp) se reduce a menos de la mitad, pero se mantiene.
- El valor diferencial de A es la confianza: con umbral 0,9 resuelve el 62 % de los documentos al 98 %, mientras que la confianza del GPT apenas separa aciertos de fallos (86 % de acierto con confianza ≥ 0,9 frente al 84 % global).
- Las confusiones TASA→CERJ, DOCA→DEAC y DOCN→ESCR del GPT son sistemáticas y son objetivos de reglas de contraste del catálogo, con independencia de A.
- Siguen vigentes dos límites de §10: las etiquetas de cal y de train salen de la misma fuente (carpeta), y los umbrales se aplican sobre la confianza bruta de A. La decisión **para** de §2 sigue acotada al golden; en la distribución real los datos respaldan un híbrido (A con confianza ≥ 0,9 y el GPT para el resto), que queda como propuesta y no se ha medido.

## 12. Híbrido A + GPT de producción sobre cal (2026-09-30, AB#100779)

Mide el híbrido propuesto en §11 fuera de línea y a coste cero, sobre los mismos 1.576 documentos: si la confianza TDN1 de A alcanza el umbral se toma la predicción de A (TDN1 y TDN2) y, si no, la del GPT de producción del run `eval/runs/20260928-215126-gpt-cal`. Fuente: `hibrido_cal.py`.

| Umbral de A | Llamadas GPT ahorradas | TDN1 híbrido | TDN2 híbrido |
|---|---|---|---|
| 0,50 | 90,9 % | **0,896** | 0,640 |
| 0,60 | 86,1 % | 0,895 | 0,642 |
| 0,70 | 79,9 % | 0,887 | 0,643 |
| 0,90 | 61,7 % | 0,860 | 0,623 |
| solo A | — | 0,872 | 0,615 |
| solo GPT | 0 % | 0,839 | 0,600 |

- El punto planteado en §11 (umbral 0,9) mejora al GPT solo (+2,1 pp en TDN1; McNemar 39/5, p = 1,4·10⁻⁷) pero no a A solo (−1,2 pp, p = 0,18): A también supera al GPT en el tramo de baja confianza (≈70 % frente a 66,8 % con confianza < 0,9), así que derivar ese tramo al GPT no aporta acierto, solo reparte carga.
- El óptimo está en 0,5-0,6. Con umbral 0,6 el híbrido supera a los dos componentes con significación: en TDN1, +5,7 pp frente al GPT (111/23, p = 5·10⁻¹⁵) y +2,4 pp frente a A (63/28, p = 3·10⁻⁴); en TDN2, 0,642 frente a 0,600 del GPT (p = 4·10⁻⁵) y 0,615 de A (p = 6·10⁻⁶). Ahorra el 86 % de las llamadas GPT de clasificación (el 91 % con umbral 0,5, con TDN1 equivalente).
- Por familia (umbral 0,9, n ≥ 10): el híbrido mejora sobre todo DOCN (+25,7 pp), TASA (+12,7) y CERJ (+9,3); el GPT conserva ventaja en PBLO (−5,6) y DOCJ (−1,7).

Lectura:

- El valor del híbrido no es solo el coste: a umbral 0,6 gana en acierto a sus dos componentes, porque la confianza de A separa bien sus aciertos y el GPT solo aporta donde A duda.
- Cifras sobre cal (distribución del corpus), con los límites de §10-§11 (misma fuente de etiquetas, confianza bruta sin calibrador). El umbral definitivo se decide con datos de la fase de sombra.
- Continuación en ADO, bajo la Feature AB#99948: AB#100779 (híbrido en el orquestador, con ADR), AB#100780 (crecimiento y reentreno versionado), AB#100781 (promoción DEV → PRE → PRO por ai-artifacts; verificado el 2026-09-30 que los tres entornos tienen `text-embedding-3-large` v1 con los mismos nombres de deployment) y AB#100782 (regla de contraste TASA→CERJ del GPT, independiente de A).

## 13. Reentreno v2 con el corpus del share DOCIA (2026-11-03, AB#100780)

Primer crecimiento versionado del clasificador A. Diseño en el repo core (`docs/superpowers/specs/2026-11-03-reentreno-embeddings-v2-design.md`). Corpus: 638 ficheros en 29 carpetas por código TDN2 dejados por el equipo de GDC en `\srbsfsp01\VARIOS\DOCIA\para embeddings`; v1 no cubría 18 de esas 28 tipologías y en la sombra de DEV coincidía con el GPT el 83 % en las cubiertas y el 30 % en las no cubiertas.

Saneado e inventario (`inventario_manifiesto.py`, manifiesto por carpeta, sin depender del nombre del fichero):

- Fuera: ESIN-AI (2 docs, por debajo del mínimo de 5), el duplicado cruzado LIPR-06_3 = LIPR-13_31 (los dos ficheros) y una copia de cada duplicado MD5 dentro de carpeta. CERT-05-Etiqueta se funde en CERT-05. FIAV-06 se da de alta en DEV como `fiav.06` (solo clasificación) antes de exportar.
- Quedan 617 documentos nuevos en 27 TDN2: 496 a `train` y 121 a `hold2` (20 % estratificado, semilla 42, solo en clases con 10 o más documentos; `cal` y `golden` no cambian).
- Texto: 60 reutilizados de la BD (39 DEV, 21 PRO) y 557 por DI Layout en DEV (prebuilt-layout, tope 5 páginas, 1.608 páginas facturadas). Embeddings: 617 documentos, 1,32 M de tokens. 0 vacíos.

Entrenamiento (`exportar_modelo.py --version v2`): train de v1 (6.313) más train nuevo (496) = 6.809 documentos; 39 familias y 102 tipologías cubiertas (v1: 37 y 85). Mismo entrenador y mismos hiperparámetros que v1. El manifiesto añade `cortes` (`corpus-v1` 6.313, `share-2026-11-03` 496) y `fuenteEtiquetas` ("Documentos seleccionados y certificados por el equipo de GDC (share DOCIA, 2026-11-03)"); `calibrado` sigue en `false`. El loader de core ignora los campos nuevos (test `Parse_IgnoraCamposDesconocidosDelManifiesto`).

Puerta de calidad (`puerta_calidad.py`, condiciones: TDN1 de v2 en cal no inferior a v1 y TDN1 de v2 en hold2 no inferior a 0,80):

| Partición | Modelo | n | TDN1 | TDN2 | ECE | Cobertura ≥ 0,6 | Acierto ≥ 0,6 |
|---|---|---|---|---|---|---|---|
| cal | v1 | 1.576 | 87,2 % | 61,5 % | 0,029 | 86,1 % | 94,3 % |
| cal | v2 | 1.576 | **87,4 %** | 61,5 % | 0,033 | 86,5 % | 94,1 % |
| hold2 | v1 | 121 | 67,8 % | 28,1 % | 0,052 | 62,0 % | 85,3 % |
| hold2 | v2 | 121 | **90,9 %** | **82,6 %** | 0,117 | 85,1 % | 97,1 % |

Resultado: `PUERTA: PASA`. Por TDN2 en hold2 (v2): 100 % en 15 de las 24 clases con holdout (entre ellas CERA-53 n=9, NOTS-01 n=11, FIAV-06 n=4); por debajo de 80 %: CERT-19 50 % (n=2), COMU-84 66,7 % (n=3), DOCN-01 66,7 % (n=6), INRG-08 60 % (n=5), COMU-82 y LIPR-13 75 % (n=4 y 8). Detalle en `out/puerta-calidad-v2.json` (copia en core, `docs/auxiliares/temps/2026-11-03/`).

Lectura:

- En cal v2 no pierde nada frente a v1 (+0,2 pp TDN1, mismo TDN2): las clases nuevas no desplazan a las antiguas. La ganancia está donde se buscaba, en las tipologías que v1 no cubría (+23 pp TDN1 y +54 pp TDN2 en hold2).
- La ECE sube en hold2 (0,117): v2 está más seguro de lo que acierta en las clases nuevas, con pocos ejemplos por clase. Es el argumento de mantener `calibrado = false` y el modo `sombra`; el umbral se revisa con datos de sombra, no con hold2.
- hold2 tiene la misma fuente de etiquetas que train (GDC) y texto de DI en el 90 % de los casos frente al markdown de la pipeline; es una medida de cobertura, no de paridad con producción.

Publicación en DEV (2026-11-03, con autorización): `modelos/clasificador-embeddings/v2/clasificador-embeddings-v2.json` (13.263.817 B, MD5 `JNnBdj/5cjO17motLTO3Dw==`) y `paridad-v2.json` en `srbstgdevdocai/documentai`; fila 1026 de `ModeloConfigs` apuntada a v2 con el script `scripts/migrations/clasificador-embeddings/03-modeloconfig-embeddings-v2.sql` de core (backup `ModeloConfigs__bak_20261103_124828`), `Modo` y `Restringido.Modo` siguen en `sombra`. v1 se conserva en el blob. PRE y PRO por el cauce de AB#100781.

Reproducir: `inventario_manifiesto.py --corpus C:/Users/ubf0238/source/repos/DocumentIA/corpus-embeddings-v2 --origen share-2026-11-03` → `texto.py --inventario CACHE/inventario_v2.csv` → `di_layout.py --inventario ... --lanzar` → `embeddings.py` → `exportar_modelo.py --inventario ... --version v2 --fuente-etiquetas "..."` → `puerta_calidad.py --v1 out/clasificador-embeddings-v1.json --v2 out/clasificador-embeddings-v2.json --inventario ...`. Pendiente: los 15 HTTP 400 del endpoint de embeddings vistos en la sombra de v1 (Bug AB#101245, hipótesis sin verificar: tope de 8.192 tokens frente al recorte por caracteres). Dos ficheros de los que depende v2 no están en git: `C:/Users/ubf0238/source/repos/DocumentIA/spike-embeddings-cache/inventario_v2.csv` (SHA256 `45ea2131bac2cb9e6038ce982b326b03100e75cf22c6af4debc6edb5dc77969c`) y `eval/clasificador-embeddings/out/tipologias-dev.json` (SHA256 `6889dded9069c21eb9ab94de05a64009c93d7d25a028be47a1a296fb7453f992`). Nota: `texto_origen.csv` y `pendientes_di.csv` de la caché reflejan siempre el último inventario con el que se ejecutó `texto.py`; para volver al flujo v1 basta con relanzar `texto.py` sin `--inventario`. Para el siguiente corte, `inventario_manifiesto.py` admite `--base` y `--salida` y conserva el `origen` de las filas base.

## 14. Reentreno v3 con el Lote2 del share DOCIA (2026-11-05, AB#101313)

Segundo corte incremental sobre v2 (§13). Diseño en el repo core (`docs/superpowers/specs/2026-11-05-reentreno-embeddings-v3-design.md`). Corpus: 692 PDF (745 MB) en 20 carpetas por código TDN2 dejados por el equipo de GDC el 2026-11-04 en `\srbsfsp01\VARIOS\DOCIA\para embdeddings\Lote2`. De esos 20 códigos, 10 no tenían ningún documento en el train de v2 y 6 tenían entre 1 y 5.

Inventario (`inventario_manifiesto.py --base inventario_v2.csv --origen share-2026-11-04-lote2 --holdout hold3`; las filas de v2 conservan partición y origen):

- Fuera: 7 duplicados MD5 dentro de carpeta y 8 ficheros ya presentes en v1 o en el lote 1. Ninguna clase por debajo del mínimo de 5.
- Quedan 677 documentos nuevos en 20 TDN2: 543 a `train` y 134 a `hold3` (20 % estratificado, semilla 42; `cal`, `golden` y `hold2` no cambian). El holdout va en partición propia para medir solo documentos que v2 no vio; `hold2` queda como control de regresión.
- Texto: 2 reutilizados de la BD de PRO (ESCR-06_34, ESIN-27_2) y 674 por DI Layout en DEV (prebuilt-layout, tope 5 páginas, 1.813 páginas facturables estimadas sobre 677 pendientes, de los que 2 eran los ESIN-34 de v1 sin fichero; ~19 USD). Un PDF falló con HTTP 400: `ESCR-06/ESCR-06_39.pdf` (16,5 MB) está truncado en el propio share (mismo MD5 que la copia local; pypdf: "Stream has ended unexpectedly"); se excluye y ESCR-06 queda con 39 documentos. Embeddings: 676 documentos, 1,14 M de tokens, 0 vacíos.

Entrenamiento (`exportar_modelo.py --version v3`): train de v2 (6.809) más train nuevo (542) = 7.351 documentos; 41 familias y 117 tipologías cubiertas (v2: 39 y 102). Mismo entrenador e hiperparámetros. Manifiesto con tres cortes (`corpus-v1` 6.313, `share-2026-11-03` 496, `share-2026-11-04-lote2` 542) y `fuenteEtiquetas` "Documentos seleccionados y certificados por el equipo de GDC (share DOCIA, lotes 2026-11-03 y 2026-11-04)"; `calibrado` sigue en `false`.

Puerta de calidad (`puerta_calidad.py --anterior v2 --nuevo v3 --holdout hold3`):

| Partición | Modelo | n | TDN1 | TDN2 | ECE | Cobertura ≥ 0,6 | Acierto ≥ 0,6 |
|---|---|---|---|---|---|---|---|
| cal | v2 | 1.576 | 87,4 % | 61,5 % | 0,033 | 86,5 % | 94,1 % |
| cal | v3 | 1.576 | 87,1 % | 61,5 % | 0,026 | 86,2 % | 94,0 % |
| hold2 | v2 | 121 | 90,9 % | 82,6 % | 0,117 | 85,1 % | 97,1 % |
| hold2 | v3 | 121 | **91,7 %** | 81,8 % | 0,129 | 84,3 % | 97,1 % |
| hold3 | v2 | 134 | 53,0 % | 6,7 % | 0,122 | 50,7 % | 72,1 % |
| hold3 | v3 | 134 | **95,5 %** | **93,3 %** | 0,124 | 88,1 % | 97,5 % |

La primera ejecución dio `PUERTA: FALLA` por el criterio de cal tal como estaba (v3 no podía bajar nada frente a v2). Análisis documento a documento (copia en core, `docs/auxiliares/temps/2026-11-05/analisis-cal-perdidos-v3.txt`): 23 documentos cambian de resultado, 14 a favor de v2 y 9 a favor de v3 (McNemar exacto p = 0,40); los 14 perdidos eran casos de frontera (confianza de v2 entre 0,19 y 0,61; 9 siguen por debajo de 0,6 en v3) y solo 5 caen hacia clases del lote 2 (CERJ-63, DOCI-07, CERA-14 dos veces, LIPR-05); el resto es vaivén entre familias ya confundidas (DOCJ/SERE, SERE/PBLO, TASA/CERJ) y los 9 ganados son el espejo de esos pares. Decisión del usuario (2026-11-05): el criterio de cal pasa a "no bajar más de 0,5 pp frente al anterior" (por debajo de la desviación muestral de cal, ±0,85 pp), parámetro `--tolerancia-cal` de la puerta (0,005 por defecto). Con ese criterio, `PUERTA: PASA`. Riesgo asumido: acumulación entre versiones; serie de cal TDN1 hasta ahora: v1 87,2 %, v2 87,4 %, v3 87,1 %.

Por TDN2 en hold3 (v3): 100 % en 15 de las 20 clases; por debajo: DOCJ-19 66,7 % (n=6), DOSS-02 y ESIN-42 80 % (n=5), FICH-02 y FICH-11 85,7 % (n=7). Detalle en `out/puerta-calidad-v3.json` (copia en core, `docs/auxiliares/temps/2026-11-05/`).

Lectura: la ganancia está donde se buscaba (+42 pp TDN1 y +87 pp TDN2 en las 20 tipologías del lote 2) sin mover hold2 ni, en la práctica, cal. La ECE de hold3 (0,124) repite el patrón de v2: pocos ejemplos por clase nueva, modelo más seguro de lo que acierta; se mantiene `calibrado = false` y el modo `sombra`.

Publicación en DEV (2026-11-05, con autorización): `modelos/clasificador-embeddings/v3/clasificador-embeddings-v3.json` (14.443.115 B, MD5 `r4LpXZLmM6S6EEXYt/hfkA==`) y `paridad-v3.json` (703.140 B) en `srbstgdevdocai/documentai`; fila 1026 de `ModeloConfigs` apuntada a v3 con `scripts/migrations/clasificador-embeddings/04-modeloconfig-embeddings-v3.sql` de core (backup `ModeloConfigs__bak_20261105_094110`); `Modo` y `Restringido.Modo` siguen en `sombra`. v1 y v2 se conservan en el blob (rollback: ejecutar el 03). PRE y PRO por el cauce de AB#100781.

Reproducir: `inventario_manifiesto.py --corpus C:/Users/ubf0238/source/repos/DocumentIA/corpus-embeddings-v3 --base CACHE/inventario_v2.csv --salida CACHE/inventario_v3.csv --origen share-2026-11-04-lote2 --holdout hold3` → `texto.py --inventario CACHE/inventario_v3.csv` → `di_layout.py --inventario ... --lanzar --max-paginas 5` → `embeddings.py --inventario ...` → `exportar_modelo.py --inventario ... --tipologias out/tipologias-dev.json --version v3 --fuente-etiquetas "..."` → `puerta_calidad.py --anterior out/clasificador-embeddings-v2.json --nuevo out/clasificador-embeddings-v3.json --inventario ... --holdout hold3 --salida out/puerta-calidad-v3.json`. Fuera de git: `C:/Users/ubf0238/source/repos/DocumentIA/spike-embeddings-cache/inventario_v3.csv` (SHA256 `d725524eee4752570a765f6e347854f54ee89f4bae2957128644b966e03f9f1c`), el mismo `out/tipologias-dev.json` de v2 (los 20 códigos ya existían en DEV) y los artefactos `out/clasificador-embeddings-v3.json` (SHA256 `d1663e4d6a9ef79ce21c8449880372f9c534e9ed36aab95f8ce610cf6301fbaa`), `out/paridad-v3.json` (`4a5f13557274e65268840670710b3a7c44fcc73d4d120b97a3db0b9c8f887309`) y `out/puerta-calidad-v3.json` (`adb51458ea2771338a4ff62ed61a80fa420d3f765b1e7b64a937b581fc38634c`). Aviso: al repetir el comando de §13 con la puerta actual, `out/puerta-calidad-v2.json` se reescribe con las claves nuevas (`anterior`/`nuevo`, `hold2_nuevo_por_tdn2`) en lugar de `v1`/`v2`.

## 15. Reentreno v4 con el Lote3 del share DOCIA (2026-11-18, AB#101405)

Tercer corte incremental sobre v3 (§14). Diseño en el repo core (`docs/superpowers/specs/2026-11-18-reentreno-embeddings-v4-design.md`). Corpus: 561 ficheros (533 PDF y 28 JPG, 617 MB) en 20 carpetas por código TDN2 dejados por el equipo de GDC el 2026-11-18 en `\\srbsfsp01\VARIOS\DOCIA\para embdeddings\Lote3`, con nombres `CODIGO_ (n).pdf` (a veces `.PDF`), que el inventario admite. De esos 20 códigos, 6 no tenían ningún documento en el train de v3 (CONV-01, FICH-04, FOTO-05, LICM-15, PRPE-07, SEGU-11) y 8 tenían entre 1 y 5. El usuario fija desde este corte una cadencia de un lote cada 7-10 días.

Inventario (`inventario_manifiesto.py --base inventario_v3.csv --origen share-2026-11-18-lote3 --holdout hold4`; las filas de v3 conservan partición y origen):

- Fuera: 4 duplicados SHA256 dentro de carpeta (CERT-22, PRPE-07 ×3), 4 ficheros ya presentes en v1 o en el lote 1 (CERJ-25 ×2, CERT-22 ×2), un `Thumbs.db` y la carpeta **FOTO-05** completa (28 JPG; ver abajo). Ninguna clase por debajo del mínimo de 5.
- Quedan 525 documentos nuevos en 19 TDN2: 421 a `train` y 104 a `hold4` (20 % estratificado, semilla 42; `cal`, `golden`, `hold2` y `hold3` no cambian).
- Texto: 2 reutilizados de la BD de PRO y 551 por DI Layout en DEV (prebuilt-layout, tope 5 páginas; 554 pendientes con 1.939 páginas facturables estimadas, ~20 USD, de los que 3 eran restos antiguos sin fichero en este corpus: los dos ESIN-34 de v1 y el ESCR-06_39 truncado de v3). DI: 533 con texto, 18 vacíos (todos JPG de FOTO-05), 3 errores (los restos). Embeddings: 525 documentos, 1,28 M de tokens, 0 vacíos.
- **FOTO-05 (opción A, decisión por dato)**: de las 28 fotografías, DI no devuelve texto en 18, y 9 traen restos de rótulos de 18-48 caracteres; solo 1 pasa de 200 caracteres. Esos 10 restos sí habrían producido vector y el entrenador habría visto 6 documentos en train, así que la carpeta se añade a `EXCLUIR_CARPETAS` de `inventario_manifiesto.py` (con test) y el inventario se regenera. El clasificador por embeddings no cubre fotografías; siguen en el GPT.

Entrenamiento (`exportar_modelo.py --version v4`): train de v3 (7.351) más train nuevo (421) = 7.772 documentos; 44 familias y 129 tipologías cubiertas (v3: 41 y 117). Mismo entrenador e hiperparámetros. Manifiesto con cuatro cortes (`corpus-v1` 6.313, `share-2026-11-03` 496, `share-2026-11-04-lote2` 542, `share-2026-11-18-lote3` 421) y `fuenteEtiquetas` "Documentos seleccionados y certificados por el equipo de GDC (share DOCIA, lotes 2026-11-03, 2026-11-04 y 2026-11-18)"; `calibrado` sigue en `false`.

Puerta de calidad (`puerta_calidad.py --anterior v3 --nuevo v4 --holdout hold4`; hold3 medido aparte como control con `--holdout hold3`):

| Partición | Modelo | n | TDN1 | TDN2 | ECE | Cobertura ≥ 0,6 | Acierto ≥ 0,6 |
|---|---|---|---|---|---|---|---|
| cal | v3 | 1.576 | 87,1 % | 61,5 % | 0,026 | 86,2 % | 94,0 % |
| cal | v4 | 1.576 | 86,7 % | 61,3 % | 0,026 | 86,5 % | 93,5 % |
| hold2 | v3 | 121 | 91,7 % | 81,8 % | 0,129 | 84,3 % | 97,1 % |
| hold2 | v4 | 121 | **92,6 %** | 81,8 % | 0,138 | 83,5 % | 97,0 % |
| hold3 | v3 | 134 | 95,5 % | 93,3 % | 0,124 | 88,1 % | 97,5 % |
| hold3 | v4 | 134 | 94,8 % | 92,5 % | 0,122 | 87,3 % | 97,4 % |
| hold4 | v3 | 104 | 44,2 % | 4,8 % | 0,214 | 56,7 % | 67,8 % |
| hold4 | v4 | 104 | **82,7 %** | **82,7 %** | 0,080 | 84,6 % | 89,8 % |

`PUERTA: PASA`: cal baja 0,4 pp (dentro de la tolerancia de 0,5 pp fijada en §14) y hold4 supera el 80 %. Por TDN2 en hold4 (v4): 100 % en 13 de las 19 clases; por debajo: CULC-03 0 % (n=6), PRYT-11 33,3 % (n=6), PRPE-07 42,9 % (n=7), CERJ-25 50 % (n=4), FICH-08 75 % (n=4), CERA-22 83,3 % (n=6). Detalle en `out/puerta-calidad-v4.json` (copia en core, `docs/auxiliares/temps/2026-11-18/`).

**Por qué baja cal versión a versión.** Serie de TDN1 en cal recalculada con los cuatro artefactos sobre los mismos 1.576 documentos: v1 87,25 % (37 clases TDN1), v2 87,37 % (39), v3 87,06 % (41), v4 86,68 % (44). Entre v3 y v4 cambian de resultado 10 documentos: 8 a favor de v3 y 2 a favor de v4 (McNemar exacto p = 0,11). Los 8 perdidos tenían en v3 una confianza mediana de 0,39 (frontera) salvo ESIN-40 (0,89), que v4 atribuye a CULC-03 con un vecino del lote 3 a 0,877; los otros 7 se mueven entre familias ya confundidas (CERJ/INRG, ESIN/TASA, NOTS/CERJ, PRPE/ESIN) y sus vecinos más cercanos son de `corpus-v1` (23 de 24). La causa es sobre todo estructural, no un defecto del lote: cal solo contiene documentos de la distribución original, así que las clases nuevas que no están en cal solo pueden restarle aciertos, mientras que los documentos nuevos de clases que ya existían pueden sumar o restar (de v1 a v2 cal subió 0,12 pp, y uno de los 2 ganados de v4, CERJ-11, lo gana por un vecino CERJ-25 del lote 3). El saldo depende de la mezcla de cada lote, y en los lotes 2 y 3 ha sido negativo; la ganancia se mide en los holdouts nuevos (hold4: de 44,2 % a 82,7 % TDN1). El acierto en la zona que importa para el híbrido (confianza ≥ 0,6) se mantiene en 93,5-94 %. Acumulado desde v2 (dos cortes): -0,7 pp; desde v1 (tres cortes): -0,6 pp. Opciones para la siguiente iteración, sin decidir: (a) enriquecer cal con documentos de las clases nuevas para que la métrica no sea unilateral; (b) añadir un tope acumulado frente a v2 además de la tolerancia por versión (el usuario descartó un suelo absoluto el 2026-11-05); (c) seguir midiendo la sombra. Análisis en core, `docs/auxiliares/temps/2026-11-18/analisis-cal-perdidos-v4.txt` (script `analisis_cal_v3_v4.py` en la misma carpeta).

**Última foto de la sombra de v3** (DEV, bloques 1-5 de `scripts/analysis/sombra-embeddings.sql` filtrados a `VersionModelo = 'v3'`, 2026-11-18 10:02): 970 ejecuciones del 05/11 al 18/11, 0 errores, latencia P50 299 ms / P90 589 / P99 870. No sirve para medir el tráfico real: 902 ejecuciones son del 17/11 y 852 de ellas llevan el patrón de nombre del golden (prueba de gpt-5.6-luna, AB#99934, control y candidato sobre los 467), y solo ~26 son documentos de usuarios. El acuerdo A/GPT que sale (0,62 en confianza ≥ 0,9; cobertura 0,26 a 0,9) refleja la distribución del golden, donde A rinde peor que en cal (§6-7). Copia en core, `docs/auxiliares/temps/2026-11-18/sombra-v3.txt`. La sombra de v4 arranca limpia desde la publicación.

Publicación en DEV (2026-11-18, con autorización): `modelos/clasificador-embeddings/v4/clasificador-embeddings-v4.json` (15.291.740 B, MD5 `D4pAmIk65hutLezcu/9BFg==`) y `paridad-v4.json` (704.076 B) en `srbstgdevdocai/documentai`; fila 1026 de `ModeloConfigs` apuntada a v4 con `scripts/migrations/clasificador-embeddings/05-modeloconfig-embeddings-v4.sql` de core (backup `ModeloConfigs__bak_20261118_110058`); `Modo` y `Restringido.Modo` siguen en `sombra`. Ejecución de verificación en DEV: 12130 (11:04 UTC, confianza 0,974, decisión DerivarGpt) con `VersionModelo = v4`. v1-v3 se conservan en el blob (rollback: ejecutar el 04). PRE y PRO por el cauce de AB#100781.

Reproducir: `inventario_manifiesto.py --corpus C:/Users/ubf0238/source/repos/DocumentIA/corpus-embeddings-v4 --base CACHE/inventario_v3.csv --salida CACHE/inventario_v4.csv --origen share-2026-11-18-lote3 --holdout hold4` → `texto.py --inventario CACHE/inventario_v4.csv` → `di_layout.py --corpus ... --lanzar --max-paginas 5` → `texto.py --sin-bd --inventario CACHE/inventario_v4.csv` (refresca `texto_origen.csv` con el markdown de DI) → `embeddings.py` (sin argumentos: lee `texto_origen.csv`) → `exportar_modelo.py --inventario ... --tipologias out/tipologias-dev.json --version v4 --fuente-etiquetas "..."` → `puerta_calidad.py --anterior out/clasificador-embeddings-v3.json --nuevo out/clasificador-embeddings-v4.json --inventario ... --holdout hold4 --salida out/puerta-calidad-v4.json`. Fuera de git: `C:/Users/ubf0238/source/repos/DocumentIA/spike-embeddings-cache/inventario_v4.csv` (SHA256 `ec6943b3d67c25a6bceca20bdf1c4b2224041d635f6ed08c06098e083b9d1e3b`), el mismo `out/tipologias-dev.json` de v2 (los 20 códigos ya existían en DEV) y los artefactos `out/clasificador-embeddings-v4.json` (SHA256 `a67f9952bdb51a674afdd7609df573f44d85a745f82fb0674fa6a7215bd7250a`), `out/paridad-v4.json` (`f5b1f95743f8f5feefe265043f06d429e63e83f9b726a45781f5797ea6c1b22b`) y `out/puerta-calidad-v4.json` (`b7b1ca2360d621bf05d27a748582f3f872b742fcf504a2ca49b23f4ff9139367`).

## 16. Cal ampliada en la puerta de calidad (2026-11-18, AB#101418)

Decisión del usuario al cerrar v4 (§15): la serie de TDN1 en `cal` baja versión a versión (87,25 / 87,37 / 87,06 / 86,68 % con 37 / 39 / 41 / 44 clases TDN1) en buena parte por construcción, porque `cal` solo contiene documentos de la distribución original y las tipologías que GDC añade lote a lote no están en ella. Se enriquece la condición de regresión con documentos de esas clases sin reentrenar nada ni gastar en DI: la **cal ampliada** es `cal` más los holdouts de los cortes **anteriores** al que se evalúa (hoy `hold2` y `hold3`; en el siguiente corte también `hold4`), documentos que ningún modelo ha visto en train y que ya tienen texto y vector en la caché. El holdout del corte evaluado queda fuera de la cal ampliada y conserva su condición propia del 80 %: el modelo anterior no vio esas clases, así que incluirlo haría pasar cualquier versión y taparía una regresión real. La tolerancia (0,5 pp) y el mínimo del holdout (80 %) no cambian. `cal` original se sigue imprimiendo en cada puerta como serie histórica, sin ser condición. Diseño en el repo core (`docs/superpowers/specs/2026-11-18-puerta-cal-ampliada-design.md`).

Implementación (`puerta_calidad.py`): función `particiones_cal_ampliada(inv, holdout)` (devuelve `cal` más los holdouts `hold<k>` del inventario con `k` menor que el número de `--holdout`, ordenados; exige el formato `hold<n>`) y flag `--cal-ampliada`, que evalúa la partición virtual `cal_ampliada` para anterior y nuevo, la imprime tras `cal` y la usa en el veredicto. El JSON lleva siempre `condicion_cal` (`cal` o `cal_ampliada`, clave nueva desde esta versión) y, con el flag, `cal_ampliada` con `particiones`, `anterior` y `nuevo`. Sin el flag la salida y el JSON son los de §13-§15 (comprobado repitiendo la puerta de §15: única diferencia, `condicion_cal = cal`). Si el inventario contiene holdouts posteriores al evaluado, la puerta avisa (`AVISO: ... holdouts posteriores`): es la señal de que `--holdout` no es el del corte nuevo, el descuido que la revisión final señaló como riesgo (con `--holdout hold3` sobre el inventario v4, la ampliada queda en `cal` ∪ `hold2`, n = 1.697, y `hold4` fuera). El motivo de un `PUERTA: FALLA` nombra la condición que falla (`cal` o `cal_ampliada`). Tests: solo entran holdouts anteriores (`hold4` → `cal`, `hold2`, `hold3`; `hold3` → `cal`, `hold2`; `hold2` → `cal`), nombre sin número rechazado, etiqueta del veredicto.

Referencia v3→v4 con el flag (`puerta_calidad.py --anterior out/clasificador-embeddings-v3.json --nuevo out/clasificador-embeddings-v4.json --inventario CACHE/inventario_v4.csv --holdout hold4 --cal-ampliada --salida out/puerta-calidad-v4-cal-ampliada.json`):

| Partición | Modelo | n | TDN1 | TDN2 | ECE | Cobertura ≥ 0,6 | Acierto ≥ 0,6 |
|---|---|---|---|---|---|---|---|
| cal | v3 | 1.576 | 87,1 % | 61,5 % | 0,026 | 86,2 % | 94,0 % |
| cal | v4 | 1.576 | 86,7 % | 61,3 % | 0,026 | 86,5 % | 93,5 % |
| cal ampliada (cal + hold2 + hold3) | v3 | 1.831 | 88,0 % | 65,2 % | 0,036 | 86,2 % | 94,4 % |
| cal ampliada (cal + hold2 + hold3) | v4 | 1.831 | 87,7 % | 64,9 % | 0,036 | 86,3 % | 94,0 % |
| hold4 | v3 | 104 | 44,2 % | 4,8 % | 0,214 | 56,7 % | 67,8 % |
| hold4 | v4 | 104 | 82,7 % | 82,7 % | 0,080 | 84,6 % | 89,8 % |

`PUERTA: PASA` con la cal ampliada (−0,3 pp, dentro de la tolerancia). La decisión de publicar v4 ya estaba tomada con la puerta de §15; esta tabla es la referencia de arranque de la serie ampliada, que a partir de v5 se compara sobre `cal` ∪ `hold2` ∪ `hold3` ∪ `hold4`. Serie original de `cal` a seguir imprimiendo: v1 87,25 / v2 87,37 / v3 87,06 / v4 86,68 %. Artefacto `out/puerta-calidad-v4-cal-ampliada.json` (SHA256 `1c737f4930944ca828b7e91c0d72eb2a1ac2de82e4da4d67a5ef7e2e3f3af049`; copia en core, `docs/auxiliares/temps/2026-11-18/`).

Para el siguiente corte (v5, Lote4): la puerta se lanza siempre con `--cal-ampliada`; el resto del flujo es el de §15. Desde v5 el flujo completo de cada corte (parámetros, comandos, comprobaciones, publicación y cierre) está en `RUNBOOK_CORTES.md` (AB#101421). Limitaciones conocidas: la cal ampliada mezcla tráfico real (cal, 2026-09) con documentos limpios seleccionados por GDC (holdouts), así que su nivel absoluto no es comparable con el de `cal`; lo que se vigila es la diferencia anterior/nuevo sobre el mismo conjunto. Además, al dejar `cal` de ser condición, una caída concentrada en `cal` se diluye con los holdouts (hoy el 14 % del conjunto, con aciertos del 92-95 %): en este corte, una bajada de unos 0,58 pp solo en `cal` habría pasado la puerta, y esa dilución crece con cada holdout que se añade. Por eso la serie de `cal` original se sigue imprimiendo y se vigila a mano.
## 17. Reentreno v5 con el Lote4 del share DOCIA (2026-11-25, AB#101564)

Cuarto corte incremental sobre v4 (§15), el primero que sigue `RUNBOOK_CORTES.md` (§16, AB#101421): PBI más esta sección, sin spec ni plan propios. Corpus: 357 ficheros (344 PDF, 3 PPTX en ESIN-80, 9 XLS y 1 XLSX en INLI-03; 1,08 GB) en 15 carpetas por código TDN2, copiados por el usuario el 2026-11-25 a `\\srbsfsp01\VARIOS\DOCIA\para embdeddings\Lote4` (el Lote3 se retiró del share). Frente al train de v4: 6 códigos sin ningún documento (DOCT-15, ESIN-86, FACT-16, INLI-03, MEMO-19, PLAP-02), 6 con 1-4 (ESCR-03, ESIN-02, ESIN-18, ESIN-32, ESIN-80, ESIN-92) y 3 con más (DOCN-01 24, ESIN-90 6, ESIN-45 0 en train y 1 en otra partición). Tres códigos existían en `CatalogoTdn2` de DEV pero no como tipología (DOCT-15, ESIN-02, ESIN-45).

Decisiones del usuario que el runbook no cubría (2026-11-25), ya aplicadas:

- **Ficheros Office**: el inventario admite `.pptx` y `.xlsx` (`EXTENSIONES`, Batch b1e88eb, con test), porque DI Layout los analiza con la misma llamada (`base64Source`); el `.xls` binario sigue fuera y se convirtió a PDF con Excel (COM, `ExportAsFixedFormat`) en copias `INLI-03_ (n)-xls.pdf` dentro del corpus local (los 9 originales quedan excluidos por extensión). Sin esto INLI-03 caía por debajo del mínimo de 5 (solo 3 PDF).
- **Altas en DEV**: `scripts/database/seed-tipologias-ab101564.sql` de core (copia del de `fiav.06`, §13) creó `doct.15`, `esin.02`, `esin.45` y, además, `cerj.71` como tipologías solo clasificación; CERJ-71 («Certificado de Índice de Referencia de Precios de Alquiler», glosario TDN2 de Gestión Documental, nivel LOPD MEDIA) no existía en `CatalogoTdn2` y el mismo script lo insertó bajo CERJ (`Tdn1Id` 12). El Lote4 no trae documentos CERJ-71, así que v5 no cubre esa clase: el alta sirve al clasificador GPT. La fila nueva de `CatalogoTdn2` no viaja por ConfigSeed (AB#101075): pendiente para PRE y PRO. `out/tipologias-dev.json` regenerado con `sql/tipologias-pares-tdn.sql` (232 entradas; el de v2 tenía 228).

Inventario (`inventario_manifiesto.py --corpus C:/Users/ubf0238/source/repos/DocumentIA/corpus-embeddings-v5 --base CACHE/inventario_v4.csv --salida CACHE/inventario_v5.csv --origen share-2026-11-25-lote4 --holdout hold5`):

- Fuera: 9 `.xls` por extensión, 5 duplicados SHA256 dentro de carpeta (DOCN-01_5, DOCN-01_7, ESIN-02_21, FACT-16_4, FACT-16_9), 2 ya presentes en cortes anteriores con la misma etiqueta (ESIN-45_9, ESIN-90_24) y, retirado a mano del corpus, `INLI-03_ (9)-xls.pdf`: su texto es idéntico al de `(1)-xls.pdf` (8.444 caracteres, hashes distintos solo por los metadatos del PDF exportado) y el inventario los había repartido entre `hold5` y `train`. Ningún `Thumbs.db`, ninguna clase por debajo del mínimo, ningún `ya_en_v1` con etiqueta distinta. Revisión de `EXCLUIR_CARPETAS`: ninguna carpeta de imágenes ni con texto escaso (mínimo por carpeta 580 caracteres, MEMO-19_12; ningún documento del lote por debajo de 200); ESIN-AI y FOTO-05 siguen excluidas.
- Quedan 349 documentos nuevos en 15 TDN2: 278 a `train` y 71 a `hold5` (20 % estratificado, semilla 42; `cal`, `golden` y `hold2`-`hold4` no cambian). Por TDN2: ESIN-86 30, DOCN-01 29, ESCR-03 29, ESIN-92 29, DOCT-15 28, PLAP-02 26, ESIN-02 25, ESIN-18 25, ESIN-90 23, MEMO-19 23, ESIN-45 21, ESIN-80 21, ESIN-32 15, FACT-16 13, INLI-03 12.
- Texto: ninguno reutilizable de la BD (ningún hash del lote estaba ingerido). DI Layout en DEV en dos pasadas (`di_layout.py --corpus ... --lanzar --max-paginas 5`; la segunda, de 16 documentos, para los Office y los xls convertidos que entraron tras ampliar `EXTENSIONES`): 350 documentos, 1.419 páginas facturables, ≈ 14 USD; 0 vacíos; 3 errores esperados de restos antiguos sin fichero en este corpus (los dos ESIN-34 de v1 y el ESCR-06_39 truncado del Lote2). Embeddings (`embeddings.py`): 349 documentos, 753.978 tokens.

Entrenamiento (`exportar_modelo.py --inventario CACHE/inventario_v5.csv --tipologias out/tipologias-dev.json --version v5 --fuente-etiquetas "Documentos seleccionados y certificados por el equipo de GDC (share DOCIA, lotes 2026-11-03, 2026-11-04, 2026-11-18 y 2026-11-25)"`): train de v4 (7.772) más train nuevo (278) = 8.050 documentos; 47 familias y 143 tipologías cubiertas (v4: 44 y 129). Mismo entrenador e hiperparámetros. Manifiesto con cinco cortes (`corpus-v1` 6.313, `share-2026-11-03` 496, `share-2026-11-04-lote2` 542, `share-2026-11-18-lote3` 421, `share-2026-11-25-lote4` 278); `calibrado` sigue en `false`.

Puerta (`puerta_calidad.py --anterior out/clasificador-embeddings-v4.json --nuevo out/clasificador-embeddings-v5.json --inventario CACHE/inventario_v5.csv --holdout hold5 --cal-ampliada --salida out/puerta-calidad-v5.json`), lanzada como toca: fila `cal_ampl.` impresa, sin `AVISO` de holdouts posteriores, `condicion_cal = cal_ampliada` y `holdout = hold5` en el JSON.

| Partición | Modelo | n | TDN1 | TDN2 | ECE | Cobertura ≥ 0,6 | Acierto ≥ 0,6 |
|---|---|---|---|---|---|---|---|
| cal (serie, no es condición) | v4 | 1.576 | 86,7 % | 61,3 % | 0,026 | 86,5 % | 93,5 % |
| cal (serie, no es condición) | v5 | 1.576 | 86,7 % | 61,2 % | 0,027 | 85,6 % | 93,8 % |
| cal ampliada (cal + hold2 + hold3 + hold4) | v4 | 1.935 | 87,4 % | 65,9 % | 0,035 | 86,3 % | 93,8 % |
| cal ampliada (cal + hold2 + hold3 + hold4) | v5 | 1.935 | 87,5 % | 65,9 % | 0,040 | 85,5 % | 94,0 % |
| hold2 | v4 / v5 | 121 | 92,6 % / 92,6 % | 81,8 % / 81,8 % | 0,138 / 0,136 | 83,5 % / 85,1 % | 97,0 % / 97,1 % |
| hold3 | v4 / v5 | 134 | 94,8 % / 95,5 % | 92,5 % / 92,5 % | 0,122 / 0,140 | 87,3 % / 86,6 % | 97,4 % / 97,4 % |
| hold4 | v4 / v5 | 104 | 82,7 % / 83,7 % | 82,7 % / 83,7 % | 0,080 / 0,093 | 84,6 % / 83,7 % | 89,8 % / 89,7 % |
| hold5 | v4 | 71 | 60,6 % | 4,2 % | 0,112 | 53,5 % | 81,6 % |
| hold5 | v5 | 71 | 88,7 % | 78,9 % | 0,140 | 74,6 % | 94,3 % |

`PUERTA: PASA` (cal ampliada +0,2 pp; hold5 88,7 % ≥ 80 %). Serie de `cal` original: 87,25 / 87,37 / 87,06 / 86,68 / **86,74** % con 37 / 39 / 41 / 44 / 47 clases TDN1: primer corte en que no baja (+0,06 pp); acumulado desde v2, −0,63 pp. Clases flojas en `hold5` (TDN1 < 80 %): DOCT-15 50 % (n = 6), INLI-03 0 % (n = 2) y ESIN-32 66,7 % (n = 3); DOCN-01 83,3 % (n = 6) y PLAP-02 80 % (n = 5) justo en el umbral; las otras 10 al 100 %. Detalle en `out/puerta-calidad-v5.json` (copia en core, `docs/auxiliares/temps/2026-11-25/`, con `puerta.v5.log` e `inventario-v5-excluidos.csv`).

**Foto de la sombra de v4** (DEV, 2026-11-18 11:04 a 2026-11-25 15:56 UTC, ejecuciones con `VersionModelo = 'v4'`, sin reutilizadas por duplicado): 1.725 ejecuciones, de las que 1.501 llevan el patrón de nombre del golden o `SubmittedBy` de format-verification y 224 son reales; 0 errores en el bloque Embeddings; en las reales, la tipología de A coincide con la del GPT en 70 (31 %). Es una foto, no una medición: el tráfico real sigue siendo escaso (pruebas E2E, sintéticos y muestras de luna).

Publicación en DEV (2026-11-25, con autorización): `modelos/clasificador-embeddings/v5/clasificador-embeddings-v5.json` (16.341.704 B, MD5 `gsdRp0xA0mb3yYbOZYdNVQ==`) y `paridad-v5.json` (704.962 B, MD5 `k8+1/sR9smiCEJby2e9lYg==`) en `srbstgdevdocai/documentai` con `--overwrite false`, MD5 igual en blob y local; fila 1026 de `ModeloConfigs` apuntada a v5 con `scripts/migrations/clasificador-embeddings/06-modeloconfig-embeddings-v5.sql` de core (backup `ModeloConfigs__bak_20261125_181627`, 1 fila; `Modo` y `Restringido.Modo` siguen en `sombra`). Ejecución de verificación en DEV: 13878 (18:18 UTC, runner E2E con `CasesDir` de un caso, FC-FC2, 2/2 PASS) con `VersionModelo = v5`, `sombra`, `DerivarGpt`, ESCR 0,973 y sin error en el bloque Embeddings. v1-v4 se conservan en el blob (rollback: ejecutar el 05). PRE y PRO por el cauce de AB#100781.

Reproducir: la cadena del apartado 3 del runbook con `V = 5`, `N = 4`, origen `share-2026-11-25-lote4`, holdout `hold5` y la fuente de etiquetas de arriba (más la conversión de los `.xls` a PDF y la retirada de `INLI-03_ (9)-xls.pdf` antes del inventario definitivo). Fuera de git: `C:/Users/ubf0238/source/repos/DocumentIA/spike-embeddings-cache/inventario_v5.csv` (SHA256 `ee5295f969f7458c6ae298bd777b1c289e1803b0af40dc6b75a5ef841f2cdb5a`), `out/tipologias-dev.json` regenerado (`0ef734f06d433a66ea49eb6d17812432a1f2fa94554e17a1fe83c4d34e55b466`) y los artefactos `out/clasificador-embeddings-v5.json` (`3dd3d76205f9e45e35331883ee61d69816e759834f9031b652c4c1126ce20cbc`), `out/paridad-v5.json` (`c84232a0b55553671cbefbb70e4e2c416373435064963ae777a010f8f2c9afaa`) y `out/puerta-calidad-v5.json` (`2ad9f05a0a61cf14ef161eedda0fc34f88ce2dbbf58e2d1a3a21b2a6e871dba5`).

## 18. Reentreno v6 con el Lote5 del share DOCIA (2026-12-17, AB#101773)

Quinto corte incremental sobre v5 (§17), por `RUNBOOK_CORTES.md`. Corpus: 763 PDF (1,36 GB; extensión `.pdf` y `.PDF`, sin Office ni imágenes) en 30 carpetas por código TDN2, dejados por GDC el 2026-12-16 en `\\srbsfsp01\VARIOS\DOCIA\para embdeddings\Lote5` y copiados a `C:/Users/ubf0238/source/repos/DocumentIA/corpus-embeddings-v6`. Frente al train de v5: 9 códigos sin ningún documento (CERJ-23, CNCV-30, DOCA-54, DOCJ-24, PBLO-27, PLAO-32, PLAO-36, RETR-02, SERE-20), 10 con 1-4 (CERJ-43, CNCV-23, COMU-03, COMU-68, DOCJ-23, ESCR-18, PRES-02, PRES-07, PRES-10, SERE-29) y 11 con 5 o más.

Cambio de contexto desde §17: la release v1.2.0 (ADR-006, AB#101570) dejó el clasificador en modo `hibrido` en DEV, PRE y PRO con v5. Este corte publica v6 solo en DEV y conserva el modo (decisión del usuario, 2026-12-17); PRE y PRO reciben v6 con la siguiente release y, mientras tanto, DEV no es espejo de ellos. La publicación usa el script genérico 07 de core en lugar de un script por versión (el número 07 ya estaba ocupado por ese script); el runbook se actualizó en este PBI.

- **Altas en DEV**: `scripts/database/seed-tipologias-ab101773.sql` de core (copia del de §17 sin filas nuevas de catálogo) creó `cncv.17`, `cncv.30`, `comu.03`, `docj.03`, `plao.32` y `sere.20` como tipologías solo clasificación; los seis códigos ya estaban en `CatalogoTdn2` de DEV, así que no queda ninguna fila de catálogo pendiente para PRE y PRO. `out/tipologias-dev.json` regenerado con `sql/tipologias-pares-tdn.sql`: 240 entradas (232 en §17; además de las seis, `comu.46` y `cncv.58`, dadas de alta el 2026-12-04 con AB#101605).

Inventario (`inventario_manifiesto.py --corpus C:/Users/ubf0238/source/repos/DocumentIA/corpus-embeddings-v6 --base CACHE/inventario_v5.csv --salida CACHE/inventario_v6.csv --origen share-2026-12-16-lote5 --holdout hold6`):

- Fuera: 6 duplicados SHA256 dentro de carpeta (CERT-11 `(9)`/`(10)` y `(5)`/`(15)`, COMU-03 `(16)`/`(18)`, COMU-67 `(11)`/`(12)` y `(16)`/`(17)`, SERE-29 `(6)`/`(10)`; se queda una copia), 5 ya presentes en cortes anteriores con la misma etiqueta (CERT-11 `(17)` y `(18)`, COMU-82 `(5)` y `(10)`, DOCJ-03 `(16)`) y 2 por `conflicto_hash`: `COMU-03_ (6).pdf` y `DOCJ-03_ (13).pdf` son el mismo fichero, el inventario saca los dos y hay que preguntar a GDC cuál es la etiqueta. Ningún `Thumbs.db`, ninguna extensión fuera, ninguna clase por debajo del mínimo. Revisión de `EXCLUIR_CARPETAS` tras DI: ninguna carpeta de imágenes ni con texto escaso (documentos de menos de 200 caracteres: los 3 truncados de abajo y uno de PLAO-36; medianas por carpeta entre 834 y 15.294 caracteres); ESIN-AI y FOTO-05 siguen excluidas.
- Quedan 750 documentos nuevos en 30 TDN2: 600 a `train` y 150 a `hold6` (20 % estratificado, semilla 42; `cal`, `golden` y `hold2`-`hold5` no cambian).
- Texto: 5 reutilizados de la BD y 745 a DI Layout en DEV en una pasada (`--max-paginas 5`): 2.356 páginas facturables, coste estimado ≈ 24 USD por extrapolación de §15-§17 (no medido); 739 correctos, 0 vacíos y 6 errores: los 3 esperados de restos antiguos sin fichero (dos ESIN-34 de v1 y ESCR-06_39) y 3 HTTP 400 nuevos por PDF **truncados en el propio share** (`CNCV-17_ (9).PDF`, `CNCV-61_ (15).PDF` y `ESCR-18_ (6).PDF`: sin `%%EOF`, tamaño múltiplo exacto de 4 KB, idénticos byte a byte a los del share), que quedan sin texto y fuera del entrenamiento; hay que avisar a GDC. Embeddings (`embeddings.py`): 747 calculados, 11.270 en la caché; el log no registra los tokens.

Entrenamiento (`exportar_modelo.py --inventario CACHE/inventario_v6.csv --tipologias out/tipologias-dev.json --version v6 --fuente-etiquetas "Documentos seleccionados y certificados por el equipo de GDC (share DOCIA, lotes 2026-11-03, 2026-11-04, 2026-11-18, 2026-11-25 y 2026-12-16)"`): train de v5 (8.050) más train nuevo con texto (597) = 8.647 documentos; 47 familias y 164 tipologías cubiertas (v5: 47 y 143). Mismo entrenador e hiperparámetros. Manifiesto con seis cortes (`corpus-v1` 6.313, `share-2026-11-03` 496, `share-2026-11-04-lote2` 542, `share-2026-11-18-lote3` 421, `share-2026-11-25-lote4` 278, `share-2026-12-16-lote5` 597); `calibrado` sigue en `false`.

Puerta (`puerta_calidad.py --anterior out/clasificador-embeddings-v5.json --nuevo out/clasificador-embeddings-v6.json --inventario CACHE/inventario_v6.csv --holdout hold6 --cal-ampliada --salida out/puerta-calidad-v6.json`), lanzada como toca: fila `cal_ampl.` impresa, sin `AVISO` de holdouts posteriores, `condicion_cal = cal_ampliada` y `holdout = hold6` en el JSON.

| Partición | Modelo | n | TDN1 | TDN2 | ECE | Cobertura ≥ 0,6 | Acierto ≥ 0,6 |
|---|---|---|---|---|---|---|---|
| cal (serie, no es condición) | v5 | 1.576 | 86,7 % | 61,2 % | 0,027 | 85,6 % | 93,8 % |
| cal (serie, no es condición) | v6 | 1.576 | 86,8 % | 61,5 % | 0,023 | 86,2 % | 93,6 % |
| cal ampliada (cal + hold2 … hold5) | v5 | 2.006 | 87,6 % | 66,4 % | 0,043 | 85,1 % | 94,0 % |
| cal ampliada (cal + hold2 … hold5) | v6 | 2.006 | 87,5 % | 66,5 % | 0,040 | 85,1 % | 93,9 % |
| hold2 | v5 / v6 | 121 | 92,6 % / 91,7 % | 81,8 % / 81,0 % | 0,136 / 0,135 | 85,1 % / 78,5 % | 97,1 % / 96,8 % |
| hold3 | v5 / v6 | 134 | 95,5 % / 94,0 % | 92,5 % / 91,8 % | 0,140 / 0,126 | 86,6 % / 86,6 % | 97,4 % / 97,4 % |
| hold4 | v5 / v6 | 104 | 83,7 % / 83,7 % | 83,7 % / 83,7 % | 0,093 / 0,076 | 83,7 % / 82,7 % | 89,7 % / 88,4 % |
| hold5 | v5 / v6 | 71 | 88,7 % / 88,7 % | 78,9 % / 78,9 % | 0,140 / 0,151 | 74,6 % / 71,8 % | 94,3 % / 98,0 % |
| hold6 | v5 | 150 | 64,7 % | 16,0 % | 0,064 | 50,0 % | 88,0 % |
| hold6 | v6 | 150 | 94,0 % | 86,7 % | 0,154 | 78,0 % | 99,1 % |

`PUERTA: PASA` (cal ampliada 87,59 → 87,49 %, −0,10 pp dentro de la tolerancia de 0,5; hold6 94,0 % ≥ 80 %). Serie de `cal` original: 87,25 / 87,37 / 87,06 / 86,68 / 86,74 / **86,80** % con 37 / 39 / 41 / 44 / 47 / 47 clases TDN1: segundo corte seguido en que no baja (+0,06 pp); acumulado desde v2, −0,57 pp. A vigilar: hold2 pierde 0,9 pp de TDN1 y 6,6 pp de cobertura a 0,6, y hold3 1,5 pp de TDN1 (1-2 documentos en cada caso). Clases flojas en `hold6` (TDN1 < 80 %): COMU-03 50 % (n = 4; afectada por el fichero en conflicto con DOCJ-03), COMU-82 50 % (n = 2), PBLO-27 66,7 % (n = 3), CNCV-40 75 % (n = 4) y PRES-10 75 % (n = 4); PLAO-36 y PRES-02 80 % (n = 5) justo en el umbral, DOCA-54 83,3 % (n = 6); las otras 22 al 100 %. Salidas en core, `docs/auxiliares/temps/2026-12-17/` (`puerta-v6.txt`, `inventario-v6.txt`, `exportar-v6.txt`, `sombra-v5.txt`).

**Foto de v5** (DEV, 2026-11-25 18:18 a 2026-12-16 18:39 UTC, ejecuciones con `VersionModelo = 'v5'`, sin reutilizadas por duplicado; en `hibrido` desde la release v1.2.0, en sombra antes): 394 ejecuciones, de las que 342 llevan el patrón de nombre del golden o `SubmittedBy` de format-verification y 52 son reales; 0 errores en el bloque Embeddings; en las reales, la tipología de A coincide con la del GPT en 24 (46 %). Es una foto, no una medición. Consulta en `docs/auxiliares/temps/2026-12-17/sombra-v5.sql` de core (acotada por fecha: sin ese filtro el `JSON_VALUE` sobre toda la tabla supera el timeout de 300 s).

Publicación en DEV (2026-12-17, con autorización): `modelos/clasificador-embeddings/v6/clasificador-embeddings-v6.json` (17.579.435 B, MD5 `1LdJHvHMav/2R4crHDm5iQ==`) y `paridad-v6.json` (704.995 B, MD5 `pbq55Fa6CVV6M9dqzDEeeQ==`) en `srbstgdevdocai/documentai` con `--overwrite false`, MD5 igual en blob y local; fila 1026 de `ModeloConfigs` apuntada a v6 con una copia de `scripts/migrations/clasificador-embeddings/07-modeloconfig-embeddings-modo-version.sql` con `@Version = 'v6'` y `@Modo = 'hibrido'` (`docs/auxiliares/temps/2026-12-17/07-embeddings-v6-hibrido.sql`), aplicada con `apply-sql-dev.ps1` a las 11:24 UTC (backup `ModeloConfigs__bak_20261217_112447`, 1 fila; `Modo` y `Restringido.Modo` siguen en `hibrido`, umbral 0,6). Ejecución de verificación en DEV: 14370 (11:29 UTC, runner E2E con `CasesDir` de un caso sin proveedor forzado sobre el sintético de compraventa, 2/2 PASS) con `VersionModelo = v6`, `hibrido`, decisión `Contesta` por umbral, ESCR-10 0,971, 1.546 ms y sin error. v1-v5 se conservan en el blob (rollback: la misma copia del 07 con `@Version = 'v5'`). PRE y PRO con la siguiente release.

Reproducir: la cadena del apartado 3 del runbook con `V = 6`, `N = 5`, origen `share-2026-12-16-lote5`, holdout `hold6` y la fuente de etiquetas de arriba. Fuera de git: `C:/Users/ubf0238/source/repos/DocumentIA/spike-embeddings-cache/inventario_v6.csv` (SHA256 `88d306fa63ef9cdfa0ea2eecb7c3d64e492f46aeaeaac80dd014ba78c0ae0cee`), `out/tipologias-dev.json` regenerado (`d76a28aefe3bb6aee53aebe7abf5ec5108fcc260bf2d7b1d619260180b1127bf`) y los artefactos `out/clasificador-embeddings-v6.json` (`f8981d5aecabc34b1202e601025b3ee9b8c65f091fa9ce4874782810384af507`), `out/paridad-v6.json` (`1932a34e4649b447b9de934926812ae01c740ea24c1ed29103220a81985f038a`) y `out/puerta-calidad-v6.json` (`d3a182398587dfcb2fa0a76a0b4c37efed4c301b974d3f50b2f995712a68d55a`).
