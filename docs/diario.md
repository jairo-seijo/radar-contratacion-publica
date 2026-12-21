# Diario del proyecto

## 2026-11-07 — Paso 1.4: entender el XML

- Hice: localicé en el XML las rutas de los 6 campos (expediente, objeto, importe, CPV, órgano y adjudicatario) y las documenté en `docs/campos_xml.md`. Decidí usar el importe sin IVA y quedarme con el primer CPV.
- Falló: modifiqué sin querer el fichero `.atom` original al pulsar una tecla con texto seleccionado. Con el autoguardado activado, el cambio se guardó solo (el contador de entradas bajó de 499 a 498).
- Lo resolví: deshice el cambio con Ctrl+Z hasta volver a 499 y desactivé el autoguardado.
- Aprendí: los datos raw no se tocan nunca. En empresas se protegen como solo lectura y se guarda siempre el original para poder reprocesar.

## 2026-11-08 — Paso 1.4: remates (validar rutas, id, updated)

- Hice: instalé la extensión XML de Red Hat y aprendí a ver la ruta de cualquier línea en la barra de arriba. Con ella comprobé la ruta del adjudicatario y localicé el id y la fecha de actualización.
- Falló: al escribir rutas a mano me como letras del final (`ContractFolderI` en vez de `ContractFolderID`, `update` en vez de `updated`). En el código eso no da error: devuelve vacío.
- Lo resolví: copio los nombres con Ctrl+C en vez de teclearlos y compruebo cada ruta con la barra de la extensión.
- Aprendí: con la extensión XML veo la ruta completa haciendo clic en la línea, sin tener que subir de padre en padre a mano.

## 2026-11-12 — Paso 1.5: primer script de lectura

- Fechas: del 2026-11-10 al 2026-11-12
- Hice: escribí `src/parser.py`, que lee un fichero `.atom` con lxml y saca los 6 campos de cada licitación (499 en total) usando las rutas de      `campos_xml.md`. Lo metí todo en una función, `leer_fichero(ruta)`, que devuelve una lista de diccionarios.
- Falló: sobre todo errores de escritura: letras de más o de menos en nombres (`leer_ficheros` en vez de `leer_fichero`) y una línea en el sitio equivocado que cortaba la función en dos. Python no siempre avisa: una ruta mal escrita devuelve `None` sin dar error.
- Lo resolví: leyendo el error por la última línea, comparando con el original y copiando los nombres con Ctrl+C en vez de teclearlos. Comprobando siempre que salen 499 fichas.
- Aprendí: a dejar que las herramientas trabajen por mí: Shift+Alt+F para que Ruff ordene el código y Alt+Z para leer líneas largas sin desplazarme.
- Tiempo: 2 h 10 min

## Paso 1.6 – Campos que faltan

- Fechas: del 2026-11-15 al 2026-11-16
- Tiempo: 3 h 15 min

Qué hice:
- Configuré el parser de lxml para que no siga entidades externas ni salga a internet (protección frente a XXE).
- Añadí al parser el estado de la licitación y el código de resultado, y el namespace `cbc-place-ext`.
- Medí los vacíos de todos los campos: 299 sin adjudicatario, 3 sin CPV, el resto completos.
- Investigué 13 licitaciones adjudicadas o resueltas sin ganador: 11 desiertas y 2 desistimientos, comprobado con la lista oficial de códigos.
- Provoqué a propósito el error de `find(...).text` para ver por qué `findtext` es más seguro.

Decisión: los datos que faltan se quedan como `None`, no se rellenan con un texto inventado.

Lo que más me costó: entender todo en general, porque es todo nuevo para mí.

XXE: un XML de fuera con una trampa (una “entidad”, como un “ver anexo”) que hace que mi programa lea ficheros de mi ordenador o salga a internet. Mi parser no sigue esas entidades.

## Paso 1.7 – Guardar en CSV

Fechas: 2026-11-22
Tiempo: 1 h 20 min

Qué hice: pasé los datos de raw a bronze. Convertí la lista de licitaciones en una tabla con pandas (DataFrame) y la guardé en `data/bronze/licitaciones_202610.csv` con una función nueva, `guardar_csv`. Salen 499 filas y 8 columnas.

Qué me costó: entender cómo encaja todo: qué hace cada línea y por qué va en ese sitio. Me lié al llamar a `guardar_csv`: primero puse `df` y luego `pd.DataFrame(...)`, cuando lo que tenía que darle era la lista (`licitaciones`) y la ruta. También me costó entender por qué algunos datos del CSV llevan comillas.

Qué aprendí:

- `index=False`: el índice es la numeración interna de pandas, no un dato. Si lo guardas, te sobra una columna.
- Si un texto lleva una coma, en el CSV se partiría en dos. Las comillas lo evitan.
- `leer_fichero` lee y entrega la información con `return`. `guardar_csv` lo guarda y listo: no tiene nada que entregar.
- Los datos no se suben a GitHub. El `.gitignore` los deja fuera.
- En bronze los datos van sin limpiar. Quitar saltos de línea y pasar el importe a número lo dejo para el paso 1.9.

## Paso 1.8 – Descarga automática

Fechas: 2026-11-22 a 2026-11-24
Tiempo: 4 h

### Qué hice

- `src/downloader.py` hace todo el mes con un solo comando: descarga el ZIP, comprueba que es un ZIP, lo descomprime, lee los 124 `.atom` con el parser y guarda el CSV en bronze.
- Octubre de 2026: 185 MB de ZIP → 1,7 GB de XML → 61.638 filas → CSV de 16 MB.
- Si el ZIP ya está en `data/raw/`, no lo vuelve a descargar.
- La descarga es idéntica byte a byte a la oficial (comprobado con `sha256sum`).
- El parser pasó a ser solo una "caja de herramientas": el trabajo lo hace el downloader.

### Qué falló y cómo lo resolví

- **`requests.head` → el servidor colgaba** (`Connection reset by peer`). Probé hipótesis de una en una: repetir, la URL en el navegador, el User-Agent, `head` por `get`. Causa: el servidor no acepta `head`. Solución: `get` con `stream=True`.
- **Con un mes que no existe, el servidor responde 200 y manda una página de error HTML.** Lo descubrí provocando el error con `203012`. Solución: comprobar que el `Content-Type` sea `application/zip` y, si no, parar con `raise`.
- **Al importar el parser salía un `499` que nadie pedía.** Había código suelto al final de `parser.py`. Al importar un fichero, Python lo ejecuta entero. Solución: dejar en el parser solo funciones.

### Qué aprendí

1. Cuando algo falla: revisar varias posibilidades, de una en una, empezando por la más fácil de comprobar y cambiando una sola cosa cada vez.
2. Un 200 no garantiza que el dato sea bueno: hay que validar lo que llega.
3. No repetir trabajo hecho: mirar si el fichero ya existe antes de descargarlo.
4. Cada función hace un solo trabajo: así se pueden usar, revisar y probar por separado.
5. DRY: cada dato escrito en un solo sitio (la ruta del ZIP, en `ruta_del_zip`).
6. Un fichero que se importa debe tener solo funciones, sin código suelto.
7. `extend` vacía la caja en la estantería; `append` mete la caja entera.

### Lo que más me costó y lo que más me gustó

- Me costó y a la vez me gustó enlazar el parser con el downloader.
- El primer día me costó entender cómo hacerlo, porque había muchas cosas nuevas a la vez.
- Me gustó ver todo lo que se podrá hacer con esto.

### Conceptos para repasar

`requests.get` y `stream=True` · código de estado · cabeceras (`Content-Type`) · `with open(..., "wb")` · `iter_content` · f-string · `return` y `return valor` · `Path(...).exists()` · `zipfile` y `extractall` · `glob("*.atom")` y `sorted` · `extend` frente a `append` · importar mis propias funciones · prefijos `feat:`, `fix:`, `chore:`, `refactor:`.

### Cómo lo contaría en una entrevista

"Automaticé la ingesta: el downloader descarga el ZIP mensual, valida que sea un ZIP porque la fuente devuelve 200 con páginas de error, evita descargas repetidas y procesa unos 1,7 GB de XML hasta un CSV de unas 62.000 filas. Limitación conocida: hay licitaciones repetidas por versiones, que resolveré en el nivel 2."

## Paso 1.9 – Preguntas con SQL

Fechas: 2026-11-24 a 2026-11-30
Tiempo: 4 h 40 min

### Qué hice

- Elegí DuckDB en vez de SQLite: está hecho para análisis, lee el CSV directamente y es el motor del nivel 2.
- Instalé DuckDB y respondí 6 preguntas en `sql/analisis_nivel1.sql`: total de licitaciones, top 10 órganos, concellos de Galicia, top 10 empresas, sectores CPV que mueven más dinero e importe medio.
- Comprobé que DuckDB cuenta las mismas 61.638 filas que guardó pandas (reconciliación) y revisé los tipos de cada columna con DESCRIBE.

### Qué falló

- Puse el nombre del AS donde iba la columna real del CSV (en GROUP BY y en WHERE).
- Hice push sin guardar el fichero: lo arreglé con un commit nuevo (style:), no con --amend, porque ya estaba en GitHub.
- Mi filtro por "concello" dejaba fuera "Ayuntamiento de Vigo" (127 licitaciones): falso negativo.

### Qué aprendí

- Extraer es elegir qué campos saco; limpiar es arreglar sus valores. Bronze solo está extraído.
- Si no voy a hacer cuentas con un código, es texto: si el CPV fuera número, 03 se quedaría en 3.
- Orden de ejecución: FROM → WHERE → GROUP BY → SELECT → ORDER BY → LIMIT. Por eso WHERE no ve los apodos del AS y ORDER BY sí.
- NULL es "no sé": se filtra con IS NOT NULL, no con != NULL. Forma su propia caja al agrupar (34.274 filas sin adjudicatario).
- Buscar por una palabra encuentra esa palabra, no la idea: se escapan sinónimos y traducciones.
- Granularidad: por código CPV gana el equipo médico; por división (2 dígitos) ganan las obras. Los mismos datos dan respuestas distintas.
- Media 1,81 millones y mediana 84.797 €: unos pocos contratos gigantes engañan a la media.

### Qué me costó y qué me gustó

Me costó no conocer todas las palabras de SQL, porque tengo poca experiencia, pero se entiende bastante bien. Lo que más me llevo es que hay que analizar bien los resultados, porque es bastante fácil que te mientan.

### Conceptos para repasar

- Falso negativo y falso positivo.
- Por qué != NULL no funciona.
- Orden de ejecución de SQL.

### Cómo lo contaría en una entrevista

"Respondí con SQL en DuckDB a seis preguntas sobre 61.638 licitaciones. Lo más útil fue desconfiar de los resultados: descubrí que mi filtro dejaba fuera el ayuntamiento más grande de Galicia, que la media de importe era 21 veces la mediana por unos pocos contratos gigantes, y documenté las limitaciones, como las versiones repetidas, que resolveré en el nivel 2."

### Notas en sucio (26-nov)

- Extraer vs limpiar: extraer es elegir qué campos saco del XML y dejar el resto; limpiar es arreglar los valores de esos campos (saltos de línea, texto a número, filas repetidas). En bronze solo he extraído, todavía no he limpiado.
- Por qué DuckDB y no SQLite: DuckDB está hecho para análisis, lee el CSV directamente sin importarlo y es el motor que usaré en el nivel 2.
- Reconciliación 61.638: DuckDB cuenta las mismas filas que guardó pandas, así que no se ha perdido ni duplicado nada al leer el CSV (aunque los textos tengan saltos de línea).
- CPV como texto: si no voy a hacer cuentas con un código, es texto aunque sean números; si fuera número, se perdería el cero de 03000000.
- GROUP BY: hace una caja por cada valor de la columna y count(*) cuenta lo que hay en cada caja. La columna del GROUP BY va también en el SELECT.
- Orden de las piezas: SELECT, FROM, WHERE, GROUP BY, ORDER BY, LIMIT. WHERE filtra filas antes de agrupar, así que solo usa columnas reales del CSV, nunca los nombres inventados con AS.
- Buscar por 'concello' limita a esa palabra y deja fuera los sinónimos (falso negativo): "Ayuntamiento de Vigo" no salía y tenía 127 licitaciones. Para Galicia hace falta la provincia (nivel 2).
- NULL forma su propia caja: 34.274 filas sin adjudicatario (56 %). Se quita con IS NOT NULL, no con != NULL.
- Ya subido a GitHub no se reescribe: se arregla con un commit nuevo (style: para cambios de formato).

## Paso 1.10 – README y release v0.1

Fechas: 2026-11-30
Tiempo: 1 h 05 min

**Qué hice**
- Actualicé `docs/fuente_datos.md` con lo medido de Galicia en el 1.9 (Santiago 38, Tomiño 24, A Estrada 19; Vigo se escapa porque se llama "Ayuntamiento").
- Escribí el README: qué hace hoy el proyecto, 3 hallazgos con cifras, cómo funciona, cómo ejecutarlo, limitaciones conocidas, hoja de ruta y origen de los datos.
- Probé el README como un desconocido: cloné el repo en `/tmp` y `uv sync` funcionó.
- Creé la etiqueta `v0.1` y publiqué la primera release en GitHub.

**Qué falló**
- Mezclé dos limitaciones distintas: las versiones repetidas (cada cambio de estado es una entrada nueva) y los lotes (varios adjudicatarios en una licitación).
- El enlace a "Hoja de ruta" estaba roto hasta escribir esa sección. Lo vi yo.
- La segunda opinión sobre la guía tocaba antes de la release y se pasó. Se hace ahora, al cerrar el nivel 1.

**Qué aprendí**
- Cómo cerrar una versión de un proyecto y presentarla para que otros la entiendan.
- El README dice lo que el proyecto hace hoy; lo que hará va aparte, en la hoja de ruta.
- Reconocer las limitaciones suma: demuestra que entiendo mis datos.
- Una release es una versión congelada del código que se puede descargar, como una revisión de un plano.
- `git push` no sube las etiquetas: hay que hacer `git push origin v0.1`.

**Qué me costó / qué me sorprendió**
- Los conceptos: todo es nuevo para mí.

**Conceptos para repasar**
- Etiqueta (tag) vs release; versionado semántico (v0.1, v1.0).
- Reproducibilidad: que otra persona pueda ejecutar el proyecto con el README.
- Falso negativo: un dato que sí cumple, pero el filtro lo deja fuera.

**Frase para la entrevista**
"Publiqué la v0.1 con un README que incluye hallazgos y limitaciones conocidas. 

## Cierre del nivel 1 – Revisión del proyecto

Fechas: 2026-11-30
Tiempo: 50 min (sesión del proyecto). Fuera del proyecto: ~25 min de LinkedIn (aprox.)
Decisión de nube: Azure, por las ofertas junior de Galicia y Asturias.

**Qué hice**
- Revisé el proyecto con Claude haciendo de mentor: la guía, el código del repo y lo que pide el sector en 2026.
- Decidí cambiar Prefect por Airflow en el nivel 4 y meter dbt en el nivel 2 para el modelo en estrella y los tests.
- Descarté Spark e Iceberg para este proyecto: mis datos no los necesitan.
- Dejé pendiente la nube (AWS o Azure) hasta contar 20 ofertas reales.
- No cambia nada en la v0.1: los cambios son para los niveles 2–4.

**Qué falló**
- Esta revisión tocaba antes de publicar la v0.1 y se hizo después.
- Mi primera idea fue aceptarlo todo sin más. Hay que mirar qué cuesta cada cambio en horas y saber explicar el porqué.

**Qué aprendí**
- Las herramientas se eligen con datos, no por moda: Prefect lo usa el 1,3 % y Airflow es el estándar.
- Toda decisión tiene un coste (trade-off): Airflow es más difícil de montar, pero es lo que piden las empresas.
- Meter una herramienta que el proyecto no necesita (Spark aquí) es sobreingeniería.

**Conceptos para repasar**
- Orquestador: Airflow vs Prefect.
- dbt: qué es y para qué sirve.
- Trade-off.

**Frase para la entrevista**
"Al terminar la v0.1 revisé el stack con datos del sector. Cambié Prefect por Airflow porque es el estándar, aunque cueste más montarlo, y descarté Spark porque mis datos caben en DuckDB."

- Decidí la nube: Azure, porque es lo que más piden en Galicia y en Asturias (mi zona prioritaria). Coste: +6–10 h en el nivel 4.

## Paso 2.1 – Estudiar modelado dimensional

Fechas: 2026-12-21 y 2026-12-22
Tiempo: 1 h 30 min

**Qué hice**
- Estudié el modelo en estrella: granularidad, hechos, dimensiones y claves sustitutas.
- Diseñé `fact_adjudicacion`: una fila es un lote adjudicado a una empresa.
- Repartí las columnas del CSV entre las tablas del modelo.

**Qué falló**
- Confundí quién paga (órgano) con quién gana (empresa), y los lotes con los CPV.
- Abrí VS Code desde Windows en vez de desde Ubuntu. Hay que mirar que ponga `WSL: Ubuntu`.

**Qué aprendí**
- Si no se decide bien qué es una fila, se duplican resultados y las sumas salen mal.
- Una licitación con 3 lotes es 1 fila en `fact_licitacion` y 3 en `fact_adjudicacion`, una por cada lote.
- Un JOIN puede perder filas sin dar error: hay que contar antes y después.
- Uso estrella y no E/R porque no voy a modificar los datos, quiero operar con ellos.

**Qué me costó / qué me sorprendió**
- El concepto en sí y cómo se divide en tablas. No es muy difícil, lo complicado es imaginármelo.

**Conceptos para repasar**
- Clave sustituta y fila "Desconocido".
- Diferencia entre lote y CPV.
- UTE.

**Pendiente**
- Decidir en el 2.3, midiendo con mis datos, qué hago con las licitaciones que tienen varios CPV.

**Frase para la entrevista**
"Mi modelo tiene dos tablas de hechos con distinta granularidad: licitaciones y lotes adjudicados. Así no cuento el mismo presupuesto varias veces."