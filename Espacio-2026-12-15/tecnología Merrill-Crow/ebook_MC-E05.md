# Capítulo 5 — Servicios transversales

Proyecto doctoral conceptual | MC-MASTER-001 | R00 | 10-12-2026 | 500 t/d de sólidos secos de referencia en planta integral; caudal de solución del módulo pendiente. No apto para construcción.

## Función y principio
Soporte común de energía, control, laboratorio, mantenimiento y seguridad; no es una etapa de recuperación.

## Interfaces y frontera
Energía, agua, insumos y datos → servicios a todas las áreas. Las corrientes de retorno se contabilizan una sola vez en el balance global.

## Activos y fichas requeridas
| TAG | Activo | Origen | Ficha requerida |
|---|---|---|---|
| MC-E05-01 | Subestación | T14-E05-01 | FT-MC-E05-01 |
| MC-E05-02 | MCC | T14-E05-02 | FT-MC-E05-02 |
| MC-E05-03 | PLC/SCADA | T14-E05-03 | FT-MC-E05-03 |
| MC-E05-04 | laboratorio | T14-E05-04 | FT-MC-E05-04 |
| MC-E05-05 | taller | T14-E05-05 | FT-MC-E05-05 |
| MC-E05-06 | sistemas de emergencia | T14-E05-06 | FT-MC-E05-06 |
| MC-E05-07 | Sistema de gestión segregada de reactivos | Propuesto | FT-MC-E05-07 |

Para cada ficha solicitar modelo, capacidad, materiales, envolvente, potencia, interfaces, manual IOM, repuestos, FAT/SAT y garantía. No hay selección ni dimensionamiento aprobado.

## Criterios de investigación y validación
Evaluar criticidad, redundancia y competencia técnica. Evaluar disponibilidad, integridad de barreras y trazabilidad. Comparar dominios de mineral, replicar mediciones, estimar incertidumbre y reconciliar entradas, salidas e inventarios. Registrar hipótesis, variables de confusión y límites de validez.

## Control, mantenimiento y seguridad
Verificar disponibilidad, integridad de barreras y trazabilidad mediante instrumentos seleccionados y calibrados por ingeniería. Definir inspecciones, aislamiento de energías, gestión de cambios y criticidad. Exigir evaluación de riesgos, contención, procedimientos autorizados y competencia profesional para operaciones químicas y térmicas. No se fijan condiciones químicas ni consignas operacionales.

## Balances e indicadores
- `BAL-MC-E05-01` — Masa seca y húmeda. Aplicabilidad por confirmar.
- `BAL-MC-E05-02` — Inventario y flujo de Au/Ag. Aplicabilidad por confirmar.
- `BAL-MC-E05-03` — Agua y recirculaciones. Aplicabilidad por confirmar.
- `BAL-MC-E05-04` — Consumo y distribución de servicios. Aplicabilidad por confirmar.
- `BAL-MC-E05-05` — Disponibilidad e inventarios auxiliares. Aplicabilidad por confirmar.

## Muestreo y laboratorio
- `LAB-MC-E05-01` — Agua de servicio: calidad. Método, frecuencia y masa de incremento por validar; registrar lote, hora, matriz y custodia.
- `LAB-MC-E05-02` — QA/QC: blancos, duplicados y materiales certificados. Método, frecuencia y masa de incremento por validar; registrar lote, hora, matriz y custodia.
- `LAB-MC-E05-03` — Verificación metrológica. Método, frecuencia y masa de incremento por validar; registrar lote, hora, matriz y custodia.

## Listados documentales vinculados
Consultar [INF](MC_INF_R00.md), [PL](MC_PL_R00.md), [ACT](MC_ACT_R00.md), [BAL](MC_BAL_R00.md) y [LAB](MC_LAB_R00.md), sección MC-E05.

## Fuentes y marco de referencia
- Biblioteca del proyecto: TES-AU-MASTER-001_R01.md, R02_FICHAS, R03_INFOGRAFIAS, R04_PLANOS y R05_LAYOUTS; inventario_activos_fichas.csv; lámina Solución 5. Los nombres T14 son heredados; las ampliaciones MC son propuestas.
- National Academies (2023), The Potential Impacts of Gold Mining in Virginia, capítulo de procesamiento: https://www.nationalacademies.org/read/26643/chapter/5 . Contexto de recuperación por cementación y necesidad de separación de solución.
- Informe técnico de El Peñón presentado ante SEC: https://www.sec.gov/Archives/edgar/data/1264089/000110465921041704/tm2110003d1_ex99-1.htm . Ejemplo industrial de integración CCD y Merrill–Crowe; no trasladar parámetros de otra mina.
- Código Internacional del Cianuro: https://cyanidecode.org/ (programa voluntario, no reemplaza legislación).
- GISTM: https://thegtmi.org/gistm-implementation-documents/ .
- Proveedores candidatos heredados: Metso (https://www.metso.com/commodities/gold/), Jinpeng, Xinhai; verificar alcance y fichas OEM. No se certifica selección comercial.
- Normas candidatas ISO 9001, 14001, 45001, 55001, ISO/IEC 17025, IEC 61511 y 62443, ASME BPVC si aplica. Edición y aplicabilidad por verificar. Bibliografía candidata: Marsden y House, The Chemistry of Gold Extraction; Adams, Gold Ore Processing.
