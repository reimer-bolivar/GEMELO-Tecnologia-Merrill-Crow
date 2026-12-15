# Capítulo 4 — Relaves y agua

Proyecto doctoral conceptual | MC-MASTER-001 | R00 | 10-12-2026 | 500 t/d de sólidos secos de referencia en planta integral; caudal de solución del módulo pendiente. No apto para construcción.

## Función y principio
Gestionar residuos y agua con criterios de compatibilidad y permisos; evitar doble conteo de recirculaciones.

## Interfaces y frontera
Sólidos lavados y corrientes compatibles → relave acondicionado y agua recuperada. Las corrientes de retorno se contabilizan una sola vez en el balance global.

## Activos y fichas requeridas
| TAG | Activo | Origen | Ficha requerida |
|---|---|---|---|
| MC-E04-01 | Espesador | T14-E04-01 | FT-MC-E04-01 |
| MC-E04-02 | filtro | T14-E04-02 | FT-MC-E04-02 |
| MC-E04-03 | bombas | T14-E04-03 | FT-MC-E04-03 |
| MC-E04-04 | tanque de agua recuperada | T14-E04-04 | FT-MC-E04-04 |
| MC-E04-05 | instalación de relaves | T14-E04-05 | FT-MC-E04-05 |
| MC-E04-06 | Módulo de tratamiento de efluentes | Propuesto | FT-MC-E04-06 |
| MC-E04-07 | Muestreador de descarga | Propuesto | FT-MC-E04-07 |

Para cada ficha solicitar modelo, capacidad, materiales, envolvente, potencia, interfaces, manual IOM, repuestos, FAT/SAT y garantía. No hay selección ni dimensionamiento aprobado.

## Criterios de investigación y validación
Evaluación de alternativas de disposición y revisión independiente. Evaluar calidad de agua, estabilidad y cumplimiento ambiental. Comparar dominios de mineral, replicar mediciones, estimar incertidumbre y reconciliar entradas, salidas e inventarios. Registrar hipótesis, variables de confusión y límites de validez.

## Control, mantenimiento y seguridad
Verificar calidad de agua, estabilidad y cumplimiento ambiental mediante instrumentos seleccionados y calibrados por ingeniería. Definir inspecciones, aislamiento de energías, gestión de cambios y criticidad. Exigir evaluación de riesgos, contención, procedimientos autorizados y competencia profesional para operaciones químicas y térmicas. No se fijan condiciones químicas ni consignas operacionales.

## Balances e indicadores
- `BAL-MC-E04-01` — Masa seca y húmeda. Aplicabilidad por confirmar.
- `BAL-MC-E04-02` — Inventario y flujo de Au/Ag. Aplicabilidad por confirmar.
- `BAL-MC-E04-03` — Agua y recirculaciones. Aplicabilidad por confirmar.
- `BAL-MC-E04-04` — Recuperación de agua. Aplicabilidad por confirmar.
- `BAL-MC-E04-05` — Inventario de relaves y pérdidas metálicas. Aplicabilidad por confirmar.

## Muestreo y laboratorio
- `LAB-MC-E04-01` — Relave final: Au/Ag y especies reguladas. Método, frecuencia y masa de incremento por validar; registrar lote, hora, matriz y custodia.
- `LAB-MC-E04-02` — Agua recuperada: calidad y sólidos. Método, frecuencia y masa de incremento por validar; registrar lote, hora, matriz y custodia.
- `LAB-MC-E04-03` — Caracterización geoquímica y geotécnica. Método, frecuencia y masa de incremento por validar; registrar lote, hora, matriz y custodia.
- `LAB-MC-E04-04` — Descarga autorizada: parámetros de permiso. Método, frecuencia y masa de incremento por validar; registrar lote, hora, matriz y custodia.

## Listados documentales vinculados
Consultar [INF](MC_INF_R00.md), [PL](MC_PL_R00.md), [ACT](MC_ACT_R00.md), [BAL](MC_BAL_R00.md) y [LAB](MC_LAB_R00.md), sección MC-E04.

## Fuentes y marco de referencia
- Biblioteca del proyecto: TES-AU-MASTER-001_R01.md, R02_FICHAS, R03_INFOGRAFIAS, R04_PLANOS y R05_LAYOUTS; inventario_activos_fichas.csv; lámina Solución 5. Los nombres T14 son heredados; las ampliaciones MC son propuestas.
- National Academies (2023), The Potential Impacts of Gold Mining in Virginia, capítulo de procesamiento: https://www.nationalacademies.org/read/26643/chapter/5 . Contexto de recuperación por cementación y necesidad de separación de solución.
- Informe técnico de El Peñón presentado ante SEC: https://www.sec.gov/Archives/edgar/data/1264089/000110465921041704/tm2110003d1_ex99-1.htm . Ejemplo industrial de integración CCD y Merrill–Crowe; no trasladar parámetros de otra mina.
- Código Internacional del Cianuro: https://cyanidecode.org/ (programa voluntario, no reemplaza legislación).
- GISTM: https://thegtmi.org/gistm-implementation-documents/ .
- Proveedores candidatos heredados: Metso (https://www.metso.com/commodities/gold/), Jinpeng, Xinhai; verificar alcance y fichas OEM. No se certifica selección comercial.
- Normas candidatas ISO 9001, 14001, 45001, 55001, ISO/IEC 17025, IEC 61511 y 62443, ASME BPVC si aplica. Edición y aplicabilidad por verificar. Bibliografía candidata: Marsden y House, The Chemistry of Gold Extraction; Adams, Gold Ore Processing.
