# Capítulo 1 — Lavado y separación sólido-líquido

Proyecto doctoral conceptual | MC-MASTER-001 | R00 | 10-12-2026 | 500 t/d de sólidos secos de referencia en planta integral; caudal de solución del módulo pendiente. No apto para construcción.

## Función y principio
Separar la solución portadora de metal de los sólidos; evaluar arrastre y claridad.

## Interfaces y frontera
Pulpa lixiviada → solución rica y sólidos lavados. Las corrientes de retorno se contabilizan una sola vez en el balance global.

## Activos y fichas requeridas
| TAG | Activo | Origen | Ficha requerida |
|---|---|---|---|
| MC-E01-01 | Espesadores CCD | T14-E01-01 | FT-MC-E01-01 |
| MC-E01-02 | bombas | T14-E01-02 | FT-MC-E01-02 |
| MC-E01-03 | tanques | T14-E01-03 | FT-MC-E01-03 |
| MC-E01-04 | filtros | T14-E01-04 | FT-MC-E01-04 |
| MC-E01-05 | Muestreador de solución rica | Propuesto | FT-MC-E01-05 |

Para cada ficha solicitar modelo, capacidad, materiales, envolvente, potencia, interfaces, manual IOM, repuestos, FAT/SAT y garantía. No hay selección ni dimensionamiento aprobado.

## Criterios de investigación y validación
CCD; evaluar alternativas de filtración según ensayos. Evaluar claridad, arrastre de solución y disponibilidad de separación. Comparar dominios de mineral, replicar mediciones, estimar incertidumbre y reconciliar entradas, salidas e inventarios. Registrar hipótesis, variables de confusión y límites de validez.

## Control, mantenimiento y seguridad
Verificar claridad, arrastre de solución y disponibilidad de separación mediante instrumentos seleccionados y calibrados por ingeniería. Definir inspecciones, aislamiento de energías, gestión de cambios y criticidad. Exigir evaluación de riesgos, contención, procedimientos autorizados y competencia profesional para operaciones químicas y térmicas. No se fijan condiciones químicas ni consignas operacionales.

## Balances e indicadores
- `BAL-MC-E01-01` — Masa seca y húmeda. Aplicabilidad por confirmar.
- `BAL-MC-E01-02` — Inventario y flujo de Au/Ag. Aplicabilidad por confirmar.
- `BAL-MC-E01-03` — Agua y recirculaciones. Aplicabilidad por confirmar.
- `BAL-MC-E01-04` — Inventario de solución retenida. Aplicabilidad por confirmar.
- `BAL-MC-E01-05` — Eficiencia de separación y lavado. Aplicabilidad por confirmar.

## Muestreo y laboratorio
- `LAB-MC-E01-01` — Pulpa de entrada: sólidos y Au/Ag. Método, frecuencia y masa de incremento por validar; registrar lote, hora, matriz y custodia.
- `LAB-MC-E01-02` — Solución rica: Au/Ag y sólidos suspendidos. Método, frecuencia y masa de incremento por validar; registrar lote, hora, matriz y custodia.
- `LAB-MC-E01-03` — Sólidos lavados: Au/Ag y humedad. Método, frecuencia y masa de incremento por validar; registrar lote, hora, matriz y custodia.

## Listados documentales vinculados
Consultar [INF](MC_INF_R00.md), [PL](MC_PL_R00.md), [ACT](MC_ACT_R00.md), [BAL](MC_BAL_R00.md) y [LAB](MC_LAB_R00.md), sección MC-E01.

## Fuentes y marco de referencia
- Biblioteca del proyecto: TES-AU-MASTER-001_R01.md, R02_FICHAS, R03_INFOGRAFIAS, R04_PLANOS y R05_LAYOUTS; inventario_activos_fichas.csv; lámina Solución 5. Los nombres T14 son heredados; las ampliaciones MC son propuestas.
- National Academies (2023), The Potential Impacts of Gold Mining in Virginia, capítulo de procesamiento: https://www.nationalacademies.org/read/26643/chapter/5 . Contexto de recuperación por cementación y necesidad de separación de solución.
- Informe técnico de El Peñón presentado ante SEC: https://www.sec.gov/Archives/edgar/data/1264089/000110465921041704/tm2110003d1_ex99-1.htm . Ejemplo industrial de integración CCD y Merrill–Crowe; no trasladar parámetros de otra mina.
- Código Internacional del Cianuro: https://cyanidecode.org/ (programa voluntario, no reemplaza legislación).
- GISTM: https://thegtmi.org/gistm-implementation-documents/ .
- Proveedores candidatos heredados: Metso (https://www.metso.com/commodities/gold/), Jinpeng, Xinhai; verificar alcance y fichas OEM. No se certifica selección comercial.
- Normas candidatas ISO 9001, 14001, 45001, 55001, ISO/IEC 17025, IEC 61511 y 62443, ASME BPVC si aplica. Edición y aplicabilidad por verificar. Bibliografía candidata: Marsden y House, The Chemistry of Gold Extraction; Adams, Gold Ore Processing.
