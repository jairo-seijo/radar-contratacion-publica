# Radar de la Contratación Pública

Pipeline de datos en Python que descarga los datos abiertos de licitaciones públicas del Ministerio de Hacienda, extrae los campos clave del XML y los guarda en CSV. Después, con SQL en DuckDB, responde a preguntas como qué organismos contratan más, qué empresas ganan más licitaciones o en qué se gasta el dinero.

**Versión actual: v0.1** (un mes de datos: octubre de 2026, 61.638 entradas). Es el primer nivel de un proyecto más grande: ver la [hoja de ruta](#hoja-de-ruta).

## Hallazgos

Con los datos de octubre de 2026 (61.638 entradas). Las consultas están en [`sql/analisis_nivel1.sql`](sql/analisis_nivel1.sql).

**1. La media engaña.** El importe medio es de 1.811.014 €, pero la mediana es de 84.797 €: la media es unas 21 veces mayor. Unos pocos contratos enormes la inflan. Para describir un contrato "normal", la mediana es más fiable.

**2. Más de la mitad de las entradas no tiene adjudicatario.** 34.274 de 61.638 (56 %). Probablemente son licitaciones que todavía no se han adjudicado (en plazo o en evaluación), pero está sin verificar. Cualquier ranking de empresas se hace solo con el 44 % restante.

**3. Filtrar por el nombre da falsos negativos.** Para buscar los concellos gallegos filtré con `ILIKE '%concello%'`: salen Santiago (38), Tomiño (24) y A Estrada (19). Pero Vigo se llama "Ayuntamiento de Vigo" y, con 127 entradas, se queda fuera. Para filtrar bien hará falta la provincia o el NIF del órgano.

Otras cifras:

- Órganos que más publican: TRAGSA (1.941), Junta de Contratación Centralizada (708), ADIF (450).
- Empresas con más adjudicaciones: Plataforma Femar SL (59), Serveo (49), Orange Espagne (46).
- Por tipo de contrato (división CPV), las obras suman más importe: 27.518 M€.

## Cómo funciona

```
ZIP del mes (web del Ministerio de Hacienda)
   │  src/downloader.py → descarga y descomprime
   ▼
data/raw/202610/                    124 ficheros .atom (XML), unos 1,7 GB
   │  src/parser.py → extrae 8 campos de cada entrada
   ▼
data/bronze/licitaciones_202610.csv 61.638 filas, 16 MB
   │  DuckDB + sql/analisis_nivel1.sql
   ▼
Resultados de las consultas
```

- **raw**: los ficheros tal cual llegan. No se modifican nunca.
- **bronze**: el XML pasado a tabla, sin limpiar.
- Campos extraídos: expediente, objeto del contrato, importe, código CPV, órgano de contratación, adjudicatario, estado y resultado. Detalle en [`docs/campos_xml.md`](docs/campos_xml.md).

## Cómo ejecutarlo

Requisitos: [uv](https://docs.astral.sh/uv/) y la [CLI de DuckDB](https://duckdb.org/docs/installation/). Probado en Linux (WSL, Ubuntu) con Python 3.13.

```bash
# 1. Clonar el repositorio e instalar las dependencias
git clone https://github.com/jairo-seijo/radar-contratacion-publica.git
cd radar-contratacion-publica
uv sync

# 2. Descargar octubre de 2026, extraer los datos y guardar el CSV (unos 3 min de descarga)
uv run python src/downloader.py

# 3. Lanzar las consultas
duckdb
.read sql/analisis_nivel1.sql
```

El mes está fijado en el código (`"202610"`). Para otro mes, hay que cambiarlo en `src/downloader.py`.

## Limitaciones conocidas

Las cifras de la v0.1 son aproximadas. Estas son las razones que conozco:

- **Versiones repetidas**: cada cambio de estado de una licitación llega como una entrada nueva. Las 61.638 entradas no son 61.638 licitaciones distintas, así que los conteos y los importes están inflados. Se corrige en el nivel 2, quedándose con la última versión.
- **Empresas agrupadas por nombre**: "SERVEO SERVICIOS SA" y "Serveo Servicios, S.A." cuentan como dos empresas. Hay que agrupar por NIF.
- **Un solo adjudicatario por licitación**: si una licitación tiene varios lotes, el parser solo guarda uno.
- **Galicia aproximada**: se filtra por la palabra "concello", que deja fuera órganos como el Ayuntamiento de Vigo.
- **Importe sin verificar**: probablemente es el presupuesto de licitación, no el precio final adjudicado. Las 61.638 entradas tienen importe, incluidas las no adjudicadas.
- **Un solo mes**: octubre de 2026. No permite ver tendencias.

## Hoja de ruta

- [x] **Nivel 1 — Primer contacto con los datos** (v0.1): descarga de un mes, extracción a CSV y primeras consultas SQL.
- [ ] **Nivel 2 — Modelo de datos y deduplicación**: última versión de cada licitación, modelo en estrella y agrupación por NIF.
- [ ] **Nivel 3 — Histórico completo y Parquet**: todos los años desde 2012.
- [ ] **Nivel 4 — Automatización, calidad y Docker**: ejecución programada, checks de calidad y contenedores.
- [ ] **Nivel 5 — Indicadores, dashboard, API y CI/CD**: indicadores de riesgo y un dashboard para explorarlos.

## Origen de los datos

Origen de los datos: Ministerio de Hacienda, [Plataforma de Contratación del Sector Público](https://www.hacienda.gob.es/es-ES/GobiernoAbierto/Datos%20Abiertos/Paginas/licitaciones_plataforma_contratacion.aspx). Datos de octubre de 2026, fichero generado el 1 de noviembre de 2026. Reutilizados según la Ley 37/2007.

Este proyecto es independiente: el Ministerio no participa en él ni lo respalda. Más detalle sobre la fuente en [`docs/fuente_datos.md`](docs/fuente_datos.md).
