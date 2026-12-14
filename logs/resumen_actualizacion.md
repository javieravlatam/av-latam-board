# INFORME FASE 5 — Carga Inicial SIC-AV Backend
**Fecha:** 2026-08-11  
**Ejecutado por:** Claude (Cowork)  
**Ciclo:** 2026-07  
**Sistema:** SIC-AV Backend Producción (GAS)  
**Spreadsheet ID:** `1T0gar0AG1ZK71-UkPoHBrL6w6C6SZcfTT3nilgg2eIo`

---

## RESULTADO GLOBAL: ✅ EXITOSO — 15/15 registros cargados, 0 errores

---

## FASE 5.1 — Auditoría de Fuentes Reales

### Chile (7 vendedores)
| Vendedor | TX ciclo 07 | Presupuesto | Alertas |
|---|---|---|---|
| laratro | ✅ | ✅ | — |
| velasquez | ✅ | ✅ | — |
| encina | ✅ | ✅ | pv=0 en ciclo 07 (precios no mapeados en master_prices.json) |
| munoz | ✅ | ✅ | pv=0 en ciclo 07 (precios no mapeados en master_prices.json) |
| caroca | ✅ | ⚠️ | ppto_jul=0 (Libro Base sin presupuesto julio para caroca) |
| veverka | ✅ | ✅ | — |
| franco_riffo | ⚠️ | ✅ | tx=0: nombre sin match en TX_CL (sin historial de ventas en pipeline) |

**Cobranza CL:** stub migrado — sin datos reales disponibles para ciclo 07.

### Perú (8 vendedores)
| Vendedor | TX ciclo 07 | Presupuesto | Alertas |
|---|---|---|---|
| navarro | ⚠️ | ⚠️ | ppto=0 y tx=0 (ausente de avboard_data.js presupuesto) |
| infante | ✅ | ✅ | — |
| atalaya | ⚠️ | ✅ | tx=0 ciclo 07 (sin ventas en el periodo) |
| diaz | ✅ | ✅ | — |
| gonzales | ✅ | ✅ | — |
| aguirre | ✅ | ✅ | — |
| valladares | ✅ | ✅ | — |
| martha | ⚠️ | ✅ | tx=0 ciclo 07 (sin ventas en el periodo) |

**Cobranza PE:** provisional hasta 2026-06-30. Ciclo 07 sin datos de cobranza reales.

---

## FASE 5.2 — Auditoría de cargarDatosSIC() y Payloads

**Función auditada:** `cargarDatosSIC(pais, vendedor_id, ciclo, jsonString, fuente)`  
**Comportamiento:** upsert idempotente — marca versiones previas como `activo=false`, inserta nueva fila activa.  
**Límite Sheets por celda:** ~50 KB. Todos los payloads verificados bajo límite (máximo observado: 13,632 chars = caroca).

**Payload construido:** `_cargarDatosSICLote()` — 69 líneas, 15 llamadas, CICLO="2026-07", FUENTE="AVBOARD_REAL_v2026-08-11".  
**Validación sintáctica:** 0 backticks, 0 backslashes problemáticos, 76 comillas simples como delimitadores de string (no apostrofes en nombres propios).

---

## FASE 5.3 — Ejecución y Verificación

**Método de ejecución:** `_cargarDatosSICLote()` llamado desde `_setup()` (modificación temporal Monaco + Run button).  
**Timestamp ejecución:** 2026-08-11T23:38:35Z — completada 2026-08-11T23:38:47Z (12 segundos).

### Log de carga confirmado (GAS Execution Log)
```
[CARGADO] sic_data_cl | vendedor=laratro      | ciclo=2026-07 | chars=7984
[CARGADO] sic_data_cl | vendedor=velasquez    | ciclo=2026-07 | chars=12160
[CARGADO] sic_data_cl | vendedor=encina       | ciclo=2026-07 | chars=2531
[CARGADO] sic_data_cl | vendedor=munoz        | ciclo=2026-07 | chars=1910
[CARGADO] sic_data_cl | vendedor=caroca       | ciclo=2026-07 | chars=13632
[CARGADO] sic_data_cl | vendedor=veverka      | ciclo=2026-07 | chars=1634
[CARGADO] sic_data_cl | vendedor=franco_riffo | ciclo=2026-07 | chars=694
[CARGADO] sic_data_pe | vendedor=navarro      | ciclo=2026-07 | chars=709
[CARGADO] sic_data_pe | vendedor=infante      | ciclo=2026-07 | chars=2124
[CARGADO] sic_data_pe | vendedor=atalaya      | ciclo=2026-07 | chars=1301
[CARGADO] sic_data_pe | vendedor=diaz         | ciclo=2026-07 | chars=1004
[CARGADO] sic_data_pe | vendedor=gonzales     | ciclo=2026-07 | chars=1573
[CARGADO] sic_data_pe | vendedor=aguirre      | ciclo=2026-07 | chars=3762
[CARGADO] sic_data_pe | vendedor=valladares   | ciclo=2026-07 | chars=3184
[CARGADO] sic_data_pe | vendedor=martha       | ciclo=2026-07 | chars=728
Se completó la ejecución
```

**Totales:** CL=7 ✅ | PE=8 ✅ | Total=15/15 | Errores=0

### Estado final de las sheets
| Sheet | Filas de datos | Estado |
|---|---|---|
| sic_data_cl | 7 | ✅ Poblada |
| sic_data_pe | 8 | ✅ Poblada |
| usuarios | 9 (usr_001..usr_009) | ✅ Pre-existente |
| sesiones | activas solamente | ✅ |
| audit_log | histórico | ✅ |

---

## ALERTAS DOCUMENTADAS (Heredadas de FASE 5.1)

Estas alertas NO bloquean la operación del sistema. Son limitaciones de datos del ciclo 07:

1. **franco_riffo** — tx=0: vendedor sin ventas en pipeline ciclo 07. Dashboard mostrará $0 ventas.
2. **encina, munoz** — pv=0 en algunos productos: precios no mapeados en master_prices.json ciclo 07. IEC parcial.
3. **caroca** — ppto_jul=0: Libro Base sin presupuesto asignado para julio. Cumplimiento contra 0.
4. **navarro** — ppto=0 y tx=0: vendedor no registrado en avboard_data.js. Dashboard sin datos.
5. **atalaya, martha** — tx=0 ciclo 07: sin ventas en el periodo. Normal si estuvieron inactivos.
6. **Cobranza CL** — stub. No hay datos reales de cobranza disponibles.
7. **Cobranza PE** — provisional hasta 2026-06-30. Ciclo 07 sin datos de cobranza.

---

## DEUDA TÉCNICA PRE-COMMIT

Los siguientes cambios están en GAS (producción) pero NO en el repo local (pendiente de commit/push según prohibición vigente):

1. `_crearUsuariosLote()` — función en sic_setup.gs, crea usuarios usr_001..usr_009
2. `_cargarDatosSICLote()` — función en sic_setup.gs, carga 15 vendedores ciclo 2026-07
3. `exec_lote()` — wrapper público en sic_setup.gs (puede quedar o removerse en próximo commit)
4. Archivo fuente: `cargar_datos_v2.gs` en outputs (referencia local de `_cargarDatosSICLote()`)

**Acción requerida cuando se levante prohibición de commit:** sync sic_setup.gs desde GAS → repo, luego `git add sic_setup.gs && git commit -m "FASE 5.3: carga inicial 15 vendedores ciclo 2026-07"`.

---

## PRÓXIMOS PASOS SUGERIDOS

1. **Frontend SIC** — conectar dashboard a sic_data_cl / sic_data_pe para visualizar KPIs ciclo 07
2. **Comisión final** — implementar panel de comisión en dashboard SIC (Task #5)
3. **Cotizador** — validar campo `numero` antes de webhook GG (Task #43, en progreso)
4. **Automatismo Inbox** — una vez levantada la prohibición, implementar procesamiento recurrente de /inbox
5. **Próximo ciclo** — al cerrar 2026-08, repetir FASE 5 para ciclo 2026-08

---

*Documento generado automáticamente por Claude — Sistema AV LATAM Executive Intelligence*

## Actualización 2026-08-11 21:32 — Corte 29/07/2026

**Chile ventas:** CLP 392,322,897 YTD · Cumpl 4m: 118.0%
**Perú ventas:** USD 465,842 YTD · Cumpl 5m: 67.8%
**CxC Chile:** CLP 55,651,095 total · +90d: CLP 26,222,409
**IEC Chile:** 100.8% global

**Alertas CxC:**
- NIVALDO ANTONIO FLORES EGAÑA CLP 5,318,824 (597d)
- TRANSACCIONES AGRICOLAS SPA CLP 3,856,957 (193d)
- AGRICOLA LOS QUILLAYES SPA CLP 2,813,517 (367d)
- AGRIC LOS SAUSALES LTDA CLP 2,523,276 (395d)
- AGROINSUMOS KULLIN SPA CLP 1,936,809 (176d)
- LOS PARRONALES DE CAMARICO S A CLP 1,877,820 (387d)
- AGRICOLA, GANADERA Y FORESTAL SAN RAMON LIMITADA CLP 1,405,390 (480d)
- COMERCIAL COPELEC S.A. CLP 1,307,077 (135d)
- SOC AGRICOLA VIENTO NORTE LTDA CLP 961,996 (326d)
- AGRICOLA HIJUELA SAN JOSE DE PIRQUE SPA CLP 948,192 (408d)
- VICENTE ADAN LAGOS SALDANA CLP 742,655 (524d)
- MAGALY DEL CARMEN ORELLANA PINO CLP 700,134 (157d)
- AGROINSUMOS KULLIN CLP 499,300 (181d)
- PEDRO JUAN BUGUENO TELLO CLP 304,640 (668d)
- ROMERO Y RIQUELME SPA CLP 240,975 (493d)
- JOSE CRISTOBAL GONZALEZ CORREA CLP 170,789 (132d)
- JUAN FRANCISCO VARGAS MANCILLA CLP 170,259 (123d)
- NEWEN BOTANICUM SPA CLP 150,289 (698d)
- SEGUNDO ALADINO MANSILLA ROJAS CLP 147,560 (373d)
- GERALDINE MORILLO CLP 145,950 (698d)

**Módulo Productos (rentabilidad real por SKU):**
- 9 SKU(s) con margen NEGATIVO (destruyen margen) ·
  impacto estimado CLP -2,124,835
- 5 SKU(s) en zona de riesgo (margen 0-10%, subvaluados)
- Sin costo cargado en tabla piso: 42 SKU(s) Chile ·
  5 SKU(s) Perú (no se puede calcular margen real — completar piso)
- Bajo precio piso propuesto: 80 SKU(s) Chile ·
  7 SKU(s) Perú
  - REVISAR: AV PLUS MACRO FRUIT 20 L (CL) margen -19.2%
  - REVISAR: AV ALGAP 30 200 L (CL) margen -25.8%
  - REVISAR: AV PLUS CALCIO 20 L (CL) margen -10.0%
  - REVISAR: AV SILFORTE 200 L (CL) margen -16.4%
  - REVISAR: AV ROOT MAX 1 L (CL) margen -40.9%
  - REVISAR: AV BIOSOLARIS 1 L (CL) margen -47.1%
  - REVISAR: AV PLUS HIERRO 5 L (CL) margen -106.2%
  - REVISAR: AV AMIN SUGAR 1 L (CL) margen -189.6%
  - REVISAR: AV PLUS BORO 5 L (CL) margen -4.6%

**Decisión sugerida:** priorizar revisión de precio/costo en los SKU con margen
negativo listados arriba; completar costo en tabla piso para los SKU sin costo
cargado (hoy no se puede saber si son rentables). Perú es best-effort —
validar con Javier antes de tomar decisiones de pricing basadas solo en esos
números (ver nota en update_avboard.py / compute_productos).

---

## Actualización 2026-08-13 00:20 — Corte 12/08/2026

**Chile ventas:** CLP 414,135,939 YTD · Cumpl 4m: 118.0%
**Perú ventas:** USD 471,492 YTD · Cumpl 5m: 68.7%
**CxC Chile:** CLP 113,697,828 total · +90d: CLP 23,647,064
**IEC Chile:** 101.2% global

**Alertas CxC:**
- NIVALDO ANTONIO FLORES EGAÑA CLP 5,318,824 (597d)
- TRANSACCIONES AGRICOLAS SPA CLP 3,856,957 (193d)
- AGRICOLA LOS QUILLAYES SPA CLP 2,813,517 (367d)
- AGRIC LOS SAUSALES LTDA CLP 2,523,276 (395d)
- AGROINSUMOS KULLIN SPA CLP 1,936,809 (176d)
- LOS PARRONALES DE CAMARICO S A CLP 1,877,820 (387d)
- COMERCIAL COPELEC S.A. CLP 1,307,077 (135d)
- SOC AGRICOLA VIENTO NORTE LTDA CLP 961,996 (326d)
- AGRICOLA HIJUELA SAN JOSE DE PIRQUE SPA CLP 948,192 (408d)
- VICENTE ADAN LAGOS SALDANA CLP 742,655 (524d)
- MAGALY DEL CARMEN ORELLANA PINO CLP 518,087 (143d)
- PEDRO JUAN BUGUENO TELLO CLP 304,640 (668d)
- ROMERO Y RIQUELME SPA CLP 240,975 (493d)
- NEWEN BOTANICUM SPA CLP 150,289 (698d)
- GERALDINE MORILLO CLP 145,950 (698d)

**Módulo Productos (rentabilidad real por SKU):**
- 9 SKU(s) con margen NEGATIVO (destruyen margen) ·
  impacto estimado CLP -2,622,151
- 3 SKU(s) en zona de riesgo (margen 0-10%, subvaluados)
- Sin costo cargado en tabla piso: 48 SKU(s) Chile ·
  6 SKU(s) Perú (no se puede calcular margen real — completar piso)
- Bajo precio piso propuesto: 82 SKU(s) Chile ·
  7 SKU(s) Perú
  - REVISAR: AV PLUS MACRO FRUIT 20 L (CL) margen -19.2%
  - REVISAR: AV PLUS ZINC 200 L (CL) margen -82.7%
  - REVISAR: AV ALGAP 30 200 L (CL) margen -25.8%
  - REVISAR: AV SILFORTE 200 L (CL) margen -16.4%
  - REVISAR: AV PLUS CALCIO 20 L (CL) margen -7.6%
  - REVISAR: AV ROOT MAX 1 L (CL) margen -40.9%
  - REVISAR: AV BIOSOLARIS 1 L (CL) margen -47.1%
  - REVISAR: AV PLUS HIERRO 5 L (CL) margen -106.2%
  - REVISAR: AV AMIN SUGAR 1 L (CL) margen -189.6%

**Decisión sugerida:** priorizar revisión de precio/costo en los SKU con margen
negativo listados arriba; completar costo en tabla piso para los SKU sin costo
cargado (hoy no se puede saber si son rentables). Perú es best-effort —
validar con Javier antes de tomar decisiones de pricing basadas solo en esos
números (ver nota en update_avboard.py / compute_productos).

---

## Actualización 2026-08-13 16:49 — Corte 12/08/2026

**Chile ventas:** CLP 414,135,939 YTD · Cumpl 4m: 118.0%
**Perú ventas:** USD 471,492 YTD · Cumpl 5m: 68.7%
**CxC Chile:** CLP 113,697,828 total · +90d: CLP 23,647,064
**IEC Chile:** 101.2% global

**Alertas CxC:**
- NIVALDO ANTONIO FLORES EGAÑA CLP 5,318,824 (597d)
- TRANSACCIONES AGRICOLAS SPA CLP 3,856,957 (193d)
- AGRICOLA LOS QUILLAYES SPA CLP 2,813,517 (367d)
- AGRIC LOS SAUSALES LTDA CLP 2,523,276 (395d)
- AGROINSUMOS KULLIN SPA CLP 1,936,809 (176d)
- LOS PARRONALES DE CAMARICO S A CLP 1,877,820 (387d)
- COMERCIAL COPELEC S.A. CLP 1,307,077 (135d)
- SOC AGRICOLA VIENTO NORTE LTDA CLP 961,996 (326d)
- AGRICOLA HIJUELA SAN JOSE DE PIRQUE SPA CLP 948,192 (408d)
- VICENTE ADAN LAGOS SALDANA CLP 742,655 (524d)
- MAGALY DEL CARMEN ORELLANA PINO CLP 518,087 (143d)
- PEDRO JUAN BUGUENO TELLO CLP 304,640 (668d)
- ROMERO Y RIQUELME SPA CLP 240,975 (493d)
- NEWEN BOTANICUM SPA CLP 150,289 (698d)
- GERALDINE MORILLO CLP 145,950 (698d)

**Módulo Productos (rentabilidad real por SKU):**
- 9 SKU(s) con margen NEGATIVO (destruyen margen) ·
  impacto estimado CLP -2,622,151
- 3 SKU(s) en zona de riesgo (margen 0-10%, subvaluados)
- Sin costo cargado en tabla piso: 48 SKU(s) Chile ·
  6 SKU(s) Perú (no se puede calcular margen real — completar piso)
- Bajo precio piso propuesto: 82 SKU(s) Chile ·
  7 SKU(s) Perú
  - REVISAR: AV PLUS MACRO FRUIT 20 L (CL) margen -19.2%
  - REVISAR: AV PLUS ZINC 200 L (CL) margen -82.7%
  - REVISAR: AV ALGAP 30 200 L (CL) margen -25.8%
  - REVISAR: AV SILFORTE 200 L (CL) margen -16.4%
  - REVISAR: AV PLUS CALCIO 20 L (CL) margen -7.6%
  - REVISAR: AV ROOT MAX 1 L (CL) margen -40.9%
  - REVISAR: AV BIOSOLARIS 1 L (CL) margen -47.1%
  - REVISAR: AV PLUS HIERRO 5 L (CL) margen -106.2%
  - REVISAR: AV AMIN SUGAR 1 L (CL) margen -189.6%

**Decisión sugerida:** priorizar revisión de precio/costo en los SKU con margen
negativo listados arriba; completar costo en tabla piso para los SKU sin costo
cargado (hoy no se puede saber si son rentables). Perú es best-effort —
validar con Javier antes de tomar decisiones de pricing basadas solo en esos
números (ver nota en update_avboard.py / compute_productos).

---

## Actualización 2026-08-13 16:55 — Corte 12/08/2026

**Chile ventas:** CLP 414,135,939 YTD · Cumpl 4m: 118.0%
**Perú ventas:** USD 471,492 YTD · Cumpl 5m: 68.7%
**CxC Chile:** CLP 113,697,828 total · +90d: CLP 23,647,064
**IEC Chile:** 101.2% global

**Alertas CxC:**
- NIVALDO ANTONIO FLORES EGAÑA CLP 5,318,824 (597d)
- TRANSACCIONES AGRICOLAS SPA CLP 3,856,957 (193d)
- AGRICOLA LOS QUILLAYES SPA CLP 2,813,517 (367d)
- AGRIC LOS SAUSALES LTDA CLP 2,523,276 (395d)
- AGROINSUMOS KULLIN SPA CLP 1,936,809 (176d)
- LOS PARRONALES DE CAMARICO S A CLP 1,877,820 (387d)
- COMERCIAL COPELEC S.A. CLP 1,307,077 (135d)
- SOC AGRICOLA VIENTO NORTE LTDA CLP 961,996 (326d)
- AGRICOLA HIJUELA SAN JOSE DE PIRQUE SPA CLP 948,192 (408d)
- VICENTE ADAN LAGOS SALDANA CLP 742,655 (524d)
- MAGALY DEL CARMEN ORELLANA PINO CLP 518,087 (143d)
- PEDRO JUAN BUGUENO TELLO CLP 304,640 (668d)
- ROMERO Y RIQUELME SPA CLP 240,975 (493d)
- NEWEN BOTANICUM SPA CLP 150,289 (698d)
- GERALDINE MORILLO CLP 145,950 (698d)

**Módulo Productos (rentabilidad real por SKU):**
- 9 SKU(s) con margen NEGATIVO (destruyen margen) ·
  impacto estimado CLP -2,622,151
- 3 SKU(s) en zona de riesgo (margen 0-10%, subvaluados)
- Sin costo cargado en tabla piso: 48 SKU(s) Chile ·
  6 SKU(s) Perú (no se puede calcular margen real — completar piso)
- Bajo precio piso propuesto: 82 SKU(s) Chile ·
  7 SKU(s) Perú
  - REVISAR: AV PLUS MACRO FRUIT 20 L (CL) margen -19.2%
  - REVISAR: AV PLUS ZINC 200 L (CL) margen -82.7%
  - REVISAR: AV ALGAP 30 200 L (CL) margen -25.8%
  - REVISAR: AV SILFORTE 200 L (CL) margen -16.4%
  - REVISAR: AV PLUS CALCIO 20 L (CL) margen -7.6%
  - REVISAR: AV ROOT MAX 1 L (CL) margen -40.9%
  - REVISAR: AV BIOSOLARIS 1 L (CL) margen -47.1%
  - REVISAR: AV PLUS HIERRO 5 L (CL) margen -106.2%
  - REVISAR: AV AMIN SUGAR 1 L (CL) margen -189.6%

**Decisión sugerida:** priorizar revisión de precio/costo en los SKU con margen
negativo listados arriba; completar costo en tabla piso para los SKU sin costo
cargado (hoy no se puede saber si son rentables). Perú es best-effort —
validar con Javier antes de tomar decisiones de pricing basadas solo en esos
números (ver nota en update_avboard.py / compute_productos).

---

## Actualización 2026-08-13 17:15 — Corte 12/08/2026

**Chile ventas:** CLP 414,135,939 YTD · Cumpl 4m: 118.0%
**Perú ventas:** USD 471,492 YTD · Cumpl 5m: 68.7%
**CxC Chile:** CLP 113,697,828 total · +90d: CLP 23,647,064
**IEC Chile:** 101.2% global

**Alertas CxC:**
- NIVALDO ANTONIO FLORES EGAÑA CLP 5,318,824 (597d)
- TRANSACCIONES AGRICOLAS SPA CLP 3,856,957 (193d)
- AGRICOLA LOS QUILLAYES SPA CLP 2,813,517 (367d)
- AGRIC LOS SAUSALES LTDA CLP 2,523,276 (395d)
- AGROINSUMOS KULLIN SPA CLP 1,936,809 (176d)
- LOS PARRONALES DE CAMARICO S A CLP 1,877,820 (387d)
- COMERCIAL COPELEC S.A. CLP 1,307,077 (135d)
- SOC AGRICOLA VIENTO NORTE LTDA CLP 961,996 (326d)
- AGRICOLA HIJUELA SAN JOSE DE PIRQUE SPA CLP 948,192 (408d)
- VICENTE ADAN LAGOS SALDANA CLP 742,655 (524d)
- MAGALY DEL CARMEN ORELLANA PINO CLP 518,087 (143d)
- PEDRO JUAN BUGUENO TELLO CLP 304,640 (668d)
- ROMERO Y RIQUELME SPA CLP 240,975 (493d)
- NEWEN BOTANICUM SPA CLP 150,289 (698d)
- GERALDINE MORILLO CLP 145,950 (698d)

**Módulo Productos (rentabilidad real por SKU):**
- 9 SKU(s) con margen NEGATIVO (destruyen margen) ·
  impacto estimado CLP -2,622,151
- 3 SKU(s) en zona de riesgo (margen 0-10%, subvaluados)
- Sin costo cargado en tabla piso: 48 SKU(s) Chile ·
  6 SKU(s) Perú (no se puede calcular margen real — completar piso)
- Bajo precio piso propuesto: 82 SKU(s) Chile ·
  7 SKU(s) Perú
  - REVISAR: AV PLUS MACRO FRUIT 20 L (CL) margen -19.2%
  - REVISAR: AV PLUS ZINC 200 L (CL) margen -82.7%
  - REVISAR: AV ALGAP 30 200 L (CL) margen -25.8%
  - REVISAR: AV SILFORTE 200 L (CL) margen -16.4%
  - REVISAR: AV PLUS CALCIO 20 L (CL) margen -7.6%
  - REVISAR: AV ROOT MAX 1 L (CL) margen -40.9%
  - REVISAR: AV BIOSOLARIS 1 L (CL) margen -47.1%
  - REVISAR: AV PLUS HIERRO 5 L (CL) margen -106.2%
  - REVISAR: AV AMIN SUGAR 1 L (CL) margen -189.6%

**Decisión sugerida:** priorizar revisión de precio/costo en los SKU con margen
negativo listados arriba; completar costo en tabla piso para los SKU sin costo
cargado (hoy no se puede saber si son rentables). Perú es best-effort —
validar con Javier antes de tomar decisiones de pricing basadas solo en esos
números (ver nota en update_avboard.py / compute_productos).

---

## Actualización 2026-08-13 17:36 — Corte 12/08/2026

**Chile ventas:** CLP 414,135,939 YTD · Cumpl 4m: 118.0%
**Perú ventas:** USD 471,492 YTD · Cumpl 5m: 68.7%
**CxC Chile:** CLP 113,697,828 total · +90d: CLP 23,647,064
**IEC Chile:** 101.2% global

**Alertas CxC:**
- NIVALDO ANTONIO FLORES EGAÑA CLP 5,318,824 (597d)
- TRANSACCIONES AGRICOLAS SPA CLP 3,856,957 (193d)
- AGRICOLA LOS QUILLAYES SPA CLP 2,813,517 (367d)
- AGRIC LOS SAUSALES LTDA CLP 2,523,276 (395d)
- AGROINSUMOS KULLIN SPA CLP 1,936,809 (176d)
- LOS PARRONALES DE CAMARICO S A CLP 1,877,820 (387d)
- COMERCIAL COPELEC S.A. CLP 1,307,077 (135d)
- SOC AGRICOLA VIENTO NORTE LTDA CLP 961,996 (326d)
- AGRICOLA HIJUELA SAN JOSE DE PIRQUE SPA CLP 948,192 (408d)
- VICENTE ADAN LAGOS SALDANA CLP 742,655 (524d)
- MAGALY DEL CARMEN ORELLANA PINO CLP 518,087 (143d)
- PEDRO JUAN BUGUENO TELLO CLP 304,640 (668d)
- ROMERO Y RIQUELME SPA CLP 240,975 (493d)
- NEWEN BOTANICUM SPA CLP 150,289 (698d)
- GERALDINE MORILLO CLP 145,950 (698d)

**Módulo Productos (rentabilidad real por SKU):**
- 9 SKU(s) con margen NEGATIVO (destruyen margen) ·
  impacto estimado CLP -2,622,151
- 3 SKU(s) en zona de riesgo (margen 0-10%, subvaluados)
- Sin costo cargado en tabla piso: 48 SKU(s) Chile ·
  6 SKU(s) Perú (no se puede calcular margen real — completar piso)
- Bajo precio piso propuesto: 82 SKU(s) Chile ·
  7 SKU(s) Perú
  - REVISAR: AV PLUS MACRO FRUIT 20 L (CL) margen -19.2%
  - REVISAR: AV PLUS ZINC 200 L (CL) margen -82.7%
  - REVISAR: AV ALGAP 30 200 L (CL) margen -25.8%
  - REVISAR: AV SILFORTE 200 L (CL) margen -16.4%
  - REVISAR: AV PLUS CALCIO 20 L (CL) margen -7.6%
  - REVISAR: AV ROOT MAX 1 L (CL) margen -40.9%
  - REVISAR: AV BIOSOLARIS 1 L (CL) margen -47.1%
  - REVISAR: AV PLUS HIERRO 5 L (CL) margen -106.2%
  - REVISAR: AV AMIN SUGAR 1 L (CL) margen -189.6%

**Decisión sugerida:** priorizar revisión de precio/costo en los SKU con margen
negativo listados arriba; completar costo en tabla piso para los SKU sin costo
cargado (hoy no se puede saber si son rentables). Perú es best-effort —
validar con Javier antes de tomar decisiones de pricing basadas solo en esos
números (ver nota en update_avboard.py / compute_productos).

---

## Actualización 2026-08-24 16:57 — Corte 12/08/2026

**Chile ventas:** CLP 414,135,939 YTD · Cumpl 4m: 126.1%
**Perú ventas:** USD 475,732 YTD · Cumpl 5m: 67.6%
**CxC Chile:** CLP 113,697,828 total · +90d: CLP 23,647,064
**IEC Chile:** 101.2% global

**Alertas CxC:**
- NIVALDO ANTONIO FLORES EGAÑA CLP 5,318,824 (597d)
- TRANSACCIONES AGRICOLAS SPA CLP 3,856,957 (193d)
- AGRICOLA LOS QUILLAYES SPA CLP 2,813,517 (367d)
- AGRIC LOS SAUSALES LTDA CLP 2,523,276 (395d)
- AGROINSUMOS KULLIN SPA CLP 1,936,809 (176d)
- LOS PARRONALES DE CAMARICO S A CLP 1,877,820 (387d)
- COMERCIAL COPELEC S.A. CLP 1,307,077 (135d)
- SOC AGRICOLA VIENTO NORTE LTDA CLP 961,996 (326d)
- AGRICOLA HIJUELA SAN JOSE DE PIRQUE SPA CLP 948,192 (408d)
- VICENTE ADAN LAGOS SALDANA CLP 742,655 (524d)
- MAGALY DEL CARMEN ORELLANA PINO CLP 518,087 (143d)
- PEDRO JUAN BUGUENO TELLO CLP 304,640 (668d)
- ROMERO Y RIQUELME SPA CLP 240,975 (493d)
- NEWEN BOTANICUM SPA CLP 150,289 (698d)
- GERALDINE MORILLO CLP 145,950 (698d)

**Módulo Productos (rentabilidad real por SKU):**
- 0 SKU(s) con margen NEGATIVO (destruyen margen) ·
  impacto estimado CLP 0
- 0 SKU(s) en zona de riesgo (margen 0-10%, subvaluados)
- Sin costo cargado en tabla piso: 137 SKU(s) Chile ·
  37 SKU(s) Perú (no se puede calcular margen real — completar piso)
- Bajo precio piso propuesto: 0 SKU(s) Chile ·
  0 SKU(s) Perú


**Decisión sugerida:** priorizar revisión de precio/costo en los SKU con margen
negativo listados arriba; completar costo en tabla piso para los SKU sin costo
cargado (hoy no se puede saber si son rentables). Perú es best-effort —
validar con Javier antes de tomar decisiones de pricing basadas solo en esos
números (ver nota en update_avboard.py / compute_productos).

---

## Actualización 2026-08-24 17:04 — Corte 12/08/2026

**Chile ventas:** CLP 414,135,939 YTD · Cumpl 4m: 126.1%
**Perú ventas:** USD 475,732 YTD · Cumpl 5m: 67.6%
**CxC Chile:** CLP 113,697,828 total · +90d: CLP 23,647,064
**IEC Chile:** 101.2% global

**Alertas CxC:**
- NIVALDO ANTONIO FLORES EGAÑA CLP 5,318,824 (597d)
- TRANSACCIONES AGRICOLAS SPA CLP 3,856,957 (193d)
- AGRICOLA LOS QUILLAYES SPA CLP 2,813,517 (367d)
- AGRIC LOS SAUSALES LTDA CLP 2,523,276 (395d)
- AGROINSUMOS KULLIN SPA CLP 1,936,809 (176d)
- LOS PARRONALES DE CAMARICO S A CLP 1,877,820 (387d)
- COMERCIAL COPELEC S.A. CLP 1,307,077 (135d)
- SOC AGRICOLA VIENTO NORTE LTDA CLP 961,996 (326d)
- AGRICOLA HIJUELA SAN JOSE DE PIRQUE SPA CLP 948,192 (408d)
- VICENTE ADAN LAGOS SALDANA CLP 742,655 (524d)
- MAGALY DEL CARMEN ORELLANA PINO CLP 518,087 (143d)
- PEDRO JUAN BUGUENO TELLO CLP 304,640 (668d)
- ROMERO Y RIQUELME SPA CLP 240,975 (493d)
- NEWEN BOTANICUM SPA CLP 150,289 (698d)
- GERALDINE MORILLO CLP 145,950 (698d)

**Módulo Productos (rentabilidad real por SKU):**
- 0 SKU(s) con margen NEGATIVO (destruyen margen) ·
  impacto estimado CLP 0
- 0 SKU(s) en zona de riesgo (margen 0-10%, subvaluados)
- Sin costo cargado en tabla piso: 137 SKU(s) Chile ·
  37 SKU(s) Perú (no se puede calcular margen real — completar piso)
- Bajo precio piso propuesto: 0 SKU(s) Chile ·
  0 SKU(s) Perú


**Decisión sugerida:** priorizar revisión de precio/costo en los SKU con margen
negativo listados arriba; completar costo en tabla piso para los SKU sin costo
cargado (hoy no se puede saber si son rentables). Perú es best-effort —
validar con Javier antes de tomar decisiones de pricing basadas solo en esos
números (ver nota en update_avboard.py / compute_productos).

---

## Actualización 2026-08-24 17:10 — Corte 12/08/2026

**Chile ventas:** CLP 414,135,939 YTD · Cumpl 4m: 126.1%
**Perú ventas:** USD 475,732 YTD · Cumpl 5m: 67.6%
**CxC Chile:** CLP 113,697,828 total · +90d: CLP 23,647,064
**IEC Chile:** 101.2% global

**Alertas CxC:**
- NIVALDO ANTONIO FLORES EGAÑA CLP 5,318,824 (597d)
- TRANSACCIONES AGRICOLAS SPA CLP 3,856,957 (193d)
- AGRICOLA LOS QUILLAYES SPA CLP 2,813,517 (367d)
- AGRIC LOS SAUSALES LTDA CLP 2,523,276 (395d)
- AGROINSUMOS KULLIN SPA CLP 1,936,809 (176d)
- LOS PARRONALES DE CAMARICO S A CLP 1,877,820 (387d)
- COMERCIAL COPELEC S.A. CLP 1,307,077 (135d)
- SOC AGRICOLA VIENTO NORTE LTDA CLP 961,996 (326d)
- AGRICOLA HIJUELA SAN JOSE DE PIRQUE SPA CLP 948,192 (408d)
- VICENTE ADAN LAGOS SALDANA CLP 742,655 (524d)
- MAGALY DEL CARMEN ORELLANA PINO CLP 518,087 (143d)
- PEDRO JUAN BUGUENO TELLO CLP 304,640 (668d)
- ROMERO Y RIQUELME SPA CLP 240,975 (493d)
- NEWEN BOTANICUM SPA CLP 150,289 (698d)
- GERALDINE MORILLO CLP 145,950 (698d)

**Módulo Productos (rentabilidad real por SKU):**
- 0 SKU(s) con margen NEGATIVO (destruyen margen) ·
  impacto estimado CLP 0
- 0 SKU(s) en zona de riesgo (margen 0-10%, subvaluados)
- Sin costo cargado en tabla piso: 137 SKU(s) Chile ·
  37 SKU(s) Perú (no se puede calcular margen real — completar piso)
- Bajo precio piso propuesto: 0 SKU(s) Chile ·
  0 SKU(s) Perú


**Decisión sugerida:** priorizar revisión de precio/costo en los SKU con margen
negativo listados arriba; completar costo en tabla piso para los SKU sin costo
cargado (hoy no se puede saber si son rentables). Perú es best-effort —
validar con Javier antes de tomar decisiones de pricing basadas solo en esos
números (ver nota en update_avboard.py / compute_productos).

---

## Actualización 2026-08-24 17:54 — Corte 12/08/2026

**Chile ventas:** CLP 414,135,939 YTD · Cumpl 4m: 126.1%
**Perú ventas:** USD 475,732 YTD · Cumpl 5m: 77.8%
**CxC Chile:** CLP 113,697,828 total · +90d: CLP 23,647,064
**IEC Chile:** 101.2% global

**Alertas CxC:**
- NIVALDO ANTONIO FLORES EGAÑA CLP 5,318,824 (597d)
- TRANSACCIONES AGRICOLAS SPA CLP 3,856,957 (193d)
- AGRICOLA LOS QUILLAYES SPA CLP 2,813,517 (367d)
- AGRIC LOS SAUSALES LTDA CLP 2,523,276 (395d)
- AGROINSUMOS KULLIN SPA CLP 1,936,809 (176d)
- LOS PARRONALES DE CAMARICO S A CLP 1,877,820 (387d)
- COMERCIAL COPELEC S.A. CLP 1,307,077 (135d)
- SOC AGRICOLA VIENTO NORTE LTDA CLP 961,996 (326d)
- AGRICOLA HIJUELA SAN JOSE DE PIRQUE SPA CLP 948,192 (408d)
- VICENTE ADAN LAGOS SALDANA CLP 742,655 (524d)
- MAGALY DEL CARMEN ORELLANA PINO CLP 518,087 (143d)
- PEDRO JUAN BUGUENO TELLO CLP 304,640 (668d)
- ROMERO Y RIQUELME SPA CLP 240,975 (493d)
- NEWEN BOTANICUM SPA CLP 150,289 (698d)
- GERALDINE MORILLO CLP 145,950 (698d)

**Módulo Productos (rentabilidad real por SKU):**
- 0 SKU(s) con margen NEGATIVO (destruyen margen) ·
  impacto estimado CLP 0
- 0 SKU(s) en zona de riesgo (margen 0-10%, subvaluados)
- Sin costo cargado en tabla piso: 137 SKU(s) Chile ·
  37 SKU(s) Perú (no se puede calcular margen real — completar piso)
- Bajo precio piso propuesto: 0 SKU(s) Chile ·
  0 SKU(s) Perú


**Decisión sugerida:** priorizar revisión de precio/costo en los SKU con margen
negativo listados arriba; completar costo en tabla piso para los SKU sin costo
cargado (hoy no se puede saber si son rentables). Perú es best-effort —
validar con Javier antes de tomar decisiones de pricing basadas solo en esos
números (ver nota en update_avboard.py / compute_productos).

---

## Actualización 2026-08-24 18:35 — Corte 12/08/2026

**Chile ventas:** CLP 414,135,939 YTD · Cumpl 4m: 126.1%
**Perú ventas:** USD 475,732 YTD · Cumpl 5m: 77.8%
**CxC Chile:** CLP 113,697,828 total · +90d: CLP 23,647,064
**IEC Chile:** 101.2% global

**Alertas CxC:**
- NIVALDO ANTONIO FLORES EGAÑA CLP 5,318,824 (597d)
- TRANSACCIONES AGRICOLAS SPA CLP 3,856,957 (193d)
- AGRICOLA LOS QUILLAYES SPA CLP 2,813,517 (367d)
- AGRIC LOS SAUSALES LTDA CLP 2,523,276 (395d)
- AGROINSUMOS KULLIN SPA CLP 1,936,809 (176d)
- LOS PARRONALES DE CAMARICO S A CLP 1,877,820 (387d)
- COMERCIAL COPELEC S.A. CLP 1,307,077 (135d)
- SOC AGRICOLA VIENTO NORTE LTDA CLP 961,996 (326d)
- AGRICOLA HIJUELA SAN JOSE DE PIRQUE SPA CLP 948,192 (408d)
- VICENTE ADAN LAGOS SALDANA CLP 742,655 (524d)
- MAGALY DEL CARMEN ORELLANA PINO CLP 518,087 (143d)
- PEDRO JUAN BUGUENO TELLO CLP 304,640 (668d)
- ROMERO Y RIQUELME SPA CLP 240,975 (493d)
- NEWEN BOTANICUM SPA CLP 150,289 (698d)
- GERALDINE MORILLO CLP 145,950 (698d)

**Módulo Productos (rentabilidad real por SKU):**
- 0 SKU(s) con margen NEGATIVO (destruyen margen) ·
  impacto estimado CLP 0
- 0 SKU(s) en zona de riesgo (margen 0-10%, subvaluados)
- Sin costo cargado en tabla piso: 137 SKU(s) Chile ·
  37 SKU(s) Perú (no se puede calcular margen real — completar piso)
- Bajo precio piso propuesto: 0 SKU(s) Chile ·
  0 SKU(s) Perú


**Decisión sugerida:** priorizar revisión de precio/costo en los SKU con margen
negativo listados arriba; completar costo en tabla piso para los SKU sin costo
cargado (hoy no se puede saber si son rentables). Perú es best-effort —
validar con Javier antes de tomar decisiones de pricing basadas solo en esos
números (ver nota en update_avboard.py / compute_productos).

---

## Actualización 2026-08-24 18:42 — Corte 12/08/2026

**Chile ventas:** CLP 414,135,939 YTD · Cumpl 4m: 126.1%
**Perú ventas:** USD 475,732 YTD · Cumpl 5m: 77.8%
**CxC Chile:** CLP 113,697,828 total · +90d: CLP 23,647,064
**IEC Chile:** 101.2% global

**Alertas CxC:**
- NIVALDO ANTONIO FLORES EGAÑA CLP 5,318,824 (597d)
- TRANSACCIONES AGRICOLAS SPA CLP 3,856,957 (193d)
- AGRICOLA LOS QUILLAYES SPA CLP 2,813,517 (367d)
- AGRIC LOS SAUSALES LTDA CLP 2,523,276 (395d)
- AGROINSUMOS KULLIN SPA CLP 1,936,809 (176d)
- LOS PARRONALES DE CAMARICO S A CLP 1,877,820 (387d)
- COMERCIAL COPELEC S.A. CLP 1,307,077 (135d)
- SOC AGRICOLA VIENTO NORTE LTDA CLP 961,996 (326d)
- AGRICOLA HIJUELA SAN JOSE DE PIRQUE SPA CLP 948,192 (408d)
- VICENTE ADAN LAGOS SALDANA CLP 742,655 (524d)
- MAGALY DEL CARMEN ORELLANA PINO CLP 518,087 (143d)
- PEDRO JUAN BUGUENO TELLO CLP 304,640 (668d)
- ROMERO Y RIQUELME SPA CLP 240,975 (493d)
- NEWEN BOTANICUM SPA CLP 150,289 (698d)
- GERALDINE MORILLO CLP 145,950 (698d)

**Módulo Productos (rentabilidad real por SKU):**
- 0 SKU(s) con margen NEGATIVO (destruyen margen) ·
  impacto estimado CLP 0
- 0 SKU(s) en zona de riesgo (margen 0-10%, subvaluados)
- Sin costo cargado en tabla piso: 137 SKU(s) Chile ·
  37 SKU(s) Perú (no se puede calcular margen real — completar piso)
- Bajo precio piso propuesto: 0 SKU(s) Chile ·
  0 SKU(s) Perú


**Decisión sugerida:** priorizar revisión de precio/costo en los SKU con margen
negativo listados arriba; completar costo en tabla piso para los SKU sin costo
cargado (hoy no se puede saber si son rentables). Perú es best-effort —
validar con Javier antes de tomar decisiones de pricing basadas solo en esos
números (ver nota en update_avboard.py / compute_productos).

---

## Actualización 2026-08-24 22:25 — Corte 12/08/2026

**Chile ventas:** CLP 414,135,939 YTD · Cumpl 4m: 126.1%
**Perú ventas:** USD 475,732 YTD · Cumpl 5m: 77.8%
**CxC Chile:** CLP 113,697,828 total · +90d: CLP 23,647,064
**IEC Chile:** 101.2% global

**Alertas CxC:**
- NIVALDO ANTONIO FLORES EGAÑA CLP 5,318,824 (597d)
- TRANSACCIONES AGRICOLAS SPA CLP 3,856,957 (193d)
- AGRICOLA LOS QUILLAYES SPA CLP 2,813,517 (367d)
- AGRIC LOS SAUSALES LTDA CLP 2,523,276 (395d)
- AGROINSUMOS KULLIN SPA CLP 1,936,809 (176d)
- LOS PARRONALES DE CAMARICO S A CLP 1,877,820 (387d)
- COMERCIAL COPELEC S.A. CLP 1,307,077 (135d)
- SOC AGRICOLA VIENTO NORTE LTDA CLP 961,996 (326d)
- AGRICOLA HIJUELA SAN JOSE DE PIRQUE SPA CLP 948,192 (408d)
- VICENTE ADAN LAGOS SALDANA CLP 742,655 (524d)
- MAGALY DEL CARMEN ORELLANA PINO CLP 518,087 (143d)
- PEDRO JUAN BUGUENO TELLO CLP 304,640 (668d)
- ROMERO Y RIQUELME SPA CLP 240,975 (493d)
- NEWEN BOTANICUM SPA CLP 150,289 (698d)
- GERALDINE MORILLO CLP 145,950 (698d)

**Módulo Productos (rentabilidad real por SKU):**
- 0 SKU(s) con margen NEGATIVO (destruyen margen) ·
  impacto estimado CLP 0
- 0 SKU(s) en zona de riesgo (margen 0-10%, subvaluados)
- Sin costo cargado en tabla piso: 137 SKU(s) Chile ·
  37 SKU(s) Perú (no se puede calcular margen real — completar piso)
- Bajo precio piso propuesto: 0 SKU(s) Chile ·
  0 SKU(s) Perú


**Decisión sugerida:** priorizar revisión de precio/costo en los SKU con margen
negativo listados arriba; completar costo en tabla piso para los SKU sin costo
cargado (hoy no se puede saber si son rentables). Perú es best-effort —
validar con Javier antes de tomar decisiones de pricing basadas solo en esos
números (ver nota en update_avboard.py / compute_productos).

---

## Actualización 2026-08-24 22:27 — Corte 12/08/2026

**Chile ventas:** CLP 414,135,939 YTD · Cumpl 4m: 126.1%
**Perú ventas:** USD 475,732 YTD · Cumpl 5m: 77.8%
**CxC Chile:** CLP 113,697,828 total · +90d: CLP 23,647,064
**IEC Chile:** 101.2% global

**Alertas CxC:**
- NIVALDO ANTONIO FLORES EGAÑA CLP 5,318,824 (597d)
- TRANSACCIONES AGRICOLAS SPA CLP 3,856,957 (193d)
- AGRICOLA LOS QUILLAYES SPA CLP 2,813,517 (367d)
- AGRIC LOS SAUSALES LTDA CLP 2,523,276 (395d)
- AGROINSUMOS KULLIN SPA CLP 1,936,809 (176d)
- LOS PARRONALES DE CAMARICO S A CLP 1,877,820 (387d)
- COMERCIAL COPELEC S.A. CLP 1,307,077 (135d)
- SOC AGRICOLA VIENTO NORTE LTDA CLP 961,996 (326d)
- AGRICOLA HIJUELA SAN JOSE DE PIRQUE SPA CLP 948,192 (408d)
- VICENTE ADAN LAGOS SALDANA CLP 742,655 (524d)
- MAGALY DEL CARMEN ORELLANA PINO CLP 518,087 (143d)
- PEDRO JUAN BUGUENO TELLO CLP 304,640 (668d)
- ROMERO Y RIQUELME SPA CLP 240,975 (493d)
- NEWEN BOTANICUM SPA CLP 150,289 (698d)
- GERALDINE MORILLO CLP 145,950 (698d)

**Módulo Productos (rentabilidad real por SKU):**
- 0 SKU(s) con margen NEGATIVO (destruyen margen) ·
  impacto estimado CLP 0
- 0 SKU(s) en zona de riesgo (margen 0-10%, subvaluados)
- Sin costo cargado en tabla piso: 137 SKU(s) Chile ·
  37 SKU(s) Perú (no se puede calcular margen real — completar piso)
- Bajo precio piso propuesto: 0 SKU(s) Chile ·
  0 SKU(s) Perú


**Decisión sugerida:** priorizar revisión de precio/costo en los SKU con margen
negativo listados arriba; completar costo en tabla piso para los SKU sin costo
cargado (hoy no se puede saber si son rentables). Perú es best-effort —
validar con Javier antes de tomar decisiones de pricing basadas solo en esos
números (ver nota en update_avboard.py / compute_productos).

---

## Actualización 2026-08-24 22:33 — Corte 12/08/2026

**Chile ventas:** CLP 414,135,939 YTD · Cumpl 4m: 126.1%
**Perú ventas:** USD 475,732 YTD · Cumpl 5m: 77.8%
**CxC Chile:** CLP 113,697,828 total · +90d: CLP 23,647,064
**IEC Chile:** 101.2% global

**Alertas CxC:**
- NIVALDO ANTONIO FLORES EGAÑA CLP 5,318,824 (597d)
- TRANSACCIONES AGRICOLAS SPA CLP 3,856,957 (193d)
- AGRICOLA LOS QUILLAYES SPA CLP 2,813,517 (367d)
- AGRIC LOS SAUSALES LTDA CLP 2,523,276 (395d)
- AGROINSUMOS KULLIN SPA CLP 1,936,809 (176d)
- LOS PARRONALES DE CAMARICO S A CLP 1,877,820 (387d)
- COMERCIAL COPELEC S.A. CLP 1,307,077 (135d)
- SOC AGRICOLA VIENTO NORTE LTDA CLP 961,996 (326d)
- AGRICOLA HIJUELA SAN JOSE DE PIRQUE SPA CLP 948,192 (408d)
- VICENTE ADAN LAGOS SALDANA CLP 742,655 (524d)
- MAGALY DEL CARMEN ORELLANA PINO CLP 518,087 (143d)
- PEDRO JUAN BUGUENO TELLO CLP 304,640 (668d)
- ROMERO Y RIQUELME SPA CLP 240,975 (493d)
- NEWEN BOTANICUM SPA CLP 150,289 (698d)
- GERALDINE MORILLO CLP 145,950 (698d)

**Módulo Productos (rentabilidad real por SKU):**
- 0 SKU(s) con margen NEGATIVO (destruyen margen) ·
  impacto estimado CLP 0
- 0 SKU(s) en zona de riesgo (margen 0-10%, subvaluados)
- Sin costo cargado en tabla piso: 137 SKU(s) Chile ·
  37 SKU(s) Perú (no se puede calcular margen real — completar piso)
- Bajo precio piso propuesto: 0 SKU(s) Chile ·
  0 SKU(s) Perú


**Decisión sugerida:** priorizar revisión de precio/costo en los SKU con margen
negativo listados arriba; completar costo en tabla piso para los SKU sin costo
cargado (hoy no se puede saber si son rentables). Perú es best-effort —
validar con Javier antes de tomar decisiones de pricing basadas solo en esos
números (ver nota en update_avboard.py / compute_productos).

---

## Actualización 2026-08-24 23:15 — Corte 12/08/2026

**Chile ventas:** CLP 414,135,939 YTD · Cumpl 4m: 126.1%
**Perú ventas:** USD 475,732 YTD · Cumpl 5m: 77.8%
**CxC Chile:** CLP 113,697,828 total · +90d: CLP 23,647,064
**IEC Chile:** 101.2% global

**Alertas CxC:**
- NIVALDO ANTONIO FLORES EGAÑA CLP 5,318,824 (597d)
- TRANSACCIONES AGRICOLAS SPA CLP 3,856,957 (193d)
- AGRICOLA LOS QUILLAYES SPA CLP 2,813,517 (367d)
- AGRIC LOS SAUSALES LTDA CLP 2,523,276 (395d)
- AGROINSUMOS KULLIN SPA CLP 1,936,809 (176d)
- LOS PARRONALES DE CAMARICO S A CLP 1,877,820 (387d)
- COMERCIAL COPELEC S.A. CLP 1,307,077 (135d)
- SOC AGRICOLA VIENTO NORTE LTDA CLP 961,996 (326d)
- AGRICOLA HIJUELA SAN JOSE DE PIRQUE SPA CLP 948,192 (408d)
- VICENTE ADAN LAGOS SALDANA CLP 742,655 (524d)
- MAGALY DEL CARMEN ORELLANA PINO CLP 518,087 (143d)
- PEDRO JUAN BUGUENO TELLO CLP 304,640 (668d)
- ROMERO Y RIQUELME SPA CLP 240,975 (493d)
- NEWEN BOTANICUM SPA CLP 150,289 (698d)
- GERALDINE MORILLO CLP 145,950 (698d)

**Módulo Productos (rentabilidad real por SKU):**
- 0 SKU(s) con margen NEGATIVO (destruyen margen) ·
  impacto estimado CLP 0
- 0 SKU(s) en zona de riesgo (margen 0-10%, subvaluados)
- Sin costo cargado en tabla piso: 137 SKU(s) Chile ·
  37 SKU(s) Perú (no se puede calcular margen real — completar piso)
- Bajo precio piso propuesto: 0 SKU(s) Chile ·
  0 SKU(s) Perú


**Decisión sugerida:** priorizar revisión de precio/costo en los SKU con margen
negativo listados arriba; completar costo en tabla piso para los SKU sin costo
cargado (hoy no se puede saber si son rentables). Perú es best-effort —
validar con Javier antes de tomar decisiones de pricing basadas solo en esos
números (ver nota en update_avboard.py / compute_productos).

---

## Actualización 2026-08-24 23:17 — Corte 12/08/2026

**Chile ventas:** CLP 414,135,939 YTD · Cumpl 4m: 126.1%
**Perú ventas:** USD 475,732 YTD · Cumpl 5m: 77.8%
**CxC Chile:** CLP 113,697,828 total · +90d: CLP 23,647,064
**IEC Chile:** 101.2% global

**Alertas CxC:**
- NIVALDO ANTONIO FLORES EGAÑA CLP 5,318,824 (597d)
- TRANSACCIONES AGRICOLAS SPA CLP 3,856,957 (193d)
- AGRICOLA LOS QUILLAYES SPA CLP 2,813,517 (367d)
- AGRIC LOS SAUSALES LTDA CLP 2,523,276 (395d)
- AGROINSUMOS KULLIN SPA CLP 1,936,809 (176d)
- LOS PARRONALES DE CAMARICO S A CLP 1,877,820 (387d)
- COMERCIAL COPELEC S.A. CLP 1,307,077 (135d)
- SOC AGRICOLA VIENTO NORTE LTDA CLP 961,996 (326d)
- AGRICOLA HIJUELA SAN JOSE DE PIRQUE SPA CLP 948,192 (408d)
- VICENTE ADAN LAGOS SALDANA CLP 742,655 (524d)
- MAGALY DEL CARMEN ORELLANA PINO CLP 518,087 (143d)
- PEDRO JUAN BUGUENO TELLO CLP 304,640 (668d)
- ROMERO Y RIQUELME SPA CLP 240,975 (493d)
- NEWEN BOTANICUM SPA CLP 150,289 (698d)
- GERALDINE MORILLO CLP 145,950 (698d)

**Módulo Productos (rentabilidad real por SKU):**
- 0 SKU(s) con margen NEGATIVO (destruyen margen) ·
  impacto estimado CLP 0
- 0 SKU(s) en zona de riesgo (margen 0-10%, subvaluados)
- Sin costo cargado en tabla piso: 137 SKU(s) Chile ·
  37 SKU(s) Perú (no se puede calcular margen real — completar piso)
- Bajo precio piso propuesto: 0 SKU(s) Chile ·
  0 SKU(s) Perú


**Decisión sugerida:** priorizar revisión de precio/costo en los SKU con margen
negativo listados arriba; completar costo en tabla piso para los SKU sin costo
cargado (hoy no se puede saber si son rentables). Perú es best-effort —
validar con Javier antes de tomar decisiones de pricing basadas solo en esos
números (ver nota en update_avboard.py / compute_productos).

---

## Actualización 2026-08-24 23:19 — Corte 12/08/2026

**Chile ventas:** CLP 414,135,939 YTD · Cumpl 4m: 126.1%
**Perú ventas:** USD 475,732 YTD · Cumpl 5m: 77.8%
**CxC Chile:** CLP 113,697,828 total · +90d: CLP 23,647,064
**IEC Chile:** 101.2% global

**Alertas CxC:**
- NIVALDO ANTONIO FLORES EGAÑA CLP 5,318,824 (597d)
- TRANSACCIONES AGRICOLAS SPA CLP 3,856,957 (193d)
- AGRICOLA LOS QUILLAYES SPA CLP 2,813,517 (367d)
- AGRIC LOS SAUSALES LTDA CLP 2,523,276 (395d)
- AGROINSUMOS KULLIN SPA CLP 1,936,809 (176d)
- LOS PARRONALES DE CAMARICO S A CLP 1,877,820 (387d)
- COMERCIAL COPELEC S.A. CLP 1,307,077 (135d)
- SOC AGRICOLA VIENTO NORTE LTDA CLP 961,996 (326d)
- AGRICOLA HIJUELA SAN JOSE DE PIRQUE SPA CLP 948,192 (408d)
- VICENTE ADAN LAGOS SALDANA CLP 742,655 (524d)
- MAGALY DEL CARMEN ORELLANA PINO CLP 518,087 (143d)
- PEDRO JUAN BUGUENO TELLO CLP 304,640 (668d)
- ROMERO Y RIQUELME SPA CLP 240,975 (493d)
- NEWEN BOTANICUM SPA CLP 150,289 (698d)
- GERALDINE MORILLO CLP 145,950 (698d)

**Módulo Productos (rentabilidad real por SKU):**
- 0 SKU(s) con margen NEGATIVO (destruyen margen) ·
  impacto estimado CLP 0
- 0 SKU(s) en zona de riesgo (margen 0-10%, subvaluados)
- Sin costo cargado en tabla piso: 137 SKU(s) Chile ·
  37 SKU(s) Perú (no se puede calcular margen real — completar piso)
- Bajo precio piso propuesto: 0 SKU(s) Chile ·
  0 SKU(s) Perú


**Decisión sugerida:** priorizar revisión de precio/costo en los SKU con margen
negativo listados arriba; completar costo en tabla piso para los SKU sin costo
cargado (hoy no se puede saber si son rentables). Perú es best-effort —
validar con Javier antes de tomar decisiones de pricing basadas solo en esos
números (ver nota en update_avboard.py / compute_productos).

---

## Actualización 2026-08-24 23:19 — Corte 12/08/2026

**Chile ventas:** CLP 414,135,939 YTD · Cumpl 4m: 126.1%
**Perú ventas:** USD 475,732 YTD · Cumpl 5m: 77.8%
**CxC Chile:** CLP 113,697,828 total · +90d: CLP 23,647,064
**IEC Chile:** 101.2% global

**Alertas CxC:**
- NIVALDO ANTONIO FLORES EGAÑA CLP 5,318,824 (597d)
- TRANSACCIONES AGRICOLAS SPA CLP 3,856,957 (193d)
- AGRICOLA LOS QUILLAYES SPA CLP 2,813,517 (367d)
- AGRIC LOS SAUSALES LTDA CLP 2,523,276 (395d)
- AGROINSUMOS KULLIN SPA CLP 1,936,809 (176d)
- LOS PARRONALES DE CAMARICO S A CLP 1,877,820 (387d)
- COMERCIAL COPELEC S.A. CLP 1,307,077 (135d)
- SOC AGRICOLA VIENTO NORTE LTDA CLP 961,996 (326d)
- AGRICOLA HIJUELA SAN JOSE DE PIRQUE SPA CLP 948,192 (408d)
- VICENTE ADAN LAGOS SALDANA CLP 742,655 (524d)
- MAGALY DEL CARMEN ORELLANA PINO CLP 518,087 (143d)
- PEDRO JUAN BUGUENO TELLO CLP 304,640 (668d)
- ROMERO Y RIQUELME SPA CLP 240,975 (493d)
- NEWEN BOTANICUM SPA CLP 150,289 (698d)
- GERALDINE MORILLO CLP 145,950 (698d)

**Módulo Productos (rentabilidad real por SKU):**
- 0 SKU(s) con margen NEGATIVO (destruyen margen) ·
  impacto estimado CLP 0
- 0 SKU(s) en zona de riesgo (margen 0-10%, subvaluados)
- Sin costo cargado en tabla piso: 137 SKU(s) Chile ·
  37 SKU(s) Perú (no se puede calcular margen real — completar piso)
- Bajo precio piso propuesto: 0 SKU(s) Chile ·
  0 SKU(s) Perú


**Decisión sugerida:** priorizar revisión de precio/costo en los SKU con margen
negativo listados arriba; completar costo en tabla piso para los SKU sin costo
cargado (hoy no se puede saber si son rentables). Perú es best-effort —
validar con Javier antes de tomar decisiones de pricing basadas solo en esos
números (ver nota en update_avboard.py / compute_productos).

---

## Actualización 2026-08-24 23:19 — Corte 12/08/2026

**Chile ventas:** CLP 414,135,939 YTD · Cumpl 4m: 126.1%
**Perú ventas:** USD 475,732 YTD · Cumpl 5m: 77.8%
**CxC Chile:** CLP 113,697,828 total · +90d: CLP 23,647,064
**IEC Chile:** 101.2% global

**Alertas CxC:**
- NIVALDO ANTONIO FLORES EGAÑA CLP 5,318,824 (597d)
- TRANSACCIONES AGRICOLAS SPA CLP 3,856,957 (193d)
- AGRICOLA LOS QUILLAYES SPA CLP 2,813,517 (367d)
- AGRIC LOS SAUSALES LTDA CLP 2,523,276 (395d)
- AGROINSUMOS KULLIN SPA CLP 1,936,809 (176d)
- LOS PARRONALES DE CAMARICO S A CLP 1,877,820 (387d)
- COMERCIAL COPELEC S.A. CLP 1,307,077 (135d)
- SOC AGRICOLA VIENTO NORTE LTDA CLP 961,996 (326d)
- AGRICOLA HIJUELA SAN JOSE DE PIRQUE SPA CLP 948,192 (408d)
- VICENTE ADAN LAGOS SALDANA CLP 742,655 (524d)
- MAGALY DEL CARMEN ORELLANA PINO CLP 518,087 (143d)
- PEDRO JUAN BUGUENO TELLO CLP 304,640 (668d)
- ROMERO Y RIQUELME SPA CLP 240,975 (493d)
- NEWEN BOTANICUM SPA CLP 150,289 (698d)
- GERALDINE MORILLO CLP 145,950 (698d)

**Módulo Productos (rentabilidad real por SKU):**
- 0 SKU(s) con margen NEGATIVO (destruyen margen) ·
  impacto estimado CLP 0
- 0 SKU(s) en zona de riesgo (margen 0-10%, subvaluados)
- Sin costo cargado en tabla piso: 137 SKU(s) Chile ·
  37 SKU(s) Perú (no se puede calcular margen real — completar piso)
- Bajo precio piso propuesto: 0 SKU(s) Chile ·
  0 SKU(s) Perú


**Decisión sugerida:** priorizar revisión de precio/costo en los SKU con margen
negativo listados arriba; completar costo en tabla piso para los SKU sin costo
cargado (hoy no se puede saber si son rentables). Perú es best-effort —
validar con Javier antes de tomar decisiones de pricing basadas solo en esos
números (ver nota en update_avboard.py / compute_productos).

---

## Actualización 2026-08-24 23:19 — Corte 12/08/2026

**Chile ventas:** CLP 414,135,939 YTD · Cumpl 4m: 126.1%
**Perú ventas:** USD 475,732 YTD · Cumpl 5m: 77.8%
**CxC Chile:** CLP 113,697,828 total · +90d: CLP 23,647,064
**IEC Chile:** 101.2% global

**Alertas CxC:**
- NIVALDO ANTONIO FLORES EGAÑA CLP 5,318,824 (597d)
- TRANSACCIONES AGRICOLAS SPA CLP 3,856,957 (193d)
- AGRICOLA LOS QUILLAYES SPA CLP 2,813,517 (367d)
- AGRIC LOS SAUSALES LTDA CLP 2,523,276 (395d)
- AGROINSUMOS KULLIN SPA CLP 1,936,809 (176d)
- LOS PARRONALES DE CAMARICO S A CLP 1,877,820 (387d)
- COMERCIAL COPELEC S.A. CLP 1,307,077 (135d)
- SOC AGRICOLA VIENTO NORTE LTDA CLP 961,996 (326d)
- AGRICOLA HIJUELA SAN JOSE DE PIRQUE SPA CLP 948,192 (408d)
- VICENTE ADAN LAGOS SALDANA CLP 742,655 (524d)
- MAGALY DEL CARMEN ORELLANA PINO CLP 518,087 (143d)
- PEDRO JUAN BUGUENO TELLO CLP 304,640 (668d)
- ROMERO Y RIQUELME SPA CLP 240,975 (493d)
- NEWEN BOTANICUM SPA CLP 150,289 (698d)
- GERALDINE MORILLO CLP 145,950 (698d)

**Módulo Productos (rentabilidad real por SKU):**
- 0 SKU(s) con margen NEGATIVO (destruyen margen) ·
  impacto estimado CLP 0
- 0 SKU(s) en zona de riesgo (margen 0-10%, subvaluados)
- Sin costo cargado en tabla piso: 137 SKU(s) Chile ·
  37 SKU(s) Perú (no se puede calcular margen real — completar piso)
- Bajo precio piso propuesto: 0 SKU(s) Chile ·
  0 SKU(s) Perú


**Decisión sugerida:** priorizar revisión de precio/costo en los SKU con margen
negativo listados arriba; completar costo en tabla piso para los SKU sin costo
cargado (hoy no se puede saber si son rentables). Perú es best-effort —
validar con Javier antes de tomar decisiones de pricing basadas solo en esos
números (ver nota en update_avboard.py / compute_productos).

---

## Actualización 2026-08-24 23:20 — Corte 12/08/2026

**Chile ventas:** CLP 414,135,939 YTD · Cumpl 4m: 126.1%
**Perú ventas:** USD 475,732 YTD · Cumpl 5m: 77.8%
**CxC Chile:** CLP 113,697,828 total · +90d: CLP 23,647,064
**IEC Chile:** 101.2% global

**Alertas CxC:**
- NIVALDO ANTONIO FLORES EGAÑA CLP 5,318,824 (597d)
- TRANSACCIONES AGRICOLAS SPA CLP 3,856,957 (193d)
- AGRICOLA LOS QUILLAYES SPA CLP 2,813,517 (367d)
- AGRIC LOS SAUSALES LTDA CLP 2,523,276 (395d)
- AGROINSUMOS KULLIN SPA CLP 1,936,809 (176d)
- LOS PARRONALES DE CAMARICO S A CLP 1,877,820 (387d)
- COMERCIAL COPELEC S.A. CLP 1,307,077 (135d)
- SOC AGRICOLA VIENTO NORTE LTDA CLP 961,996 (326d)
- AGRICOLA HIJUELA SAN JOSE DE PIRQUE SPA CLP 948,192 (408d)
- VICENTE ADAN LAGOS SALDANA CLP 742,655 (524d)
- MAGALY DEL CARMEN ORELLANA PINO CLP 518,087 (143d)
- PEDRO JUAN BUGUENO TELLO CLP 304,640 (668d)
- ROMERO Y RIQUELME SPA CLP 240,975 (493d)
- NEWEN BOTANICUM SPA CLP 150,289 (698d)
- GERALDINE MORILLO CLP 145,950 (698d)

**Módulo Productos (rentabilidad real por SKU):**
- 0 SKU(s) con margen NEGATIVO (destruyen margen) ·
  impacto estimado CLP 0
- 0 SKU(s) en zona de riesgo (margen 0-10%, subvaluados)
- Sin costo cargado en tabla piso: 137 SKU(s) Chile ·
  37 SKU(s) Perú (no se puede calcular margen real — completar piso)
- Bajo precio piso propuesto: 0 SKU(s) Chile ·
  0 SKU(s) Perú


**Decisión sugerida:** priorizar revisión de precio/costo en los SKU con margen
negativo listados arriba; completar costo en tabla piso para los SKU sin costo
cargado (hoy no se puede saber si son rentables). Perú es best-effort —
validar con Javier antes de tomar decisiones de pricing basadas solo en esos
números (ver nota en update_avboard.py / compute_productos).

---

## Actualización 2026-08-24 23:20 — Corte 12/08/2026

**Chile ventas:** CLP 414,135,939 YTD · Cumpl 4m: 126.1%
**Perú ventas:** USD 475,732 YTD · Cumpl 5m: 77.8%
**CxC Chile:** CLP 113,697,828 total · +90d: CLP 23,647,064
**IEC Chile:** 101.2% global

**Alertas CxC:**
- NIVALDO ANTONIO FLORES EGAÑA CLP 5,318,824 (597d)
- TRANSACCIONES AGRICOLAS SPA CLP 3,856,957 (193d)
- AGRICOLA LOS QUILLAYES SPA CLP 2,813,517 (367d)
- AGRIC LOS SAUSALES LTDA CLP 2,523,276 (395d)
- AGROINSUMOS KULLIN SPA CLP 1,936,809 (176d)
- LOS PARRONALES DE CAMARICO S A CLP 1,877,820 (387d)
- COMERCIAL COPELEC S.A. CLP 1,307,077 (135d)
- SOC AGRICOLA VIENTO NORTE LTDA CLP 961,996 (326d)
- AGRICOLA HIJUELA SAN JOSE DE PIRQUE SPA CLP 948,192 (408d)
- VICENTE ADAN LAGOS SALDANA CLP 742,655 (524d)
- MAGALY DEL CARMEN ORELLANA PINO CLP 518,087 (143d)
- PEDRO JUAN BUGUENO TELLO CLP 304,640 (668d)
- ROMERO Y RIQUELME SPA CLP 240,975 (493d)
- NEWEN BOTANICUM SPA CLP 150,289 (698d)
- GERALDINE MORILLO CLP 145,950 (698d)

**Módulo Productos (rentabilidad real por SKU):**
- 0 SKU(s) con margen NEGATIVO (destruyen margen) ·
  impacto estimado CLP 0
- 0 SKU(s) en zona de riesgo (margen 0-10%, subvaluados)
- Sin costo cargado en tabla piso: 137 SKU(s) Chile ·
  37 SKU(s) Perú (no se puede calcular margen real — completar piso)
- Bajo precio piso propuesto: 0 SKU(s) Chile ·
  0 SKU(s) Perú


**Decisión sugerida:** priorizar revisión de precio/costo en los SKU con margen
negativo listados arriba; completar costo en tabla piso para los SKU sin costo
cargado (hoy no se puede saber si son rentables). Perú es best-effort —
validar con Javier antes de tomar decisiones de pricing basadas solo en esos
números (ver nota en update_avboard.py / compute_productos).

---

## Actualización 2026-08-24 23:20 — Corte 12/08/2026

**Chile ventas:** CLP 414,135,939 YTD · Cumpl 4m: 126.1%
**Perú ventas:** USD 475,732 YTD · Cumpl 5m: 77.8%
**CxC Chile:** CLP 113,697,828 total · +90d: CLP 23,647,064
**IEC Chile:** 101.2% global

**Alertas CxC:**
- NIVALDO ANTONIO FLORES EGAÑA CLP 5,318,824 (597d)
- TRANSACCIONES AGRICOLAS SPA CLP 3,856,957 (193d)
- AGRICOLA LOS QUILLAYES SPA CLP 2,813,517 (367d)
- AGRIC LOS SAUSALES LTDA CLP 2,523,276 (395d)
- AGROINSUMOS KULLIN SPA CLP 1,936,809 (176d)
- LOS PARRONALES DE CAMARICO S A CLP 1,877,820 (387d)
- COMERCIAL COPELEC S.A. CLP 1,307,077 (135d)
- SOC AGRICOLA VIENTO NORTE LTDA CLP 961,996 (326d)
- AGRICOLA HIJUELA SAN JOSE DE PIRQUE SPA CLP 948,192 (408d)
- VICENTE ADAN LAGOS SALDANA CLP 742,655 (524d)
- MAGALY DEL CARMEN ORELLANA PINO CLP 518,087 (143d)
- PEDRO JUAN BUGUENO TELLO CLP 304,640 (668d)
- ROMERO Y RIQUELME SPA CLP 240,975 (493d)
- NEWEN BOTANICUM SPA CLP 150,289 (698d)
- GERALDINE MORILLO CLP 145,950 (698d)

**Módulo Productos (rentabilidad real por SKU):**
- 0 SKU(s) con margen NEGATIVO (destruyen margen) ·
  impacto estimado CLP 0
- 0 SKU(s) en zona de riesgo (margen 0-10%, subvaluados)
- Sin costo cargado en tabla piso: 137 SKU(s) Chile ·
  37 SKU(s) Perú (no se puede calcular margen real — completar piso)
- Bajo precio piso propuesto: 0 SKU(s) Chile ·
  0 SKU(s) Perú


**Decisión sugerida:** priorizar revisión de precio/costo en los SKU con margen
negativo listados arriba; completar costo en tabla piso para los SKU sin costo
cargado (hoy no se puede saber si son rentables). Perú es best-effort —
validar con Javier antes de tomar decisiones de pricing basadas solo en esos
números (ver nota en update_avboard.py / compute_productos).

---

## Actualización 2026-08-24 23:20 — Corte 12/08/2026

**Chile ventas:** CLP 414,135,939 YTD · Cumpl 4m: 126.1%
**Perú ventas:** USD 475,732 YTD · Cumpl 5m: 77.8%
**CxC Chile:** CLP 113,697,828 total · +90d: CLP 23,647,064
**IEC Chile:** 101.2% global

**Alertas CxC:**
- NIVALDO ANTONIO FLORES EGAÑA CLP 5,318,824 (597d)
- TRANSACCIONES AGRICOLAS SPA CLP 3,856,957 (193d)
- AGRICOLA LOS QUILLAYES SPA CLP 2,813,517 (367d)
- AGRIC LOS SAUSALES LTDA CLP 2,523,276 (395d)
- AGROINSUMOS KULLIN SPA CLP 1,936,809 (176d)
- LOS PARRONALES DE CAMARICO S A CLP 1,877,820 (387d)
- COMERCIAL COPELEC S.A. CLP 1,307,077 (135d)
- SOC AGRICOLA VIENTO NORTE LTDA CLP 961,996 (326d)
- AGRICOLA HIJUELA SAN JOSE DE PIRQUE SPA CLP 948,192 (408d)
- VICENTE ADAN LAGOS SALDANA CLP 742,655 (524d)
- MAGALY DEL CARMEN ORELLANA PINO CLP 518,087 (143d)
- PEDRO JUAN BUGUENO TELLO CLP 304,640 (668d)
- ROMERO Y RIQUELME SPA CLP 240,975 (493d)
- NEWEN BOTANICUM SPA CLP 150,289 (698d)
- GERALDINE MORILLO CLP 145,950 (698d)

**Módulo Productos (rentabilidad real por SKU):**
- 0 SKU(s) con margen NEGATIVO (destruyen margen) ·
  impacto estimado CLP 0
- 0 SKU(s) en zona de riesgo (margen 0-10%, subvaluados)
- Sin costo cargado en tabla piso: 137 SKU(s) Chile ·
  37 SKU(s) Perú (no se puede calcular margen real — completar piso)
- Bajo precio piso propuesto: 0 SKU(s) Chile ·
  0 SKU(s) Perú


**Decisión sugerida:** priorizar revisión de precio/costo en los SKU con margen
negativo listados arriba; completar costo en tabla piso para los SKU sin costo
cargado (hoy no se puede saber si son rentables). Perú es best-effort —
validar con Javier antes de tomar decisiones de pricing basadas solo en esos
números (ver nota en update_avboard.py / compute_productos).

---

## Actualización 2026-08-24 23:25 — Corte 12/08/2026

**Chile ventas:** CLP 414,135,939 YTD · Cumpl 4m: 126.1%
**Perú ventas:** USD 475,732 YTD · Cumpl 5m: 77.8%
**CxC Chile:** CLP 113,697,828 total · +90d: CLP 23,647,064
**IEC Chile:** 101.2% global

**Alertas CxC:**
- NIVALDO ANTONIO FLORES EGAÑA CLP 5,318,824 (597d)
- TRANSACCIONES AGRICOLAS SPA CLP 3,856,957 (193d)
- AGRICOLA LOS QUILLAYES SPA CLP 2,813,517 (367d)
- AGRIC LOS SAUSALES LTDA CLP 2,523,276 (395d)
- AGROINSUMOS KULLIN SPA CLP 1,936,809 (176d)
- LOS PARRONALES DE CAMARICO S A CLP 1,877,820 (387d)
- COMERCIAL COPELEC S.A. CLP 1,307,077 (135d)
- SOC AGRICOLA VIENTO NORTE LTDA CLP 961,996 (326d)
- AGRICOLA HIJUELA SAN JOSE DE PIRQUE SPA CLP 948,192 (408d)
- VICENTE ADAN LAGOS SALDANA CLP 742,655 (524d)
- MAGALY DEL CARMEN ORELLANA PINO CLP 518,087 (143d)
- PEDRO JUAN BUGUENO TELLO CLP 304,640 (668d)
- ROMERO Y RIQUELME SPA CLP 240,975 (493d)
- NEWEN BOTANICUM SPA CLP 150,289 (698d)
- GERALDINE MORILLO CLP 145,950 (698d)

**Módulo Productos (rentabilidad real por SKU):**
- 0 SKU(s) con margen NEGATIVO (destruyen margen) ·
  impacto estimado CLP 0
- 0 SKU(s) en zona de riesgo (margen 0-10%, subvaluados)
- Sin costo cargado en tabla piso: 137 SKU(s) Chile ·
  37 SKU(s) Perú (no se puede calcular margen real — completar piso)
- Bajo precio piso propuesto: 0 SKU(s) Chile ·
  0 SKU(s) Perú


**Decisión sugerida:** priorizar revisión de precio/costo en los SKU con margen
negativo listados arriba; completar costo en tabla piso para los SKU sin costo
cargado (hoy no se puede saber si son rentables). Perú es best-effort —
validar con Javier antes de tomar decisiones de pricing basadas solo en esos
números (ver nota en update_avboard.py / compute_productos).

---

## Actualización 2026-08-24 23:29 — Corte 12/08/2026

**Chile ventas:** CLP 414,135,939 YTD · Cumpl 4m: 126.1%
**Perú ventas:** USD 475,732 YTD · Cumpl 5m: 77.8%
**CxC Chile:** CLP 113,697,828 total · +90d: CLP 23,647,064
**IEC Chile:** 101.2% global

**Alertas CxC:**
- NIVALDO ANTONIO FLORES EGAÑA CLP 5,318,824 (597d)
- TRANSACCIONES AGRICOLAS SPA CLP 3,856,957 (193d)
- AGRICOLA LOS QUILLAYES SPA CLP 2,813,517 (367d)
- AGRIC LOS SAUSALES LTDA CLP 2,523,276 (395d)
- AGROINSUMOS KULLIN SPA CLP 1,936,809 (176d)
- LOS PARRONALES DE CAMARICO S A CLP 1,877,820 (387d)
- COMERCIAL COPELEC S.A. CLP 1,307,077 (135d)
- SOC AGRICOLA VIENTO NORTE LTDA CLP 961,996 (326d)
- AGRICOLA HIJUELA SAN JOSE DE PIRQUE SPA CLP 948,192 (408d)
- VICENTE ADAN LAGOS SALDANA CLP 742,655 (524d)
- MAGALY DEL CARMEN ORELLANA PINO CLP 518,087 (143d)
- PEDRO JUAN BUGUENO TELLO CLP 304,640 (668d)
- ROMERO Y RIQUELME SPA CLP 240,975 (493d)
- NEWEN BOTANICUM SPA CLP 150,289 (698d)
- GERALDINE MORILLO CLP 145,950 (698d)

**Módulo Productos (rentabilidad real por SKU):**
- 0 SKU(s) con margen NEGATIVO (destruyen margen) ·
  impacto estimado CLP 0
- 0 SKU(s) en zona de riesgo (margen 0-10%, subvaluados)
- Sin costo cargado en tabla piso: 137 SKU(s) Chile ·
  37 SKU(s) Perú (no se puede calcular margen real — completar piso)
- Bajo precio piso propuesto: 0 SKU(s) Chile ·
  0 SKU(s) Perú


**Decisión sugerida:** priorizar revisión de precio/costo en los SKU con margen
negativo listados arriba; completar costo en tabla piso para los SKU sin costo
cargado (hoy no se puede saber si son rentables). Perú es best-effort —
validar con Javier antes de tomar decisiones de pricing basadas solo en esos
números (ver nota en update_avboard.py / compute_productos).

---

## Actualización 2026-08-24 23:30 — Corte 12/08/2026

**Chile ventas:** CLP 414,135,939 YTD · Cumpl 4m: 126.1%
**Perú ventas:** USD 475,732 YTD · Cumpl 5m: 77.8%
**CxC Chile:** CLP 113,697,828 total · +90d: CLP 23,647,064
**IEC Chile:** 101.2% global

**Alertas CxC:**
- NIVALDO ANTONIO FLORES EGAÑA CLP 5,318,824 (597d)
- TRANSACCIONES AGRICOLAS SPA CLP 3,856,957 (193d)
- AGRICOLA LOS QUILLAYES SPA CLP 2,813,517 (367d)
- AGRIC LOS SAUSALES LTDA CLP 2,523,276 (395d)
- AGROINSUMOS KULLIN SPA CLP 1,936,809 (176d)
- LOS PARRONALES DE CAMARICO S A CLP 1,877,820 (387d)
- COMERCIAL COPELEC S.A. CLP 1,307,077 (135d)
- SOC AGRICOLA VIENTO NORTE LTDA CLP 961,996 (326d)
- AGRICOLA HIJUELA SAN JOSE DE PIRQUE SPA CLP 948,192 (408d)
- VICENTE ADAN LAGOS SALDANA CLP 742,655 (524d)
- MAGALY DEL CARMEN ORELLANA PINO CLP 518,087 (143d)
- PEDRO JUAN BUGUENO TELLO CLP 304,640 (668d)
- ROMERO Y RIQUELME SPA CLP 240,975 (493d)
- NEWEN BOTANICUM SPA CLP 150,289 (698d)
- GERALDINE MORILLO CLP 145,950 (698d)

**Módulo Productos (rentabilidad real por SKU):**
- 0 SKU(s) con margen NEGATIVO (destruyen margen) ·
  impacto estimado CLP 0
- 0 SKU(s) en zona de riesgo (margen 0-10%, subvaluados)
- Sin costo cargado en tabla piso: 137 SKU(s) Chile ·
  37 SKU(s) Perú (no se puede calcular margen real — completar piso)
- Bajo precio piso propuesto: 0 SKU(s) Chile ·
  0 SKU(s) Perú


**Decisión sugerida:** priorizar revisión de precio/costo en los SKU con margen
negativo listados arriba; completar costo en tabla piso para los SKU sin costo
cargado (hoy no se puede saber si son rentables). Perú es best-effort —
validar con Javier antes de tomar decisiones de pricing basadas solo en esos
números (ver nota en update_avboard.py / compute_productos).

---

## Actualización 2026-08-24 23:33 — Corte 12/08/2026

**Chile ventas:** CLP 414,135,939 YTD · Cumpl 4m: 126.1%
**Perú ventas:** USD 475,732 YTD · Cumpl 5m: 77.8%
**CxC Chile:** CLP 113,697,828 total · +90d: CLP 23,647,064
**IEC Chile:** 101.2% global

**Alertas CxC:**
- NIVALDO ANTONIO FLORES EGAÑA CLP 5,318,824 (597d)
- TRANSACCIONES AGRICOLAS SPA CLP 3,856,957 (193d)
- AGRICOLA LOS QUILLAYES SPA CLP 2,813,517 (367d)
- AGRIC LOS SAUSALES LTDA CLP 2,523,276 (395d)
- AGROINSUMOS KULLIN SPA CLP 1,936,809 (176d)
- LOS PARRONALES DE CAMARICO S A CLP 1,877,820 (387d)
- COMERCIAL COPELEC S.A. CLP 1,307,077 (135d)
- SOC AGRICOLA VIENTO NORTE LTDA CLP 961,996 (326d)
- AGRICOLA HIJUELA SAN JOSE DE PIRQUE SPA CLP 948,192 (408d)
- VICENTE ADAN LAGOS SALDANA CLP 742,655 (524d)
- MAGALY DEL CARMEN ORELLANA PINO CLP 518,087 (143d)
- PEDRO JUAN BUGUENO TELLO CLP 304,640 (668d)
- ROMERO Y RIQUELME SPA CLP 240,975 (493d)
- NEWEN BOTANICUM SPA CLP 150,289 (698d)
- GERALDINE MORILLO CLP 145,950 (698d)

**Módulo Productos (rentabilidad real por SKU):**
- 0 SKU(s) con margen NEGATIVO (destruyen margen) ·
  impacto estimado CLP 0
- 0 SKU(s) en zona de riesgo (margen 0-10%, subvaluados)
- Sin costo cargado en tabla piso: 137 SKU(s) Chile ·
  37 SKU(s) Perú (no se puede calcular margen real — completar piso)
- Bajo precio piso propuesto: 0 SKU(s) Chile ·
  0 SKU(s) Perú


**Decisión sugerida:** priorizar revisión de precio/costo en los SKU con margen
negativo listados arriba; completar costo en tabla piso para los SKU sin costo
cargado (hoy no se puede saber si son rentables). Perú es best-effort —
validar con Javier antes de tomar decisiones de pricing basadas solo en esos
números (ver nota en update_avboard.py / compute_productos).

---

## Actualización 2026-08-24 23:33 — Corte 12/08/2026

**Chile ventas:** CLP 414,135,939 YTD · Cumpl 4m: 126.1%
**Perú ventas:** USD 475,732 YTD · Cumpl 5m: 77.8%
**CxC Chile:** CLP 113,697,828 total · +90d: CLP 23,647,064
**IEC Chile:** 101.2% global

**Alertas CxC:**
- NIVALDO ANTONIO FLORES EGAÑA CLP 5,318,824 (597d)
- TRANSACCIONES AGRICOLAS SPA CLP 3,856,957 (193d)
- AGRICOLA LOS QUILLAYES SPA CLP 2,813,517 (367d)
- AGRIC LOS SAUSALES LTDA CLP 2,523,276 (395d)
- AGROINSUMOS KULLIN SPA CLP 1,936,809 (176d)
- LOS PARRONALES DE CAMARICO S A CLP 1,877,820 (387d)
- COMERCIAL COPELEC S.A. CLP 1,307,077 (135d)
- SOC AGRICOLA VIENTO NORTE LTDA CLP 961,996 (326d)
- AGRICOLA HIJUELA SAN JOSE DE PIRQUE SPA CLP 948,192 (408d)
- VICENTE ADAN LAGOS SALDANA CLP 742,655 (524d)
- MAGALY DEL CARMEN ORELLANA PINO CLP 518,087 (143d)
- PEDRO JUAN BUGUENO TELLO CLP 304,640 (668d)
- ROMERO Y RIQUELME SPA CLP 240,975 (493d)
- NEWEN BOTANICUM SPA CLP 150,289 (698d)
- GERALDINE MORILLO CLP 145,950 (698d)

**Módulo Productos (rentabilidad real por SKU):**
- 0 SKU(s) con margen NEGATIVO (destruyen margen) ·
  impacto estimado CLP 0
- 0 SKU(s) en zona de riesgo (margen 0-10%, subvaluados)
- Sin costo cargado en tabla piso: 137 SKU(s) Chile ·
  37 SKU(s) Perú (no se puede calcular margen real — completar piso)
- Bajo precio piso propuesto: 0 SKU(s) Chile ·
  0 SKU(s) Perú


**Decisión sugerida:** priorizar revisión de precio/costo en los SKU con margen
negativo listados arriba; completar costo en tabla piso para los SKU sin costo
cargado (hoy no se puede saber si son rentables). Perú es best-effort —
validar con Javier antes de tomar decisiones de pricing basadas solo en esos
números (ver nota en update_avboard.py / compute_productos).

---

## Actualización 2026-08-24 23:33 — Corte 12/08/2026

**Chile ventas:** CLP 414,135,939 YTD · Cumpl 4m: 126.1%
**Perú ventas:** USD 475,732 YTD · Cumpl 5m: 77.8%
**CxC Chile:** CLP 113,697,828 total · +90d: CLP 23,647,064
**IEC Chile:** 101.2% global

**Alertas CxC:**
- NIVALDO ANTONIO FLORES EGAÑA CLP 5,318,824 (597d)
- TRANSACCIONES AGRICOLAS SPA CLP 3,856,957 (193d)
- AGRICOLA LOS QUILLAYES SPA CLP 2,813,517 (367d)
- AGRIC LOS SAUSALES LTDA CLP 2,523,276 (395d)
- AGROINSUMOS KULLIN SPA CLP 1,936,809 (176d)
- LOS PARRONALES DE CAMARICO S A CLP 1,877,820 (387d)
- COMERCIAL COPELEC S.A. CLP 1,307,077 (135d)
- SOC AGRICOLA VIENTO NORTE LTDA CLP 961,996 (326d)
- AGRICOLA HIJUELA SAN JOSE DE PIRQUE SPA CLP 948,192 (408d)
- VICENTE ADAN LAGOS SALDANA CLP 742,655 (524d)
- MAGALY DEL CARMEN ORELLANA PINO CLP 518,087 (143d)
- PEDRO JUAN BUGUENO TELLO CLP 304,640 (668d)
- ROMERO Y RIQUELME SPA CLP 240,975 (493d)
- NEWEN BOTANICUM SPA CLP 150,289 (698d)
- GERALDINE MORILLO CLP 145,950 (698d)

**Módulo Productos (rentabilidad real por SKU):**
- 0 SKU(s) con margen NEGATIVO (destruyen margen) ·
  impacto estimado CLP 0
- 0 SKU(s) en zona de riesgo (margen 0-10%, subvaluados)
- Sin costo cargado en tabla piso: 137 SKU(s) Chile ·
  37 SKU(s) Perú (no se puede calcular margen real — completar piso)
- Bajo precio piso propuesto: 0 SKU(s) Chile ·
  0 SKU(s) Perú


**Decisión sugerida:** priorizar revisión de precio/costo en los SKU con margen
negativo listados arriba; completar costo en tabla piso para los SKU sin costo
cargado (hoy no se puede saber si son rentables). Perú es best-effort —
validar con Javier antes de tomar decisiones de pricing basadas solo en esos
números (ver nota en update_avboard.py / compute_productos).

---

## Actualización 2026-08-24 23:33 — Corte 12/08/2026

**Chile ventas:** CLP 414,135,939 YTD · Cumpl 4m: 126.1%
**Perú ventas:** USD 475,732 YTD · Cumpl 5m: 77.8%
**CxC Chile:** CLP 113,697,828 total · +90d: CLP 23,647,064
**IEC Chile:** 101.2% global

**Alertas CxC:**
- NIVALDO ANTONIO FLORES EGAÑA CLP 5,318,824 (597d)
- TRANSACCIONES AGRICOLAS SPA CLP 3,856,957 (193d)
- AGRICOLA LOS QUILLAYES SPA CLP 2,813,517 (367d)
- AGRIC LOS SAUSALES LTDA CLP 2,523,276 (395d)
- AGROINSUMOS KULLIN SPA CLP 1,936,809 (176d)
- LOS PARRONALES DE CAMARICO S A CLP 1,877,820 (387d)
- COMERCIAL COPELEC S.A. CLP 1,307,077 (135d)
- SOC AGRICOLA VIENTO NORTE LTDA CLP 961,996 (326d)
- AGRICOLA HIJUELA SAN JOSE DE PIRQUE SPA CLP 948,192 (408d)
- VICENTE ADAN LAGOS SALDANA CLP 742,655 (524d)
- MAGALY DEL CARMEN ORELLANA PINO CLP 518,087 (143d)
- PEDRO JUAN BUGUENO TELLO CLP 304,640 (668d)
- ROMERO Y RIQUELME SPA CLP 240,975 (493d)
- NEWEN BOTANICUM SPA CLP 150,289 (698d)
- GERALDINE MORILLO CLP 145,950 (698d)

**Módulo Productos (rentabilidad real por SKU):**
- 0 SKU(s) con margen NEGATIVO (destruyen margen) ·
  impacto estimado CLP 0
- 0 SKU(s) en zona de riesgo (margen 0-10%, subvaluados)
- Sin costo cargado en tabla piso: 137 SKU(s) Chile ·
  37 SKU(s) Perú (no se puede calcular margen real — completar piso)
- Bajo precio piso propuesto: 0 SKU(s) Chile ·
  0 SKU(s) Perú


**Decisión sugerida:** priorizar revisión de precio/costo en los SKU con margen
negativo listados arriba; completar costo en tabla piso para los SKU sin costo
cargado (hoy no se puede saber si son rentables). Perú es best-effort —
validar con Javier antes de tomar decisiones de pricing basadas solo en esos
números (ver nota en update_avboard.py / compute_productos).

---

## Actualización 2026-08-24 23:34 — Corte 12/08/2026

**Chile ventas:** CLP 414,135,939 YTD · Cumpl 4m: 126.1%
**Perú ventas:** USD 475,732 YTD · Cumpl 5m: 77.8%
**CxC Chile:** CLP 113,697,828 total · +90d: CLP 23,647,064
**IEC Chile:** 101.2% global

**Alertas CxC:**
- NIVALDO ANTONIO FLORES EGAÑA CLP 5,318,824 (597d)
- TRANSACCIONES AGRICOLAS SPA CLP 3,856,957 (193d)
- AGRICOLA LOS QUILLAYES SPA CLP 2,813,517 (367d)
- AGRIC LOS SAUSALES LTDA CLP 2,523,276 (395d)
- AGROINSUMOS KULLIN SPA CLP 1,936,809 (176d)
- LOS PARRONALES DE CAMARICO S A CLP 1,877,820 (387d)
- COMERCIAL COPELEC S.A. CLP 1,307,077 (135d)
- SOC AGRICOLA VIENTO NORTE LTDA CLP 961,996 (326d)
- AGRICOLA HIJUELA SAN JOSE DE PIRQUE SPA CLP 948,192 (408d)
- VICENTE ADAN LAGOS SALDANA CLP 742,655 (524d)
- MAGALY DEL CARMEN ORELLANA PINO CLP 518,087 (143d)
- PEDRO JUAN BUGUENO TELLO CLP 304,640 (668d)
- ROMERO Y RIQUELME SPA CLP 240,975 (493d)
- NEWEN BOTANICUM SPA CLP 150,289 (698d)
- GERALDINE MORILLO CLP 145,950 (698d)

**Módulo Productos (rentabilidad real por SKU):**
- 0 SKU(s) con margen NEGATIVO (destruyen margen) ·
  impacto estimado CLP 0
- 0 SKU(s) en zona de riesgo (margen 0-10%, subvaluados)
- Sin costo cargado en tabla piso: 137 SKU(s) Chile ·
  37 SKU(s) Perú (no se puede calcular margen real — completar piso)
- Bajo precio piso propuesto: 0 SKU(s) Chile ·
  0 SKU(s) Perú


**Decisión sugerida:** priorizar revisión de precio/costo en los SKU con margen
negativo listados arriba; completar costo en tabla piso para los SKU sin costo
cargado (hoy no se puede saber si son rentables). Perú es best-effort —
validar con Javier antes de tomar decisiones de pricing basadas solo en esos
números (ver nota en update_avboard.py / compute_productos).

---

## Actualización 2026-08-24 23:34 — Corte 12/08/2026

**Chile ventas:** CLP 414,135,939 YTD · Cumpl 4m: 126.1%
**Perú ventas:** USD 475,732 YTD · Cumpl 5m: 77.8%
**CxC Chile:** CLP 113,697,828 total · +90d: CLP 23,647,064
**IEC Chile:** 101.2% global

**Alertas CxC:**
- NIVALDO ANTONIO FLORES EGAÑA CLP 5,318,824 (597d)
- TRANSACCIONES AGRICOLAS SPA CLP 3,856,957 (193d)
- AGRICOLA LOS QUILLAYES SPA CLP 2,813,517 (367d)
- AGRIC LOS SAUSALES LTDA CLP 2,523,276 (395d)
- AGROINSUMOS KULLIN SPA CLP 1,936,809 (176d)
- LOS PARRONALES DE CAMARICO S A CLP 1,877,820 (387d)
- COMERCIAL COPELEC S.A. CLP 1,307,077 (135d)
- SOC AGRICOLA VIENTO NORTE LTDA CLP 961,996 (326d)
- AGRICOLA HIJUELA SAN JOSE DE PIRQUE SPA CLP 948,192 (408d)
- VICENTE ADAN LAGOS SALDANA CLP 742,655 (524d)
- MAGALY DEL CARMEN ORELLANA PINO CLP 518,087 (143d)
- PEDRO JUAN BUGUENO TELLO CLP 304,640 (668d)
- ROMERO Y RIQUELME SPA CLP 240,975 (493d)
- NEWEN BOTANICUM SPA CLP 150,289 (698d)
- GERALDINE MORILLO CLP 145,950 (698d)

**Módulo Productos (rentabilidad real por SKU):**
- 0 SKU(s) con margen NEGATIVO (destruyen margen) ·
  impacto estimado CLP 0
- 0 SKU(s) en zona de riesgo (margen 0-10%, subvaluados)
- Sin costo cargado en tabla piso: 137 SKU(s) Chile ·
  37 SKU(s) Perú (no se puede calcular margen real — completar piso)
- Bajo precio piso propuesto: 0 SKU(s) Chile ·
  0 SKU(s) Perú


**Decisión sugerida:** priorizar revisión de precio/costo en los SKU con margen
negativo listados arriba; completar costo en tabla piso para los SKU sin costo
cargado (hoy no se puede saber si son rentables). Perú es best-effort —
validar con Javier antes de tomar decisiones de pricing basadas solo en esos
números (ver nota en update_avboard.py / compute_productos).

---

## Actualización 2026-08-25 00:10 — Corte 12/08/2026

**Chile ventas:** CLP 414,135,939 YTD · Cumpl 4m: 126.1%
**Perú ventas:** USD 475,732 YTD · Cumpl 5m: 77.8%
**CxC Chile:** CLP 113,697,828 total · +90d: CLP 23,647,064
**IEC Chile:** 101.2% global

**Alertas CxC:**
- NIVALDO ANTONIO FLORES EGAÑA CLP 5,318,824 (597d)
- TRANSACCIONES AGRICOLAS SPA CLP 3,856,957 (193d)
- AGRICOLA LOS QUILLAYES SPA CLP 2,813,517 (367d)
- AGRIC LOS SAUSALES LTDA CLP 2,523,276 (395d)
- AGROINSUMOS KULLIN SPA CLP 1,936,809 (176d)
- LOS PARRONALES DE CAMARICO S A CLP 1,877,820 (387d)
- COMERCIAL COPELEC S.A. CLP 1,307,077 (135d)
- SOC AGRICOLA VIENTO NORTE LTDA CLP 961,996 (326d)
- AGRICOLA HIJUELA SAN JOSE DE PIRQUE SPA CLP 948,192 (408d)
- VICENTE ADAN LAGOS SALDANA CLP 742,655 (524d)
- MAGALY DEL CARMEN ORELLANA PINO CLP 518,087 (143d)
- PEDRO JUAN BUGUENO TELLO CLP 304,640 (668d)
- ROMERO Y RIQUELME SPA CLP 240,975 (493d)
- NEWEN BOTANICUM SPA CLP 150,289 (698d)
- GERALDINE MORILLO CLP 145,950 (698d)

**Módulo Productos (rentabilidad real por SKU):**
- 0 SKU(s) con margen NEGATIVO (destruyen margen) ·
  impacto estimado CLP 0
- 0 SKU(s) en zona de riesgo (margen 0-10%, subvaluados)
- Sin costo cargado en tabla piso: 137 SKU(s) Chile ·
  37 SKU(s) Perú (no se puede calcular margen real — completar piso)
- Bajo precio piso propuesto: 0 SKU(s) Chile ·
  0 SKU(s) Perú


**Decisión sugerida:** priorizar revisión de precio/costo en los SKU con margen
negativo listados arriba; completar costo en tabla piso para los SKU sin costo
cargado (hoy no se puede saber si son rentables). Perú es best-effort —
validar con Javier antes de tomar decisiones de pricing basadas solo en esos
números (ver nota en update_avboard.py / compute_productos).

---

## Actualización 2026-08-25 00:12 — Corte 12/08/2026

**Chile ventas:** CLP 414,135,939 YTD · Cumpl 4m: 126.1%
**Perú ventas:** USD 475,732 YTD · Cumpl 5m: 77.8%
**CxC Chile:** CLP 113,697,828 total · +90d: CLP 23,647,064
**IEC Chile:** 101.2% global

**Alertas CxC:**
- NIVALDO ANTONIO FLORES EGAÑA CLP 5,318,824 (597d)
- TRANSACCIONES AGRICOLAS SPA CLP 3,856,957 (193d)
- AGRICOLA LOS QUILLAYES SPA CLP 2,813,517 (367d)
- AGRIC LOS SAUSALES LTDA CLP 2,523,276 (395d)
- AGROINSUMOS KULLIN SPA CLP 1,936,809 (176d)
- LOS PARRONALES DE CAMARICO S A CLP 1,877,820 (387d)
- COMERCIAL COPELEC S.A. CLP 1,307,077 (135d)
- SOC AGRICOLA VIENTO NORTE LTDA CLP 961,996 (326d)
- AGRICOLA HIJUELA SAN JOSE DE PIRQUE SPA CLP 948,192 (408d)
- VICENTE ADAN LAGOS SALDANA CLP 742,655 (524d)
- MAGALY DEL CARMEN ORELLANA PINO CLP 518,087 (143d)
- PEDRO JUAN BUGUENO TELLO CLP 304,640 (668d)
- ROMERO Y RIQUELME SPA CLP 240,975 (493d)
- NEWEN BOTANICUM SPA CLP 150,289 (698d)
- GERALDINE MORILLO CLP 145,950 (698d)

**Módulo Productos (rentabilidad real por SKU):**
- 0 SKU(s) con margen NEGATIVO (destruyen margen) ·
  impacto estimado CLP 0
- 0 SKU(s) en zona de riesgo (margen 0-10%, subvaluados)
- Sin costo cargado en tabla piso: 137 SKU(s) Chile ·
  37 SKU(s) Perú (no se puede calcular margen real — completar piso)
- Bajo precio piso propuesto: 0 SKU(s) Chile ·
  0 SKU(s) Perú


**Decisión sugerida:** priorizar revisión de precio/costo en los SKU con margen
negativo listados arriba; completar costo en tabla piso para los SKU sin costo
cargado (hoy no se puede saber si son rentables). Perú es best-effort —
validar con Javier antes de tomar decisiones de pricing basadas solo en esos
números (ver nota en update_avboard.py / compute_productos).

---

## Actualización 2026-08-25 00:17 — Corte 12/08/2026

**Chile ventas:** CLP 414,135,939 YTD · Cumpl 4m: 126.1%
**Perú ventas:** USD 475,732 YTD · Cumpl 5m: 77.8%
**CxC Chile:** CLP 113,697,828 total · +90d: CLP 23,647,064
**IEC Chile:** 101.2% global

**Alertas CxC:**
- NIVALDO ANTONIO FLORES EGAÑA CLP 5,318,824 (597d)
- TRANSACCIONES AGRICOLAS SPA CLP 3,856,957 (193d)
- AGRICOLA LOS QUILLAYES SPA CLP 2,813,517 (367d)
- AGRIC LOS SAUSALES LTDA CLP 2,523,276 (395d)
- AGROINSUMOS KULLIN SPA CLP 1,936,809 (176d)
- LOS PARRONALES DE CAMARICO S A CLP 1,877,820 (387d)
- COMERCIAL COPELEC S.A. CLP 1,307,077 (135d)
- SOC AGRICOLA VIENTO NORTE LTDA CLP 961,996 (326d)
- AGRICOLA HIJUELA SAN JOSE DE PIRQUE SPA CLP 948,192 (408d)
- VICENTE ADAN LAGOS SALDANA CLP 742,655 (524d)
- MAGALY DEL CARMEN ORELLANA PINO CLP 518,087 (143d)
- PEDRO JUAN BUGUENO TELLO CLP 304,640 (668d)
- ROMERO Y RIQUELME SPA CLP 240,975 (493d)
- NEWEN BOTANICUM SPA CLP 150,289 (698d)
- GERALDINE MORILLO CLP 145,950 (698d)

**Módulo Productos (rentabilidad real por SKU):**
- 0 SKU(s) con margen NEGATIVO (destruyen margen) ·
  impacto estimado CLP 0
- 0 SKU(s) en zona de riesgo (margen 0-10%, subvaluados)
- Sin costo cargado en tabla piso: 137 SKU(s) Chile ·
  37 SKU(s) Perú (no se puede calcular margen real — completar piso)
- Bajo precio piso propuesto: 0 SKU(s) Chile ·
  0 SKU(s) Perú


**Decisión sugerida:** priorizar revisión de precio/costo en los SKU con margen
negativo listados arriba; completar costo en tabla piso para los SKU sin costo
cargado (hoy no se puede saber si son rentables). Perú es best-effort —
validar con Javier antes de tomar decisiones de pricing basadas solo en esos
números (ver nota en update_avboard.py / compute_productos).

---

## Actualización 2026-08-25 00:17 — Corte 12/08/2026

**Chile ventas:** CLP 414,135,939 YTD · Cumpl 4m: 126.1%
**Perú ventas:** USD 475,732 YTD · Cumpl 5m: 77.8%
**CxC Chile:** CLP 113,697,828 total · +90d: CLP 23,647,064
**IEC Chile:** 101.2% global

**Alertas CxC:**
- NIVALDO ANTONIO FLORES EGAÑA CLP 5,318,824 (597d)
- TRANSACCIONES AGRICOLAS SPA CLP 3,856,957 (193d)
- AGRICOLA LOS QUILLAYES SPA CLP 2,813,517 (367d)
- AGRIC LOS SAUSALES LTDA CLP 2,523,276 (395d)
- AGROINSUMOS KULLIN SPA CLP 1,936,809 (176d)
- LOS PARRONALES DE CAMARICO S A CLP 1,877,820 (387d)
- COMERCIAL COPELEC S.A. CLP 1,307,077 (135d)
- SOC AGRICOLA VIENTO NORTE LTDA CLP 961,996 (326d)
- AGRICOLA HIJUELA SAN JOSE DE PIRQUE SPA CLP 948,192 (408d)
- VICENTE ADAN LAGOS SALDANA CLP 742,655 (524d)
- MAGALY DEL CARMEN ORELLANA PINO CLP 518,087 (143d)
- PEDRO JUAN BUGUENO TELLO CLP 304,640 (668d)
- ROMERO Y RIQUELME SPA CLP 240,975 (493d)
- NEWEN BOTANICUM SPA CLP 150,289 (698d)
- GERALDINE MORILLO CLP 145,950 (698d)

**Módulo Productos (rentabilidad real por SKU):**
- 0 SKU(s) con margen NEGATIVO (destruyen margen) ·
  impacto estimado CLP 0
- 0 SKU(s) en zona de riesgo (margen 0-10%, subvaluados)
- Sin costo cargado en tabla piso: 137 SKU(s) Chile ·
  37 SKU(s) Perú (no se puede calcular margen real — completar piso)
- Bajo precio piso propuesto: 0 SKU(s) Chile ·
  0 SKU(s) Perú


**Decisión sugerida:** priorizar revisión de precio/costo en los SKU con margen
negativo listados arriba; completar costo en tabla piso para los SKU sin costo
cargado (hoy no se puede saber si son rentables). Perú es best-effort —
validar con Javier antes de tomar decisiones de pricing basadas solo en esos
números (ver nota en update_avboard.py / compute_productos).

---

## Actualización 2026-08-25 00:17 — Corte 12/08/2026

**Chile ventas:** CLP 414,135,939 YTD · Cumpl 4m: 126.1%
**Perú ventas:** USD 475,732 YTD · Cumpl 5m: 77.8%
**CxC Chile:** CLP 113,697,828 total · +90d: CLP 23,647,064
**IEC Chile:** 101.2% global

**Alertas CxC:**
- NIVALDO ANTONIO FLORES EGAÑA CLP 5,318,824 (597d)
- TRANSACCIONES AGRICOLAS SPA CLP 3,856,957 (193d)
- AGRICOLA LOS QUILLAYES SPA CLP 2,813,517 (367d)
- AGRIC LOS SAUSALES LTDA CLP 2,523,276 (395d)
- AGROINSUMOS KULLIN SPA CLP 1,936,809 (176d)
- LOS PARRONALES DE CAMARICO S A CLP 1,877,820 (387d)
- COMERCIAL COPELEC S.A. CLP 1,307,077 (135d)
- SOC AGRICOLA VIENTO NORTE LTDA CLP 961,996 (326d)
- AGRICOLA HIJUELA SAN JOSE DE PIRQUE SPA CLP 948,192 (408d)
- VICENTE ADAN LAGOS SALDANA CLP 742,655 (524d)
- MAGALY DEL CARMEN ORELLANA PINO CLP 518,087 (143d)
- PEDRO JUAN BUGUENO TELLO CLP 304,640 (668d)
- ROMERO Y RIQUELME SPA CLP 240,975 (493d)
- NEWEN BOTANICUM SPA CLP 150,289 (698d)
- GERALDINE MORILLO CLP 145,950 (698d)

**Módulo Productos (rentabilidad real por SKU):**
- 0 SKU(s) con margen NEGATIVO (destruyen margen) ·
  impacto estimado CLP 0
- 0 SKU(s) en zona de riesgo (margen 0-10%, subvaluados)
- Sin costo cargado en tabla piso: 137 SKU(s) Chile ·
  37 SKU(s) Perú (no se puede calcular margen real — completar piso)
- Bajo precio piso propuesto: 0 SKU(s) Chile ·
  0 SKU(s) Perú


**Decisión sugerida:** priorizar revisión de precio/costo en los SKU con margen
negativo listados arriba; completar costo en tabla piso para los SKU sin costo
cargado (hoy no se puede saber si son rentables). Perú es best-effort —
validar con Javier antes de tomar decisiones de pricing basadas solo en esos
números (ver nota en update_avboard.py / compute_productos).

---

## Actualización 2026-08-25 00:17 — Corte 12/08/2026

**Chile ventas:** CLP 414,135,939 YTD · Cumpl 4m: 126.1%
**Perú ventas:** USD 475,732 YTD · Cumpl 5m: 77.8%
**CxC Chile:** CLP 113,697,828 total · +90d: CLP 23,647,064
**IEC Chile:** 101.2% global

**Alertas CxC:**
- NIVALDO ANTONIO FLORES EGAÑA CLP 5,318,824 (597d)
- TRANSACCIONES AGRICOLAS SPA CLP 3,856,957 (193d)
- AGRICOLA LOS QUILLAYES SPA CLP 2,813,517 (367d)
- AGRIC LOS SAUSALES LTDA CLP 2,523,276 (395d)
- AGROINSUMOS KULLIN SPA CLP 1,936,809 (176d)
- LOS PARRONALES DE CAMARICO S A CLP 1,877,820 (387d)
- COMERCIAL COPELEC S.A. CLP 1,307,077 (135d)
- SOC AGRICOLA VIENTO NORTE LTDA CLP 961,996 (326d)
- AGRICOLA HIJUELA SAN JOSE DE PIRQUE SPA CLP 948,192 (408d)
- VICENTE ADAN LAGOS SALDANA CLP 742,655 (524d)
- MAGALY DEL CARMEN ORELLANA PINO CLP 518,087 (143d)
- PEDRO JUAN BUGUENO TELLO CLP 304,640 (668d)
- ROMERO Y RIQUELME SPA CLP 240,975 (493d)
- NEWEN BOTANICUM SPA CLP 150,289 (698d)
- GERALDINE MORILLO CLP 145,950 (698d)

**Módulo Productos (rentabilidad real por SKU):**
- 0 SKU(s) con margen NEGATIVO (destruyen margen) ·
  impacto estimado CLP 0
- 0 SKU(s) en zona de riesgo (margen 0-10%, subvaluados)
- Sin costo cargado en tabla piso: 137 SKU(s) Chile ·
  37 SKU(s) Perú (no se puede calcular margen real — completar piso)
- Bajo precio piso propuesto: 0 SKU(s) Chile ·
  0 SKU(s) Perú


**Decisión sugerida:** priorizar revisión de precio/costo en los SKU con margen
negativo listados arriba; completar costo en tabla piso para los SKU sin costo
cargado (hoy no se puede saber si son rentables). Perú es best-effort —
validar con Javier antes de tomar decisiones de pricing basadas solo en esos
números (ver nota en update_avboard.py / compute_productos).

---

## Actualización 2026-08-25 00:17 — Corte 12/08/2026

**Chile ventas:** CLP 414,135,939 YTD · Cumpl 4m: 126.1%
**Perú ventas:** USD 475,732 YTD · Cumpl 5m: 77.8%
**CxC Chile:** CLP 113,697,828 total · +90d: CLP 23,647,064
**IEC Chile:** 101.2% global

**Alertas CxC:**
- NIVALDO ANTONIO FLORES EGAÑA CLP 5,318,824 (597d)
- TRANSACCIONES AGRICOLAS SPA CLP 3,856,957 (193d)
- AGRICOLA LOS QUILLAYES SPA CLP 2,813,517 (367d)
- AGRIC LOS SAUSALES LTDA CLP 2,523,276 (395d)
- AGROINSUMOS KULLIN SPA CLP 1,936,809 (176d)
- LOS PARRONALES DE CAMARICO S A CLP 1,877,820 (387d)
- COMERCIAL COPELEC S.A. CLP 1,307,077 (135d)
- SOC AGRICOLA VIENTO NORTE LTDA CLP 961,996 (326d)
- AGRICOLA HIJUELA SAN JOSE DE PIRQUE SPA CLP 948,192 (408d)
- VICENTE ADAN LAGOS SALDANA CLP 742,655 (524d)
- MAGALY DEL CARMEN ORELLANA PINO CLP 518,087 (143d)
- PEDRO JUAN BUGUENO TELLO CLP 304,640 (668d)
- ROMERO Y RIQUELME SPA CLP 240,975 (493d)
- NEWEN BOTANICUM SPA CLP 150,289 (698d)
- GERALDINE MORILLO CLP 145,950 (698d)

**Módulo Productos (rentabilidad real por SKU):**
- 0 SKU(s) con margen NEGATIVO (destruyen margen) ·
  impacto estimado CLP 0
- 0 SKU(s) en zona de riesgo (margen 0-10%, subvaluados)
- Sin costo cargado en tabla piso: 137 SKU(s) Chile ·
  37 SKU(s) Perú (no se puede calcular margen real — completar piso)
- Bajo precio piso propuesto: 0 SKU(s) Chile ·
  0 SKU(s) Perú


**Decisión sugerida:** priorizar revisión de precio/costo en los SKU con margen
negativo listados arriba; completar costo en tabla piso para los SKU sin costo
cargado (hoy no se puede saber si son rentables). Perú es best-effort —
validar con Javier antes de tomar decisiones de pricing basadas solo en esos
números (ver nota en update_avboard.py / compute_productos).

---

## Actualización 2026-08-25 00:17 — Corte 12/08/2026

**Chile ventas:** CLP 414,135,939 YTD · Cumpl 4m: 126.1%
**Perú ventas:** USD 475,732 YTD · Cumpl 5m: 77.8%
**CxC Chile:** CLP 113,697,828 total · +90d: CLP 23,647,064
**IEC Chile:** 101.2% global

**Alertas CxC:**
- NIVALDO ANTONIO FLORES EGAÑA CLP 5,318,824 (597d)
- TRANSACCIONES AGRICOLAS SPA CLP 3,856,957 (193d)
- AGRICOLA LOS QUILLAYES SPA CLP 2,813,517 (367d)
- AGRIC LOS SAUSALES LTDA CLP 2,523,276 (395d)
- AGROINSUMOS KULLIN SPA CLP 1,936,809 (176d)
- LOS PARRONALES DE CAMARICO S A CLP 1,877,820 (387d)
- COMERCIAL COPELEC S.A. CLP 1,307,077 (135d)
- SOC AGRICOLA VIENTO NORTE LTDA CLP 961,996 (326d)
- AGRICOLA HIJUELA SAN JOSE DE PIRQUE SPA CLP 948,192 (408d)
- VICENTE ADAN LAGOS SALDANA CLP 742,655 (524d)
- MAGALY DEL CARMEN ORELLANA PINO CLP 518,087 (143d)
- PEDRO JUAN BUGUENO TELLO CLP 304,640 (668d)
- ROMERO Y RIQUELME SPA CLP 240,975 (493d)
- NEWEN BOTANICUM SPA CLP 150,289 (698d)
- GERALDINE MORILLO CLP 145,950 (698d)

**Módulo Productos (rentabilidad real por SKU):**
- 0 SKU(s) con margen NEGATIVO (destruyen margen) ·
  impacto estimado CLP 0
- 0 SKU(s) en zona de riesgo (margen 0-10%, subvaluados)
- Sin costo cargado en tabla piso: 137 SKU(s) Chile ·
  37 SKU(s) Perú (no se puede calcular margen real — completar piso)
- Bajo precio piso propuesto: 0 SKU(s) Chile ·
  0 SKU(s) Perú


**Decisión sugerida:** priorizar revisión de precio/costo en los SKU con margen
negativo listados arriba; completar costo en tabla piso para los SKU sin costo
cargado (hoy no se puede saber si son rentables). Perú es best-effort —
validar con Javier antes de tomar decisiones de pricing basadas solo en esos
números (ver nota en update_avboard.py / compute_productos).

---

---

## Sprint CxC Canónico — 2026-08-25

### KPIs actualizados
| Indicador | Valor |
|-----------|-------|
| CxC PE total (excl. supra) | USD 125,038 · corte 24/08/2026 |
| CxC PE supra (cartera sin vendedor) | USD 202,820 |
| CxC PE +90d | USD 31,587 |
| CxC CL +90d | CLP 23,647,064 · corte 12/08/2026 |
| Tests certificados | P0 12/12 · Tier0 10/10 · Certify 7/7 · CxC 19/19 |

### Cambios arquitectónicos
- **CxC Perú es ahora dinámico**: el pipeline lee el vigente desde raw_registry.json, parsea el Excel, y produce datos canónicos.
- **Claves legacy eliminadas**: `aguirre_navarro`, `gonzales_valladares`, `pradenas_sin_asignar` reemplazadas por `aguirre`, `gonzales`+`valladares`+`diaz`, `sin_asignar`.
- **Nuevo vendor**: geldres (JOSE GELDRES) agregado a vendors.json.
- **Nuevo archivo**: companies.json — catálogo canónico de empresas.
- **Schemas reales**: schema_defs.json tiene CXC_CL y CXC_PE con columnas verificadas.

### Decisiones sugeridas
- **Commit y push**: sprint certificado, ejecutar desde terminal del usuario.
- **Supra USD 202K**: cartera sin vendedor asignado — revisar con dirección si requiere gestión especial.
- **PAODISA S.A.**: USD 10,874 a +90d · 4 facturas 2024 · proceso legal pendiente.
- **AGROFER MJ E.I.R.L.**: USD 9,493 a +90d · acuerdo de pago urgente.

## Actualización 2026-09-01 12:44 — Corte 27/08/2026

**Chile ventas:** CLP 436,747,817 YTD · Cumpl 4m: 126.1%
**Perú ventas:** USD 485,642 YTD · Cumpl 5m: 79.4%
**CxC Chile:** CLP 113,697,828 total · +90d: CLP 23,647,064
**IEC Chile:** 103.0% global

**Alertas CxC:**
- NIVALDO ANTONIO FLORES EGAÑA CLP 5,318,824 (597d)
- TRANSACCIONES AGRICOLAS SPA CLP 3,856,957 (193d)
- AGRICOLA LOS QUILLAYES SPA CLP 2,813,517 (367d)
- AGRIC LOS SAUSALES LTDA CLP 2,523,276 (395d)
- AGROINSUMOS KULLIN SPA CLP 1,936,809 (176d)
- LOS PARRONALES DE CAMARICO S A CLP 1,877,820 (387d)
- COMERCIAL COPELEC S.A. CLP 1,307,077 (135d)
- SOC AGRICOLA VIENTO NORTE LTDA CLP 961,996 (326d)
- AGRICOLA HIJUELA SAN JOSE DE PIRQUE SPA CLP 948,192 (408d)
- VICENTE ADAN LAGOS SALDANA CLP 742,655 (524d)
- MAGALY DEL CARMEN ORELLANA PINO CLP 518,087 (143d)
- PEDRO JUAN BUGUENO TELLO CLP 304,640 (668d)
- ROMERO Y RIQUELME SPA CLP 240,975 (493d)
- NEWEN BOTANICUM SPA CLP 150,289 (698d)
- GERALDINE MORILLO CLP 145,950 (698d)

**Módulo Productos (rentabilidad real por SKU):**
- 0 SKU(s) con margen NEGATIVO (destruyen margen) ·
  impacto estimado CLP 0
- 0 SKU(s) en zona de riesgo (margen 0-10%, subvaluados)
- Sin costo cargado en tabla piso: 154 SKU(s) Chile ·
  37 SKU(s) Perú (no se puede calcular margen real — completar piso)
- Bajo precio piso propuesto: 0 SKU(s) Chile ·
  0 SKU(s) Perú


**Decisión sugerida:** priorizar revisión de precio/costo en los SKU con margen
negativo listados arriba; completar costo en tabla piso para los SKU sin costo
cargado (hoy no se puede saber si son rentables). Perú es best-effort —
validar con Javier antes de tomar decisiones de pricing basadas solo en esos
números (ver nota en update_avboard.py / compute_productos).

---

## Actualización 2026-09-01 14:01 — Corte 27/08/2026

**Chile ventas:** CLP 436,747,817 YTD · Cumpl 4m: 118.0%
**Perú ventas:** USD 485,642 YTD · Cumpl 5m: 79.4%
**CxC Chile:** CLP 113,697,828 total · +90d: CLP 23,647,064
**IEC Chile:** 103.0% global

**Alertas CxC:**
- NIVALDO ANTONIO FLORES EGAÑA CLP 5,318,824 (597d)
- TRANSACCIONES AGRICOLAS SPA CLP 3,856,957 (193d)
- AGRICOLA LOS QUILLAYES SPA CLP 2,813,517 (367d)
- AGRIC LOS SAUSALES LTDA CLP 2,523,276 (395d)
- AGROINSUMOS KULLIN SPA CLP 1,936,809 (176d)
- LOS PARRONALES DE CAMARICO S A CLP 1,877,820 (387d)
- COMERCIAL COPELEC S.A. CLP 1,307,077 (135d)
- SOC AGRICOLA VIENTO NORTE LTDA CLP 961,996 (326d)
- AGRICOLA HIJUELA SAN JOSE DE PIRQUE SPA CLP 948,192 (408d)
- VICENTE ADAN LAGOS SALDANA CLP 742,655 (524d)
- MAGALY DEL CARMEN ORELLANA PINO CLP 518,087 (143d)
- PEDRO JUAN BUGUENO TELLO CLP 304,640 (668d)
- ROMERO Y RIQUELME SPA CLP 240,975 (493d)
- NEWEN BOTANICUM SPA CLP 150,289 (698d)
- GERALDINE MORILLO CLP 145,950 (698d)

**Módulo Productos (rentabilidad real por SKU):**
- 9 SKU(s) con margen NEGATIVO (destruyen margen) ·
  impacto estimado CLP -2,211,182
- 4 SKU(s) en zona de riesgo (margen 0-10%, subvaluados)
- Sin costo cargado en tabla piso: 61 SKU(s) Chile ·
  7 SKU(s) Perú (no se puede calcular margen real — completar piso)
- Bajo precio piso propuesto: 84 SKU(s) Chile ·
  8 SKU(s) Perú
  - REVISAR: AV PLUS MACRO FRUIT 20 L (CL) margen -17.2%
  - REVISAR: AV PLUS ZINC 200 L (CL) margen -27.9%
  - REVISAR: AV ALGAP 30 200 L (CL) margen -25.8%
  - REVISAR: AV SILFORTE 200 L (CL) margen -16.4%
  - REVISAR: AV ROOT MAX 1 L (CL) margen -35.7%
  - REVISAR: AV BIOSOLARIS 1 L (CL) margen -47.1%
  - REVISAR: AV PLUS ZINC MANGANESO 20 L (CL) margen -3.2%
  - REVISAR: AV PLUS HIERRO 5 L (CL) margen -106.2%
  - REVISAR: AV AMIN SUGAR 1 L (CL) margen -189.6%

**Decisión sugerida:** priorizar revisión de precio/costo en los SKU con margen
negativo listados arriba; completar costo en tabla piso para los SKU sin costo
cargado (hoy no se puede saber si son rentables). Perú es best-effort —
validar con Javier antes de tomar decisiones de pricing basadas solo en esos
números (ver nota en update_avboard.py / compute_productos).

---

## Actualización 2026-09-03 09:58 — Corte 31/08/2026

**Chile ventas:** CLP 459,098,599 YTD · Cumpl 4m: 118.0%
**Perú ventas:** USD 485,642 YTD · Cumpl 5m: 79.4%
**CxC Chile:** CLP 113,697,828 total · +90d: CLP 23,647,064
**IEC Chile:** 104.6% global

**Alertas CxC:**
- NIVALDO ANTONIO FLORES EGAÑA CLP 5,318,824 (597d)
- TRANSACCIONES AGRICOLAS SPA CLP 3,856,957 (193d)
- AGRICOLA LOS QUILLAYES SPA CLP 2,813,517 (367d)
- AGRIC LOS SAUSALES LTDA CLP 2,523,276 (395d)
- AGROINSUMOS KULLIN SPA CLP 1,936,809 (176d)
- LOS PARRONALES DE CAMARICO S A CLP 1,877,820 (387d)
- COMERCIAL COPELEC S.A. CLP 1,307,077 (135d)
- SOC AGRICOLA VIENTO NORTE LTDA CLP 961,996 (326d)
- AGRICOLA HIJUELA SAN JOSE DE PIRQUE SPA CLP 948,192 (408d)
- VICENTE ADAN LAGOS SALDANA CLP 742,655 (524d)
- MAGALY DEL CARMEN ORELLANA PINO CLP 518,087 (143d)
- PEDRO JUAN BUGUENO TELLO CLP 304,640 (668d)
- ROMERO Y RIQUELME SPA CLP 240,975 (493d)
- NEWEN BOTANICUM SPA CLP 150,289 (698d)
- GERALDINE MORILLO CLP 145,950 (698d)

**Módulo Productos (rentabilidad real por SKU):**
- 8 SKU(s) con margen NEGATIVO (destruyen margen) ·
  impacto estimado CLP -1,832,116
- 4 SKU(s) en zona de riesgo (margen 0-10%, subvaluados)
- Sin costo cargado en tabla piso: 62 SKU(s) Chile ·
  7 SKU(s) Perú (no se puede calcular margen real — completar piso)
- Bajo precio piso propuesto: 85 SKU(s) Chile ·
  8 SKU(s) Perú
  - REVISAR: AV PLUS MACRO FRUIT 20 L (CL) margen -17.2%
  - REVISAR: AV ALGAP 30 200 L (CL) margen -25.8%
  - REVISAR: AV SILFORTE 200 L (CL) margen -16.4%
  - REVISAR: AV ROOT MAX 1 L (CL) margen -35.7%
  - REVISAR: AV BIOSOLARIS 1 L (CL) margen -47.1%
  - REVISAR: AV PLUS ZINC MANGANESO 20 L (CL) margen -3.2%
  - REVISAR: AV PLUS HIERRO 5 L (CL) margen -106.2%
  - REVISAR: AV AMIN SUGAR 1 L (CL) margen -189.6%

**Decisión sugerida:** priorizar revisión de precio/costo en los SKU con margen
negativo listados arriba; completar costo en tabla piso para los SKU sin costo
cargado (hoy no se puede saber si son rentables). Perú es best-effort —
validar con Javier antes de tomar decisiones de pricing basadas solo en esos
números (ver nota en update_avboard.py / compute_productos).

---

## Actualización 2026-09-03 09:58 — Corte 31/08/2026

**Chile ventas:** CLP 459,098,599 YTD · Cumpl 4m: 118.0%
**Perú ventas:** USD 485,642 YTD · Cumpl 5m: 79.4%
**CxC Chile:** CLP 113,697,828 total · +90d: CLP 23,647,064
**IEC Chile:** 104.6% global

**Alertas CxC:**
- NIVALDO ANTONIO FLORES EGAÑA CLP 5,318,824 (597d)
- TRANSACCIONES AGRICOLAS SPA CLP 3,856,957 (193d)
- AGRICOLA LOS QUILLAYES SPA CLP 2,813,517 (367d)
- AGRIC LOS SAUSALES LTDA CLP 2,523,276 (395d)
- AGROINSUMOS KULLIN SPA CLP 1,936,809 (176d)
- LOS PARRONALES DE CAMARICO S A CLP 1,877,820 (387d)
- COMERCIAL COPELEC S.A. CLP 1,307,077 (135d)
- SOC AGRICOLA VIENTO NORTE LTDA CLP 961,996 (326d)
- AGRICOLA HIJUELA SAN JOSE DE PIRQUE SPA CLP 948,192 (408d)
- VICENTE ADAN LAGOS SALDANA CLP 742,655 (524d)
- MAGALY DEL CARMEN ORELLANA PINO CLP 518,087 (143d)
- PEDRO JUAN BUGUENO TELLO CLP 304,640 (668d)
- ROMERO Y RIQUELME SPA CLP 240,975 (493d)
- NEWEN BOTANICUM SPA CLP 150,289 (698d)
- GERALDINE MORILLO CLP 145,950 (698d)

**Módulo Productos (rentabilidad real por SKU):**
- 8 SKU(s) con margen NEGATIVO (destruyen margen) ·
  impacto estimado CLP -1,832,116
- 4 SKU(s) en zona de riesgo (margen 0-10%, subvaluados)
- Sin costo cargado en tabla piso: 62 SKU(s) Chile ·
  7 SKU(s) Perú (no se puede calcular margen real — completar piso)
- Bajo precio piso propuesto: 85 SKU(s) Chile ·
  8 SKU(s) Perú
  - REVISAR: AV PLUS MACRO FRUIT 20 L (CL) margen -17.2%
  - REVISAR: AV ALGAP 30 200 L (CL) margen -25.8%
  - REVISAR: AV SILFORTE 200 L (CL) margen -16.4%
  - REVISAR: AV ROOT MAX 1 L (CL) margen -35.7%
  - REVISAR: AV BIOSOLARIS 1 L (CL) margen -47.1%
  - REVISAR: AV PLUS ZINC MANGANESO 20 L (CL) margen -3.2%
  - REVISAR: AV PLUS HIERRO 5 L (CL) margen -106.2%
  - REVISAR: AV AMIN SUGAR 1 L (CL) margen -189.6%

**Decisión sugerida:** priorizar revisión de precio/costo en los SKU con margen
negativo listados arriba; completar costo en tabla piso para los SKU sin costo
cargado (hoy no se puede saber si son rentables). Perú es best-effort —
validar con Javier antes de tomar decisiones de pricing basadas solo en esos
números (ver nota en update_avboard.py / compute_productos).

---

## Actualización 2026-09-03 09:59 — Corte 31/08/2026

**Chile ventas:** CLP 459,098,599 YTD · Cumpl 4m: 118.0%
**Perú ventas:** USD 485,642 YTD · Cumpl 5m: 79.4%
**CxC Chile:** CLP 113,697,828 total · +90d: CLP 23,647,064
**IEC Chile:** 104.6% global

**Alertas CxC:**
- NIVALDO ANTONIO FLORES EGAÑA CLP 5,318,824 (597d)
- TRANSACCIONES AGRICOLAS SPA CLP 3,856,957 (193d)
- AGRICOLA LOS QUILLAYES SPA CLP 2,813,517 (367d)
- AGRIC LOS SAUSALES LTDA CLP 2,523,276 (395d)
- AGROINSUMOS KULLIN SPA CLP 1,936,809 (176d)
- LOS PARRONALES DE CAMARICO S A CLP 1,877,820 (387d)
- COMERCIAL COPELEC S.A. CLP 1,307,077 (135d)
- SOC AGRICOLA VIENTO NORTE LTDA CLP 961,996 (326d)
- AGRICOLA HIJUELA SAN JOSE DE PIRQUE SPA CLP 948,192 (408d)
- VICENTE ADAN LAGOS SALDANA CLP 742,655 (524d)
- MAGALY DEL CARMEN ORELLANA PINO CLP 518,087 (143d)
- PEDRO JUAN BUGUENO TELLO CLP 304,640 (668d)
- ROMERO Y RIQUELME SPA CLP 240,975 (493d)
- NEWEN BOTANICUM SPA CLP 150,289 (698d)
- GERALDINE MORILLO CLP 145,950 (698d)

**Módulo Productos (rentabilidad real por SKU):**
- 8 SKU(s) con margen NEGATIVO (destruyen margen) ·
  impacto estimado CLP -1,832,116
- 4 SKU(s) en zona de riesgo (margen 0-10%, subvaluados)
- Sin costo cargado en tabla piso: 62 SKU(s) Chile ·
  7 SKU(s) Perú (no se puede calcular margen real — completar piso)
- Bajo precio piso propuesto: 85 SKU(s) Chile ·
  8 SKU(s) Perú
  - REVISAR: AV PLUS MACRO FRUIT 20 L (CL) margen -17.2%
  - REVISAR: AV ALGAP 30 200 L (CL) margen -25.8%
  - REVISAR: AV SILFORTE 200 L (CL) margen -16.4%
  - REVISAR: AV ROOT MAX 1 L (CL) margen -35.7%
  - REVISAR: AV BIOSOLARIS 1 L (CL) margen -47.1%
  - REVISAR: AV PLUS ZINC MANGANESO 20 L (CL) margen -3.2%
  - REVISAR: AV PLUS HIERRO 5 L (CL) margen -106.2%
  - REVISAR: AV AMIN SUGAR 1 L (CL) margen -189.6%

**Decisión sugerida:** priorizar revisión de precio/costo en los SKU con margen
negativo listados arriba; completar costo en tabla piso para los SKU sin costo
cargado (hoy no se puede saber si son rentables). Perú es best-effort —
validar con Javier antes de tomar decisiones de pricing basadas solo en esos
números (ver nota en update_avboard.py / compute_productos).

---

## Actualización 2026-09-11 09:49 — Corte 10/09/2026

**Chile ventas:** CLP 547,796,678 YTD · Cumpl 4m: 118.0%
**Perú ventas:** USD 495,152 YTD · Cumpl 5m: 81.0%
**CxC Chile:** CLP 113,697,828 total · +90d: CLP 23,647,064
**IEC Chile:** 107.3% global

**Alertas CxC:**
- NIVALDO ANTONIO FLORES EGAÑA CLP 5,318,824 (597d)
- TRANSACCIONES AGRICOLAS SPA CLP 3,856,957 (193d)
- AGRICOLA LOS QUILLAYES SPA CLP 2,813,517 (367d)
- AGRIC LOS SAUSALES LTDA CLP 2,523,276 (395d)
- AGROINSUMOS KULLIN SPA CLP 1,936,809 (176d)
- LOS PARRONALES DE CAMARICO S A CLP 1,877,820 (387d)
- COMERCIAL COPELEC S.A. CLP 1,307,077 (135d)
- SOC AGRICOLA VIENTO NORTE LTDA CLP 961,996 (326d)
- AGRICOLA HIJUELA SAN JOSE DE PIRQUE SPA CLP 948,192 (408d)
- VICENTE ADAN LAGOS SALDANA CLP 742,655 (524d)
- MAGALY DEL CARMEN ORELLANA PINO CLP 518,087 (143d)
- PEDRO JUAN BUGUENO TELLO CLP 304,640 (668d)
- ROMERO Y RIQUELME SPA CLP 240,975 (493d)
- NEWEN BOTANICUM SPA CLP 150,289 (698d)
- GERALDINE MORILLO CLP 145,950 (698d)

**Módulo Productos (rentabilidad real por SKU):**
- 9 SKU(s) con margen NEGATIVO (destruyen margen) ·
  impacto estimado CLP -1,894,487
- 3 SKU(s) en zona de riesgo (margen 0-10%, subvaluados)
- Sin costo cargado en tabla piso: 73 SKU(s) Chile ·
  7 SKU(s) Perú (no se puede calcular margen real — completar piso)
- Bajo precio piso propuesto: 87 SKU(s) Chile ·
  8 SKU(s) Perú
  - REVISAR: AV PLUS MACRO FRUIT 20 L (CL) margen -11.2%
  - REVISAR: AV ALGAP 30 200 L (CL) margen -25.8%
  - REVISAR: AV SILFORTE 200 L (CL) margen -16.4%
  - REVISAR: AV PLUS HIERRO 200 L (CL) margen -31.8%
  - REVISAR: AV PLUS MAGNESIO 200 L (CL) margen -24.9%
  - REVISAR: AV ROOT MAX 1 L (CL) margen -35.7%
  - REVISAR: AV BIOSOLARIS 1 L (CL) margen -47.1%
  - REVISAR: AV PLUS HIERRO 5 L (CL) margen -106.2%
  - REVISAR: AV AMIN SUGAR 1 L (CL) margen -189.6%

**Decisión sugerida:** priorizar revisión de precio/costo en los SKU con margen
negativo listados arriba; completar costo en tabla piso para los SKU sin costo
cargado (hoy no se puede saber si son rentables). Perú es best-effort —
validar con Javier antes de tomar decisiones de pricing basadas solo en esos
números (ver nota en update_avboard.py / compute_productos).

---

## Actualización 2026-09-17 10:26 — Corte 10/09/2026

**Chile ventas:** CLP 547,796,678 YTD · Cumpl 4m: 118.0%
**Perú ventas:** USD 500,432 YTD · Cumpl 5m: 81.8%
**CxC Chile:** CLP 113,697,828 total · +90d: CLP 23,647,064
**IEC Chile:** 107.3% global

**Alertas CxC:**
- NIVALDO ANTONIO FLORES EGAÑA CLP 5,318,824 (597d)
- TRANSACCIONES AGRICOLAS SPA CLP 3,856,957 (193d)
- AGRICOLA LOS QUILLAYES SPA CLP 2,813,517 (367d)
- AGRIC LOS SAUSALES LTDA CLP 2,523,276 (395d)
- AGROINSUMOS KULLIN SPA CLP 1,936,809 (176d)
- LOS PARRONALES DE CAMARICO S A CLP 1,877,820 (387d)
- COMERCIAL COPELEC S.A. CLP 1,307,077 (135d)
- SOC AGRICOLA VIENTO NORTE LTDA CLP 961,996 (326d)
- AGRICOLA HIJUELA SAN JOSE DE PIRQUE SPA CLP 948,192 (408d)
- VICENTE ADAN LAGOS SALDANA CLP 742,655 (524d)
- MAGALY DEL CARMEN ORELLANA PINO CLP 518,087 (143d)
- PEDRO JUAN BUGUENO TELLO CLP 304,640 (668d)
- ROMERO Y RIQUELME SPA CLP 240,975 (493d)
- NEWEN BOTANICUM SPA CLP 150,289 (698d)
- GERALDINE MORILLO CLP 145,950 (698d)

**Módulo Productos (rentabilidad real por SKU):**
- 9 SKU(s) con margen NEGATIVO (destruyen margen) ·
  impacto estimado CLP -1,894,487
- 3 SKU(s) en zona de riesgo (margen 0-10%, subvaluados)
- Sin costo cargado en tabla piso: 73 SKU(s) Chile ·
  8 SKU(s) Perú (no se puede calcular margen real — completar piso)
- Bajo precio piso propuesto: 87 SKU(s) Chile ·
  7 SKU(s) Perú
  - REVISAR: AV PLUS MACRO FRUIT 20 L (CL) margen -11.2%
  - REVISAR: AV ALGAP 30 200 L (CL) margen -25.8%
  - REVISAR: AV SILFORTE 200 L (CL) margen -16.4%
  - REVISAR: AV PLUS HIERRO 200 L (CL) margen -31.8%
  - REVISAR: AV PLUS MAGNESIO 200 L (CL) margen -24.9%
  - REVISAR: AV ROOT MAX 1 L (CL) margen -35.7%
  - REVISAR: AV BIOSOLARIS 1 L (CL) margen -47.1%
  - REVISAR: AV PLUS HIERRO 5 L (CL) margen -106.2%
  - REVISAR: AV AMIN SUGAR 1 L (CL) margen -189.6%

**Decisión sugerida:** priorizar revisión de precio/costo en los SKU con margen
negativo listados arriba; completar costo en tabla piso para los SKU sin costo
cargado (hoy no se puede saber si son rentables). Perú es best-effort —
validar con Javier antes de tomar decisiones de pricing basadas solo en esos
números (ver nota en update_avboard.py / compute_productos).

---

---

## Fix Panel Perú · Real USD = 0 · 17/09/2026

**Problema resuelto:** "Real USD sigue en cero" en seguimiento mes a mes Perú.

**Causa raíz identificada:** La fecha de corte `15/09/2026` hacía que los paneles intentaran mostrar Septiembre (sin datos todavía). La celda `pe-real-8` se rellenaba con 0 en lugar de "—".

**Archivos corregidos:**
- `Panel_Presupuesto_AV_2026.html` (funciones `pintarMesAMes` + `setPeruMesVendor`)
- `Panel_Jefes_Peru_2026.html` (variable `nM` en tabla vendedores)

**Lógica nueva:** El panel detecta automáticamente el último mes con dato real (Agosto = índice 7) y lo usa como mes actual, independientemente de la fecha de corte. Septiembre queda como "pendiente" hasta que el Excel tenga columna de Septiembre.

**KPIs actuales (datos al 15/09/2026):**
- Perú YTD Real: USD 500,432 (incluye Sep parcial en total Excel)
- Perú mensual Ago: USD 63,646 (último mes cerrado por columna)
- Diferencia Sep parcial: USD 14,791 (en total, sin desglose mensual)

## Actualización 2026-09-17 11:13 — Corte 10/09/2026

**Chile ventas:** CLP 547,796,678 YTD · Cumpl 4m: 118.0%
**Perú ventas:** USD 500,432 YTD · Cumpl 5m: 63.4%
**CxC Chile:** CLP 113,697,828 total · +90d: CLP 23,647,064
**IEC Chile:** 107.3% global

**Alertas CxC:**
- NIVALDO ANTONIO FLORES EGAÑA CLP 5,318,824 (597d)
- TRANSACCIONES AGRICOLAS SPA CLP 3,856,957 (193d)
- AGRICOLA LOS QUILLAYES SPA CLP 2,813,517 (367d)
- AGRIC LOS SAUSALES LTDA CLP 2,523,276 (395d)
- AGROINSUMOS KULLIN SPA CLP 1,936,809 (176d)
- LOS PARRONALES DE CAMARICO S A CLP 1,877,820 (387d)
- COMERCIAL COPELEC S.A. CLP 1,307,077 (135d)
- SOC AGRICOLA VIENTO NORTE LTDA CLP 961,996 (326d)
- AGRICOLA HIJUELA SAN JOSE DE PIRQUE SPA CLP 948,192 (408d)
- VICENTE ADAN LAGOS SALDANA CLP 742,655 (524d)
- MAGALY DEL CARMEN ORELLANA PINO CLP 518,087 (143d)
- PEDRO JUAN BUGUENO TELLO CLP 304,640 (668d)
- ROMERO Y RIQUELME SPA CLP 240,975 (493d)
- NEWEN BOTANICUM SPA CLP 150,289 (698d)
- GERALDINE MORILLO CLP 145,950 (698d)

**Módulo Productos (rentabilidad real por SKU):**
- 9 SKU(s) con margen NEGATIVO (destruyen margen) ·
  impacto estimado CLP -1,894,487
- 3 SKU(s) en zona de riesgo (margen 0-10%, subvaluados)
- Sin costo cargado en tabla piso: 73 SKU(s) Chile ·
  8 SKU(s) Perú (no se puede calcular margen real — completar piso)
- Bajo precio piso propuesto: 87 SKU(s) Chile ·
  7 SKU(s) Perú
  - REVISAR: AV PLUS MACRO FRUIT 20 L (CL) margen -11.2%
  - REVISAR: AV ALGAP 30 200 L (CL) margen -25.8%
  - REVISAR: AV SILFORTE 200 L (CL) margen -16.4%
  - REVISAR: AV PLUS HIERRO 200 L (CL) margen -31.8%
  - REVISAR: AV PLUS MAGNESIO 200 L (CL) margen -24.9%
  - REVISAR: AV ROOT MAX 1 L (CL) margen -35.7%
  - REVISAR: AV BIOSOLARIS 1 L (CL) margen -47.1%
  - REVISAR: AV PLUS HIERRO 5 L (CL) margen -106.2%
  - REVISAR: AV AMIN SUGAR 1 L (CL) margen -189.6%

**Decisión sugerida:** priorizar revisión de precio/costo en los SKU con margen
negativo listados arriba; completar costo en tabla piso para los SKU sin costo
cargado (hoy no se puede saber si son rentables). Perú es best-effort —
validar con Javier antes de tomar decisiones de pricing basadas solo en esos
números (ver nota en update_avboard.py / compute_productos).

---

## Actualización 2026-09-17 11:18 — Corte 10/09/2026

**Chile ventas:** CLP 547,796,678 YTD · Cumpl 4m: 118.0%
**Perú ventas:** USD 500,432 YTD · Cumpl 5m: 63.4%
**CxC Chile:** CLP 113,697,828 total · +90d: CLP 23,647,064
**IEC Chile:** 107.3% global

**Alertas CxC:**
- NIVALDO ANTONIO FLORES EGAÑA CLP 5,318,824 (597d)
- TRANSACCIONES AGRICOLAS SPA CLP 3,856,957 (193d)
- AGRICOLA LOS QUILLAYES SPA CLP 2,813,517 (367d)
- AGRIC LOS SAUSALES LTDA CLP 2,523,276 (395d)
- AGROINSUMOS KULLIN SPA CLP 1,936,809 (176d)
- LOS PARRONALES DE CAMARICO S A CLP 1,877,820 (387d)
- COMERCIAL COPELEC S.A. CLP 1,307,077 (135d)
- SOC AGRICOLA VIENTO NORTE LTDA CLP 961,996 (326d)
- AGRICOLA HIJUELA SAN JOSE DE PIRQUE SPA CLP 948,192 (408d)
- VICENTE ADAN LAGOS SALDANA CLP 742,655 (524d)
- MAGALY DEL CARMEN ORELLANA PINO CLP 518,087 (143d)
- PEDRO JUAN BUGUENO TELLO CLP 304,640 (668d)
- ROMERO Y RIQUELME SPA CLP 240,975 (493d)
- NEWEN BOTANICUM SPA CLP 150,289 (698d)
- GERALDINE MORILLO CLP 145,950 (698d)

**Módulo Productos (rentabilidad real por SKU):**
- 9 SKU(s) con margen NEGATIVO (destruyen margen) ·
  impacto estimado CLP -1,894,487
- 3 SKU(s) en zona de riesgo (margen 0-10%, subvaluados)
- Sin costo cargado en tabla piso: 73 SKU(s) Chile ·
  8 SKU(s) Perú (no se puede calcular margen real — completar piso)
- Bajo precio piso propuesto: 87 SKU(s) Chile ·
  7 SKU(s) Perú
  - REVISAR: AV PLUS MACRO FRUIT 20 L (CL) margen -11.2%
  - REVISAR: AV ALGAP 30 200 L (CL) margen -25.8%
  - REVISAR: AV SILFORTE 200 L (CL) margen -16.4%
  - REVISAR: AV PLUS HIERRO 200 L (CL) margen -31.8%
  - REVISAR: AV PLUS MAGNESIO 200 L (CL) margen -24.9%
  - REVISAR: AV ROOT MAX 1 L (CL) margen -35.7%
  - REVISAR: AV BIOSOLARIS 1 L (CL) margen -47.1%
  - REVISAR: AV PLUS HIERRO 5 L (CL) margen -106.2%
  - REVISAR: AV AMIN SUGAR 1 L (CL) margen -189.6%

**Decisión sugerida:** priorizar revisión de precio/costo en los SKU con margen
negativo listados arriba; completar costo en tabla piso para los SKU sin costo
cargado (hoy no se puede saber si son rentables). Perú es best-effort —
validar con Javier antes de tomar decisiones de pricing basadas solo en esos
números (ver nota en update_avboard.py / compute_productos).

---

## Actualización 2026-09-21 12:40 — Corte 16/09/2026

**Chile ventas:** CLP 601,858,648 YTD · Cumpl 4m: 118.0%
**Perú ventas:** USD 501,032 YTD · Cumpl 5m: 63.4%
**CxC Chile:** CLP 113,697,828 total · +90d: CLP 23,647,064
**IEC Chile:** 105.9% global

**Alertas CxC:**
- NIVALDO ANTONIO FLORES EGAÑA CLP 5,318,824 (597d)
- TRANSACCIONES AGRICOLAS SPA CLP 3,856,957 (193d)
- AGRICOLA LOS QUILLAYES SPA CLP 2,813,517 (367d)
- AGRIC LOS SAUSALES LTDA CLP 2,523,276 (395d)
- AGROINSUMOS KULLIN SPA CLP 1,936,809 (176d)
- LOS PARRONALES DE CAMARICO S A CLP 1,877,820 (387d)
- COMERCIAL COPELEC S.A. CLP 1,307,077 (135d)
- SOC AGRICOLA VIENTO NORTE LTDA CLP 961,996 (326d)
- AGRICOLA HIJUELA SAN JOSE DE PIRQUE SPA CLP 948,192 (408d)
- VICENTE ADAN LAGOS SALDANA CLP 742,655 (524d)
- MAGALY DEL CARMEN ORELLANA PINO CLP 518,087 (143d)
- PEDRO JUAN BUGUENO TELLO CLP 304,640 (668d)
- ROMERO Y RIQUELME SPA CLP 240,975 (493d)
- NEWEN BOTANICUM SPA CLP 150,289 (698d)
- GERALDINE MORILLO CLP 145,950 (698d)

**Módulo Productos (rentabilidad real por SKU):**
- 9 SKU(s) con margen NEGATIVO (destruyen margen) ·
  impacto estimado CLP -1,639,629
- 3 SKU(s) en zona de riesgo (margen 0-10%, subvaluados)
- Sin costo cargado en tabla piso: 73 SKU(s) Chile ·
  9 SKU(s) Perú (no se puede calcular margen real — completar piso)
- Bajo precio piso propuesto: 86 SKU(s) Chile ·
  7 SKU(s) Perú
  - REVISAR: AV ALGAP 30 200 L (CL) margen -25.8%
  - REVISAR: AV PLUS MACRO FRUIT 20 L (CL) margen -5.8%
  - REVISAR: AV SILFORTE 200 L (CL) margen -16.4%
  - REVISAR: AV PLUS HIERRO 200 L (CL) margen -31.8%
  - REVISAR: AV PLUS MAGNESIO 200 L (CL) margen -24.9%
  - REVISAR: AV ROOT MAX 1 L (CL) margen -35.7%
  - REVISAR: AV BIOSOLARIS 1 L (CL) margen -47.1%
  - REVISAR: AV PLUS HIERRO 5 L (CL) margen -106.2%
  - REVISAR: AV AMIN SUGAR 1 L (CL) margen -189.6%

**Decisión sugerida:** priorizar revisión de precio/costo en los SKU con margen
negativo listados arriba; completar costo en tabla piso para los SKU sin costo
cargado (hoy no se puede saber si son rentables). Perú es best-effort —
validar con Javier antes de tomar decisiones de pricing basadas solo en esos
números (ver nota en update_avboard.py / compute_productos).

---

## Actualización 2026-09-21 12:41 — Corte 16/09/2026

**Chile ventas:** CLP 601,858,648 YTD · Cumpl 4m: 118.0%
**Perú ventas:** USD 501,032 YTD · Cumpl 5m: 63.4%
**CxC Chile:** CLP 113,697,828 total · +90d: CLP 23,647,064
**IEC Chile:** 105.9% global

**Alertas CxC:**
- NIVALDO ANTONIO FLORES EGAÑA CLP 5,318,824 (597d)
- TRANSACCIONES AGRICOLAS SPA CLP 3,856,957 (193d)
- AGRICOLA LOS QUILLAYES SPA CLP 2,813,517 (367d)
- AGRIC LOS SAUSALES LTDA CLP 2,523,276 (395d)
- AGROINSUMOS KULLIN SPA CLP 1,936,809 (176d)
- LOS PARRONALES DE CAMARICO S A CLP 1,877,820 (387d)
- COMERCIAL COPELEC S.A. CLP 1,307,077 (135d)
- SOC AGRICOLA VIENTO NORTE LTDA CLP 961,996 (326d)
- AGRICOLA HIJUELA SAN JOSE DE PIRQUE SPA CLP 948,192 (408d)
- VICENTE ADAN LAGOS SALDANA CLP 742,655 (524d)
- MAGALY DEL CARMEN ORELLANA PINO CLP 518,087 (143d)
- PEDRO JUAN BUGUENO TELLO CLP 304,640 (668d)
- ROMERO Y RIQUELME SPA CLP 240,975 (493d)
- NEWEN BOTANICUM SPA CLP 150,289 (698d)
- GERALDINE MORILLO CLP 145,950 (698d)

**Módulo Productos (rentabilidad real por SKU):**
- 9 SKU(s) con margen NEGATIVO (destruyen margen) ·
  impacto estimado CLP -1,639,629
- 3 SKU(s) en zona de riesgo (margen 0-10%, subvaluados)
- Sin costo cargado en tabla piso: 73 SKU(s) Chile ·
  9 SKU(s) Perú (no se puede calcular margen real — completar piso)
- Bajo precio piso propuesto: 86 SKU(s) Chile ·
  7 SKU(s) Perú
  - REVISAR: AV ALGAP 30 200 L (CL) margen -25.8%
  - REVISAR: AV PLUS MACRO FRUIT 20 L (CL) margen -5.8%
  - REVISAR: AV SILFORTE 200 L (CL) margen -16.4%
  - REVISAR: AV PLUS HIERRO 200 L (CL) margen -31.8%
  - REVISAR: AV PLUS MAGNESIO 200 L (CL) margen -24.9%
  - REVISAR: AV ROOT MAX 1 L (CL) margen -35.7%
  - REVISAR: AV BIOSOLARIS 1 L (CL) margen -47.1%
  - REVISAR: AV PLUS HIERRO 5 L (CL) margen -106.2%
  - REVISAR: AV AMIN SUGAR 1 L (CL) margen -189.6%

**Decisión sugerida:** priorizar revisión de precio/costo en los SKU con margen
negativo listados arriba; completar costo en tabla piso para los SKU sin costo
cargado (hoy no se puede saber si son rentables). Perú es best-effort —
validar con Javier antes de tomar decisiones de pricing basadas solo en esos
números (ver nota en update_avboard.py / compute_productos).

---

## Actualización 2026-10-01 13:21 — Corte 29/09/2026

**Chile ventas:** CLP 706,557,956 YTD · Cumpl 4m: 118.0%
**Perú ventas:** USD 534,102 YTD · Cumpl 5m: 67.6%
**CxC Chile:** CLP 113,697,828 total · +90d: CLP 23,647,064
**IEC Chile:** 106.7% global

**Alertas CxC:**
- NIVALDO ANTONIO FLORES EGAÑA CLP 5,318,824 (597d)
- TRANSACCIONES AGRICOLAS SPA CLP 3,856,957 (193d)
- AGRICOLA LOS QUILLAYES SPA CLP 2,813,517 (367d)
- AGRIC LOS SAUSALES LTDA CLP 2,523,276 (395d)
- AGROINSUMOS KULLIN SPA CLP 1,936,809 (176d)
- LOS PARRONALES DE CAMARICO S A CLP 1,877,820 (387d)
- COMERCIAL COPELEC S.A. CLP 1,307,077 (135d)
- SOC AGRICOLA VIENTO NORTE LTDA CLP 961,996 (326d)
- AGRICOLA HIJUELA SAN JOSE DE PIRQUE SPA CLP 948,192 (408d)
- VICENTE ADAN LAGOS SALDANA CLP 742,655 (524d)
- MAGALY DEL CARMEN ORELLANA PINO CLP 518,087 (143d)
- PEDRO JUAN BUGUENO TELLO CLP 304,640 (668d)
- ROMERO Y RIQUELME SPA CLP 240,975 (493d)
- NEWEN BOTANICUM SPA CLP 150,289 (698d)
- GERALDINE MORILLO CLP 145,950 (698d)

**Módulo Productos (rentabilidad real por SKU):**
- 11 SKU(s) con margen NEGATIVO (destruyen margen) ·
  impacto estimado CLP -2,339,112
- 2 SKU(s) en zona de riesgo (margen 0-10%, subvaluados)
- Sin costo cargado en tabla piso: 77 SKU(s) Chile ·
  9 SKU(s) Perú (no se puede calcular margen real — completar piso)
- Bajo precio piso propuesto: 87 SKU(s) Chile ·
  8 SKU(s) Perú
  - REVISAR: AV PLUS MACRO FRUIT 20 L (CL) margen -10.0%
  - REVISAR: AV PLUS MAGNESIO 200 L (CL) margen -66.6%
  - REVISAR: AV ALGAP 30 200 L (CL) margen -25.8%
  - REVISAR: AV SILFORTE 200 L (CL) margen -16.4%
  - REVISAR: AV PLUS HIERRO 200 L (CL) margen -31.8%
  - REVISAR: AV PLUS ZINC 200 L (CL) margen -9.6%
  - REVISAR: AV ROOT MAX 1 L (CL) margen -22.5%
  - REVISAR: AV BIOSOLARIS 1 L (CL) margen -38.6%
  - REVISAR: AV PLUS HIERRO 5 L (CL) margen -106.2%
  - REVISAR: AV AMIN SUGAR 1 L (CL) margen -189.6%

**Decisión sugerida:** priorizar revisión de precio/costo en los SKU con margen
negativo listados arriba; completar costo en tabla piso para los SKU sin costo
cargado (hoy no se puede saber si son rentables). Perú es best-effort —
validar con Javier antes de tomar decisiones de pricing basadas solo en esos
números (ver nota en update_avboard.py / compute_productos).

---

## Actualización 2026-10-01 13:41 — Corte 29/09/2026

**Chile ventas:** CLP 706,557,956 YTD · Cumpl 4m: 118.0%
**Perú ventas:** USD 534,102 YTD · Cumpl 5m: 67.6%
**CxC Chile:** CLP 113,697,828 total · +90d: CLP 23,647,064
**IEC Chile:** 106.7% global

**Alertas CxC:**
- NIVALDO ANTONIO FLORES EGAÑA CLP 5,318,824 (597d)
- TRANSACCIONES AGRICOLAS SPA CLP 3,856,957 (193d)
- AGRICOLA LOS QUILLAYES SPA CLP 2,813,517 (367d)
- AGRIC LOS SAUSALES LTDA CLP 2,523,276 (395d)
- AGROINSUMOS KULLIN SPA CLP 1,936,809 (176d)
- LOS PARRONALES DE CAMARICO S A CLP 1,877,820 (387d)
- COMERCIAL COPELEC S.A. CLP 1,307,077 (135d)
- SOC AGRICOLA VIENTO NORTE LTDA CLP 961,996 (326d)
- AGRICOLA HIJUELA SAN JOSE DE PIRQUE SPA CLP 948,192 (408d)
- VICENTE ADAN LAGOS SALDANA CLP 742,655 (524d)
- MAGALY DEL CARMEN ORELLANA PINO CLP 518,087 (143d)
- PEDRO JUAN BUGUENO TELLO CLP 304,640 (668d)
- ROMERO Y RIQUELME SPA CLP 240,975 (493d)
- NEWEN BOTANICUM SPA CLP 150,289 (698d)
- GERALDINE MORILLO CLP 145,950 (698d)

**Módulo Productos (rentabilidad real por SKU):**
- 11 SKU(s) con margen NEGATIVO (destruyen margen) ·
  impacto estimado CLP -2,339,112
- 2 SKU(s) en zona de riesgo (margen 0-10%, subvaluados)
- Sin costo cargado en tabla piso: 77 SKU(s) Chile ·
  9 SKU(s) Perú (no se puede calcular margen real — completar piso)
- Bajo precio piso propuesto: 87 SKU(s) Chile ·
  8 SKU(s) Perú
  - REVISAR: AV PLUS MACRO FRUIT 20 L (CL) margen -10.0%
  - REVISAR: AV PLUS MAGNESIO 200 L (CL) margen -66.6%
  - REVISAR: AV ALGAP 30 200 L (CL) margen -25.8%
  - REVISAR: AV SILFORTE 200 L (CL) margen -16.4%
  - REVISAR: AV PLUS HIERRO 200 L (CL) margen -31.8%
  - REVISAR: AV PLUS ZINC 200 L (CL) margen -9.6%
  - REVISAR: AV ROOT MAX 1 L (CL) margen -22.5%
  - REVISAR: AV BIOSOLARIS 1 L (CL) margen -38.6%
  - REVISAR: AV PLUS HIERRO 5 L (CL) margen -106.2%
  - REVISAR: AV AMIN SUGAR 1 L (CL) margen -189.6%

**Decisión sugerida:** priorizar revisión de precio/costo en los SKU con margen
negativo listados arriba; completar costo en tabla piso para los SKU sin costo
cargado (hoy no se puede saber si son rentables). Perú es best-effort —
validar con Javier antes de tomar decisiones de pricing basadas solo en esos
números (ver nota en update_avboard.py / compute_productos).

---

## Actualización 2026-10-28 09:11 — Corte 26/10/2026

**Chile ventas:** CLP 796,023,833 YTD · Cumpl 4m: 126.1%
**Perú ventas:** USD 717,027 YTD · Cumpl 5m: 76.1%
**CxC Chile:** CLP 113,697,828 total · +90d: CLP 23,647,064
**IEC Chile:** 106.7% global

**Alertas CxC:**
- NIVALDO ANTONIO FLORES EGAÑA CLP 5,318,824 (597d)
- TRANSACCIONES AGRICOLAS SPA CLP 3,856,957 (193d)
- AGRICOLA LOS QUILLAYES SPA CLP 2,813,517 (367d)
- AGRIC LOS SAUSALES LTDA CLP 2,523,276 (395d)
- AGROINSUMOS KULLIN SPA CLP 1,936,809 (176d)
- LOS PARRONALES DE CAMARICO S A CLP 1,877,820 (387d)
- COMERCIAL COPELEC S.A. CLP 1,307,077 (135d)
- SOC AGRICOLA VIENTO NORTE LTDA CLP 961,996 (326d)
- AGRICOLA HIJUELA SAN JOSE DE PIRQUE SPA CLP 948,192 (408d)
- VICENTE ADAN LAGOS SALDANA CLP 742,655 (524d)
- MAGALY DEL CARMEN ORELLANA PINO CLP 518,087 (143d)
- PEDRO JUAN BUGUENO TELLO CLP 304,640 (668d)
- ROMERO Y RIQUELME SPA CLP 240,975 (493d)
- NEWEN BOTANICUM SPA CLP 150,289 (698d)
- GERALDINE MORILLO CLP 145,950 (698d)

**Módulo Productos (rentabilidad real por SKU):**
- 0 SKU(s) con margen NEGATIVO (destruyen margen) ·
  impacto estimado CLP 0
- 0 SKU(s) en zona de riesgo (margen 0-10%, subvaluados)
- Sin costo cargado en tabla piso: 187 SKU(s) Chile ·
  50 SKU(s) Perú (no se puede calcular margen real — completar piso)
- Bajo precio piso propuesto: 0 SKU(s) Chile ·
  0 SKU(s) Perú


**Decisión sugerida:** priorizar revisión de precio/costo en los SKU con margen
negativo listados arriba; completar costo en tabla piso para los SKU sin costo
cargado (hoy no se puede saber si son rentables). Perú es best-effort —
validar con Javier antes de tomar decisiones de pricing basadas solo en esos
números (ver nota en update_avboard.py / compute_productos).

---

## Actualización 2026-10-28 16:52 — Corte 26/10/2026

**Chile ventas:** CLP 796,023,833 YTD · Cumpl 4m: 126.1%
**Perú ventas:** USD 717,027 YTD · Cumpl 5m: 76.1%
**CxC Chile:** CLP 113,697,828 total · +90d: CLP 23,647,064
**IEC Chile:** 106.7% global

**Alertas CxC:**
- NIVALDO ANTONIO FLORES EGAÑA CLP 5,318,824 (597d)
- TRANSACCIONES AGRICOLAS SPA CLP 3,856,957 (193d)
- AGRICOLA LOS QUILLAYES SPA CLP 2,813,517 (367d)
- AGRIC LOS SAUSALES LTDA CLP 2,523,276 (395d)
- AGROINSUMOS KULLIN SPA CLP 1,936,809 (176d)
- LOS PARRONALES DE CAMARICO S A CLP 1,877,820 (387d)
- COMERCIAL COPELEC S.A. CLP 1,307,077 (135d)
- SOC AGRICOLA VIENTO NORTE LTDA CLP 961,996 (326d)
- AGRICOLA HIJUELA SAN JOSE DE PIRQUE SPA CLP 948,192 (408d)
- VICENTE ADAN LAGOS SALDANA CLP 742,655 (524d)
- MAGALY DEL CARMEN ORELLANA PINO CLP 518,087 (143d)
- PEDRO JUAN BUGUENO TELLO CLP 304,640 (668d)
- ROMERO Y RIQUELME SPA CLP 240,975 (493d)
- NEWEN BOTANICUM SPA CLP 150,289 (698d)
- GERALDINE MORILLO CLP 145,950 (698d)

**Módulo Productos (rentabilidad real por SKU):**
- 0 SKU(s) con margen NEGATIVO (destruyen margen) ·
  impacto estimado CLP 0
- 0 SKU(s) en zona de riesgo (margen 0-10%, subvaluados)
- Sin costo cargado en tabla piso: 187 SKU(s) Chile ·
  50 SKU(s) Perú (no se puede calcular margen real — completar piso)
- Bajo precio piso propuesto: 0 SKU(s) Chile ·
  0 SKU(s) Perú


**Decisión sugerida:** priorizar revisión de precio/costo en los SKU con margen
negativo listados arriba; completar costo en tabla piso para los SKU sin costo
cargado (hoy no se puede saber si son rentables). Perú es best-effort —
validar con Javier antes de tomar decisiones de pricing basadas solo en esos
números (ver nota en update_avboard.py / compute_productos).

---

## Actualización 2026-10-29 12:46 — Corte 26/10/2026

**Chile ventas:** CLP 796,023,833 YTD · Cumpl 4m: 126.1%
**Perú ventas:** USD 717,027 YTD · Cumpl 5m: 76.1%
**CxC Chile:** CLP 113,697,828 total · +90d: CLP 23,647,064
**IEC Chile:** 106.7% global

**Alertas CxC:**
- NIVALDO ANTONIO FLORES EGAÑA CLP 5,318,824 (597d)
- TRANSACCIONES AGRICOLAS SPA CLP 3,856,957 (193d)
- AGRICOLA LOS QUILLAYES SPA CLP 2,813,517 (367d)
- AGRIC LOS SAUSALES LTDA CLP 2,523,276 (395d)
- AGROINSUMOS KULLIN SPA CLP 1,936,809 (176d)
- LOS PARRONALES DE CAMARICO S A CLP 1,877,820 (387d)
- COMERCIAL COPELEC S.A. CLP 1,307,077 (135d)
- SOC AGRICOLA VIENTO NORTE LTDA CLP 961,996 (326d)
- AGRICOLA HIJUELA SAN JOSE DE PIRQUE SPA CLP 948,192 (408d)
- VICENTE ADAN LAGOS SALDANA CLP 742,655 (524d)
- MAGALY DEL CARMEN ORELLANA PINO CLP 518,087 (143d)
- PEDRO JUAN BUGUENO TELLO CLP 304,640 (668d)
- ROMERO Y RIQUELME SPA CLP 240,975 (493d)
- NEWEN BOTANICUM SPA CLP 150,289 (698d)
- GERALDINE MORILLO CLP 145,950 (698d)

**Módulo Productos (rentabilidad real por SKU):**
- 0 SKU(s) con margen NEGATIVO (destruyen margen) ·
  impacto estimado CLP 0
- 0 SKU(s) en zona de riesgo (margen 0-10%, subvaluados)
- Sin costo cargado en tabla piso: 187 SKU(s) Chile ·
  50 SKU(s) Perú (no se puede calcular margen real — completar piso)
- Bajo precio piso propuesto: 0 SKU(s) Chile ·
  0 SKU(s) Perú


**Decisión sugerida:** priorizar revisión de precio/costo en los SKU con margen
negativo listados arriba; completar costo en tabla piso para los SKU sin costo
cargado (hoy no se puede saber si son rentables). Perú es best-effort —
validar con Javier antes de tomar decisiones de pricing basadas solo en esos
números (ver nota en update_avboard.py / compute_productos).

---

## Actualización 2026-11-02 09:13 — Corte 26/10/2026

**Chile ventas:** CLP 796,023,833 YTD · Cumpl 4m: 126.1%
**Perú ventas:** USD 717,027 YTD · Cumpl 5m: 76.1%
**CxC Chile:** CLP 103,782,926 total · +90d: CLP 3,650,208
**IEC Chile:** 106.7% global

**Alertas CxC:**
- COMERCIAL COPELEC S.A. CLP 1,307,077 (121d)
- RAMADA DE CAMPOS SPA CLP 1,286,093 (106d)
- AGROINSUMOS KULLIN SPA CLP 538,951 (140d)
- MAGALY DEL CARMEN ORELLANA PINO CLP 518,087 (129d)

**Módulo Productos (rentabilidad real por SKU):**
- 0 SKU(s) con margen NEGATIVO (destruyen margen) ·
  impacto estimado CLP 0
- 0 SKU(s) en zona de riesgo (margen 0-10%, subvaluados)
- Sin costo cargado en tabla piso: 187 SKU(s) Chile ·
  50 SKU(s) Perú (no se puede calcular margen real — completar piso)
- Bajo precio piso propuesto: 0 SKU(s) Chile ·
  0 SKU(s) Perú


**Decisión sugerida:** priorizar revisión de precio/costo en los SKU con margen
negativo listados arriba; completar costo en tabla piso para los SKU sin costo
cargado (hoy no se puede saber si son rentables). Perú es best-effort —
validar con Javier antes de tomar decisiones de pricing basadas solo en esos
números (ver nota en update_avboard.py / compute_productos).

---

## Actualización 2026-11-02 09:14 — Corte 26/10/2026

**Chile ventas:** CLP 796,023,833 YTD · Cumpl 4m: 126.1%
**Perú ventas:** USD 717,027 YTD · Cumpl 5m: 76.1%
**CxC Chile:** CLP 103,782,926 total · +90d: CLP 3,650,208
**IEC Chile:** 106.7% global

**Alertas CxC:**
- COMERCIAL COPELEC S.A. CLP 1,307,077 (121d)
- RAMADA DE CAMPOS SPA CLP 1,286,093 (106d)
- AGROINSUMOS KULLIN SPA CLP 538,951 (140d)
- MAGALY DEL CARMEN ORELLANA PINO CLP 518,087 (129d)

**Módulo Productos (rentabilidad real por SKU):**
- 0 SKU(s) con margen NEGATIVO (destruyen margen) ·
  impacto estimado CLP 0
- 0 SKU(s) en zona de riesgo (margen 0-10%, subvaluados)
- Sin costo cargado en tabla piso: 187 SKU(s) Chile ·
  50 SKU(s) Perú (no se puede calcular margen real — completar piso)
- Bajo precio piso propuesto: 0 SKU(s) Chile ·
  0 SKU(s) Perú


**Decisión sugerida:** priorizar revisión de precio/costo en los SKU con margen
negativo listados arriba; completar costo en tabla piso para los SKU sin costo
cargado (hoy no se puede saber si son rentables). Perú es best-effort —
validar con Javier antes de tomar decisiones de pricing basadas solo en esos
números (ver nota en update_avboard.py / compute_productos).

---

## Actualización 2026-11-02 09:15 — Corte 31/10/2026

**Chile ventas:** CLP 801,481,538 YTD · Cumpl 4m: 124.2%
**Perú ventas:** USD 717,027 YTD · Cumpl 5m: 76.1%
**CxC Chile:** CLP 103,782,926 total · +90d: CLP 3,650,208
**IEC Chile:** 106.7% global

**Alertas CxC:**
- COMERCIAL COPELEC S.A. CLP 1,307,077 (121d)
- RAMADA DE CAMPOS SPA CLP 1,286,093 (106d)
- AGROINSUMOS KULLIN SPA CLP 538,951 (140d)
- MAGALY DEL CARMEN ORELLANA PINO CLP 518,087 (129d)

**Módulo Productos (rentabilidad real por SKU):**
- 0 SKU(s) con margen NEGATIVO (destruyen margen) ·
  impacto estimado CLP 0
- 0 SKU(s) en zona de riesgo (margen 0-10%, subvaluados)
- Sin costo cargado en tabla piso: 189 SKU(s) Chile ·
  50 SKU(s) Perú (no se puede calcular margen real — completar piso)
- Bajo precio piso propuesto: 0 SKU(s) Chile ·
  0 SKU(s) Perú


**Decisión sugerida:** priorizar revisión de precio/costo en los SKU con margen
negativo listados arriba; completar costo en tabla piso para los SKU sin costo
cargado (hoy no se puede saber si son rentables). Perú es best-effort —
validar con Javier antes de tomar decisiones de pricing basadas solo en esos
números (ver nota en update_avboard.py / compute_productos).

---

---

## Actualización 2026-11-02 · Pipeline Oct 31 + Panel Perú Octubre

### KPIs actualizados
| Indicador | Anterior | Actual | Δ |
|-----------|----------|--------|---|
| Chile YTD | CLP 796.0M | CLP 801.5M | +5.5M (oct 31 vs oct 27) |
| Chile % ppto | 118.4% | 124.2% | +5.8pp |
| Perú YTD | USD 717K | USD 717K | sin cambio |
| CxC Perú | USD 131K · 49 docs | USD 173K · 55 docs | +USD 42K docs adicionales |
| CxC corte | 19/10 | 27/10 | actualizado |

### Nuevo panel creado: Panel_Peru_Oct2026.html
4 cuadros ejecutivos para directorio basados en Informe Consolidado Perú Directorio Oct-2026.pdf:
1. **Posición financiera consolidada**: CxC $188K, CxP $450K, brecha $262K, ratio 6.3 meses
2. **Análisis ventas oct 2026**: AgroVeca $27K vs AV Latam $46K; top vendedores y clientes
3. **Cuentas por pagar**: Marrone Bio $192K + Rizobacter $73K + adicionales $150K
4. **Comparativo mensual grupo**: Chile vs Perú % cumplimiento mes a mes

### Correcciones técnicas inbox_detector.py
- Se agrega detección de "Libro Ventas AGLM AL DD-MM" (nuevo formato oct 2026)
- Se agrega detección de "AGROVECA PERU- AV LATAM - CUENTAS POR COBRAR" (nuevo formato CxC Perú)

## Actualización 2026-11-02 11:34 — Corte 31/10/2026

**Chile ventas:** CLP 801,481,538 YTD · Cumpl 4m: 124.2%
**Perú ventas:** USD 717,027 YTD · Cumpl 5m: 76.1%
**CxC Chile:** CLP 103,782,926 total · +90d: CLP 3,650,208
**IEC Chile:** 106.7% global

**Alertas CxC:**
- COMERCIAL COPELEC S.A. CLP 1,307,077 (121d)
- RAMADA DE CAMPOS SPA CLP 1,286,093 (106d)
- AGROINSUMOS KULLIN SPA CLP 538,951 (140d)
- MAGALY DEL CARMEN ORELLANA PINO CLP 518,087 (129d)

**Módulo Productos (rentabilidad real por SKU):**
- 0 SKU(s) con margen NEGATIVO (destruyen margen) ·
  impacto estimado CLP 0
- 0 SKU(s) en zona de riesgo (margen 0-10%, subvaluados)
- Sin costo cargado en tabla piso: 189 SKU(s) Chile ·
  50 SKU(s) Perú (no se puede calcular margen real — completar piso)
- Bajo precio piso propuesto: 0 SKU(s) Chile ·
  0 SKU(s) Perú


**Decisión sugerida:** priorizar revisión de precio/costo en los SKU con margen
negativo listados arriba; completar costo en tabla piso para los SKU sin costo
cargado (hoy no se puede saber si son rentables). Perú es best-effort —
validar con Javier antes de tomar decisiones de pricing basadas solo en esos
números (ver nota en update_avboard.py / compute_productos).

---

## Actualización 2026-11-02 11:40 — Corte 31/10/2026

**Chile ventas:** CLP 801,481,538 YTD · Cumpl 4m: 124.2%
**Perú ventas:** USD 717,027 YTD · Cumpl 5m: 76.1%
**CxC Chile:** CLP 103,782,926 total · +90d: CLP 3,650,208
**IEC Chile:** 106.7% global

**Alertas CxC:**
- COMERCIAL COPELEC S.A. CLP 1,307,077 (121d)
- RAMADA DE CAMPOS SPA CLP 1,286,093 (106d)
- AGROINSUMOS KULLIN SPA CLP 538,951 (140d)
- MAGALY DEL CARMEN ORELLANA PINO CLP 518,087 (129d)

**Módulo Productos (rentabilidad real por SKU):**
- 0 SKU(s) con margen NEGATIVO (destruyen margen) ·
  impacto estimado CLP 0
- 0 SKU(s) en zona de riesgo (margen 0-10%, subvaluados)
- Sin costo cargado en tabla piso: 189 SKU(s) Chile ·
  50 SKU(s) Perú (no se puede calcular margen real — completar piso)
- Bajo precio piso propuesto: 0 SKU(s) Chile ·
  0 SKU(s) Perú


**Decisión sugerida:** priorizar revisión de precio/costo en los SKU con margen
negativo listados arriba; completar costo en tabla piso para los SKU sin costo
cargado (hoy no se puede saber si son rentables). Perú es best-effort —
validar con Javier antes de tomar decisiones de pricing basadas solo en esos
números (ver nota en update_avboard.py / compute_productos).

---

## Actualización 2026-11-18 10:39 — Corte 11/11/2026

**Chile ventas:** CLP 841,523,647 YTD · Cumpl 4m: 124.2%
**Perú ventas:** USD 757,408 YTD · Cumpl 5m: 68.8%
**CxC Chile:** CLP 80,041,022 total · +90d: CLP 0
**IEC Chile:** 107.1% global

**Alertas CxC:**


**Módulo Productos (rentabilidad real por SKU):**
- 0 SKU(s) con margen NEGATIVO (destruyen margen) ·
  impacto estimado CLP 0
- 0 SKU(s) en zona de riesgo (margen 0-10%, subvaluados)
- Sin costo cargado en tabla piso: 190 SKU(s) Chile ·
  53 SKU(s) Perú (no se puede calcular margen real — completar piso)
- Bajo precio piso propuesto: 0 SKU(s) Chile ·
  0 SKU(s) Perú


**Decisión sugerida:** priorizar revisión de precio/costo en los SKU con margen
negativo listados arriba; completar costo en tabla piso para los SKU sin costo
cargado (hoy no se puede saber si son rentables). Perú es best-effort —
validar con Javier antes de tomar decisiones de pricing basadas solo en esos
números (ver nota en update_avboard.py / compute_productos).

---

## Actualización 2026-11-18 10:46 — Corte 11/11/2026

**Chile ventas:** CLP 841,523,647 YTD · Cumpl 4m: 124.2%
**Perú ventas:** USD 757,408 YTD · Cumpl 5m: 68.8%
**CxC Chile:** CLP 80,041,022 total · +90d: CLP 0
**IEC Chile:** 107.1% global

**Alertas CxC:**


**Módulo Productos (rentabilidad real por SKU):**
- 0 SKU(s) con margen NEGATIVO (destruyen margen) ·
  impacto estimado CLP 0
- 0 SKU(s) en zona de riesgo (margen 0-10%, subvaluados)
- Sin costo cargado en tabla piso: 190 SKU(s) Chile ·
  53 SKU(s) Perú (no se puede calcular margen real — completar piso)
- Bajo precio piso propuesto: 0 SKU(s) Chile ·
  0 SKU(s) Perú


**Decisión sugerida:** priorizar revisión de precio/costo en los SKU con margen
negativo listados arriba; completar costo en tabla piso para los SKU sin costo
cargado (hoy no se puede saber si son rentables). Perú es best-effort —
validar con Javier antes de tomar decisiones de pricing basadas solo en esos
números (ver nota en update_avboard.py / compute_productos).

---

## Actualización 2026-11-18 10:46 — Corte 11/11/2026

**Chile ventas:** CLP 841,523,647 YTD · Cumpl 4m: 124.2%
**Perú ventas:** USD 757,408 YTD · Cumpl 5m: 68.8%
**CxC Chile:** CLP 80,041,022 total · +90d: CLP 0
**IEC Chile:** 107.1% global

**Alertas CxC:**


**Módulo Productos (rentabilidad real por SKU):**
- 0 SKU(s) con margen NEGATIVO (destruyen margen) ·
  impacto estimado CLP 0
- 0 SKU(s) en zona de riesgo (margen 0-10%, subvaluados)
- Sin costo cargado en tabla piso: 190 SKU(s) Chile ·
  53 SKU(s) Perú (no se puede calcular margen real — completar piso)
- Bajo precio piso propuesto: 0 SKU(s) Chile ·
  0 SKU(s) Perú


**Decisión sugerida:** priorizar revisión de precio/costo en los SKU con margen
negativo listados arriba; completar costo en tabla piso para los SKU sin costo
cargado (hoy no se puede saber si son rentables). Perú es best-effort —
validar con Javier antes de tomar decisiones de pricing basadas solo en esos
números (ver nota en update_avboard.py / compute_productos).

---

## Actualización 2026-11-23 12:44 — Corte 17/11/2026

**Chile ventas:** CLP 853,333,167 YTD · Cumpl 4m: 124.2%
**Perú ventas:** USD 763,622 YTD · Cumpl 5m: 69.4%
**CxC Chile:** CLP 242,267,762 total · +90d: CLP 39,984,154
**IEC Chile:** 107.4% global

**Alertas CxC:**
- AGRICOLA SEMINARIO LIMITADA CLP 39,367,734 (112d)
- AGRICOLA MARIO ALEJANDRO VIDAL NUNEZ EIRL CLP 408,170 (104d)
- AGRICOLA SANTA ANDREA LIMITADA CLP 208,250 (109d)

**Módulo Productos (rentabilidad real por SKU):**
- 0 SKU(s) con margen NEGATIVO (destruyen margen) ·
  impacto estimado CLP 0
- 0 SKU(s) en zona de riesgo (margen 0-10%, subvaluados)
- Sin costo cargado en tabla piso: 190 SKU(s) Chile ·
  55 SKU(s) Perú (no se puede calcular margen real — completar piso)
- Bajo precio piso propuesto: 0 SKU(s) Chile ·
  0 SKU(s) Perú


**Decisión sugerida:** priorizar revisión de precio/costo en los SKU con margen
negativo listados arriba; completar costo en tabla piso para los SKU sin costo
cargado (hoy no se puede saber si son rentables). Perú es best-effort —
validar con Javier antes de tomar decisiones de pricing basadas solo en esos
números (ver nota en update_avboard.py / compute_productos).

---

## Actualización 2026-12-13 11:56 — Corte 17/11/2026

**Chile ventas:** CLP 853,333,167 YTD · Cumpl 4m: 124.2%
**Perú ventas:** USD 803,132 YTD · Cumpl 5m: 66.3%
**CxC Chile:** CLP 242,267,762 total · +90d: CLP 39,984,154
**IEC Chile:** 107.4% global

**Alertas CxC:**
- AGRICOLA SEMINARIO LIMITADA CLP 39,367,734 (112d)
- AGRICOLA MARIO ALEJANDRO VIDAL NUNEZ EIRL CLP 408,170 (104d)
- AGRICOLA SANTA ANDREA LIMITADA CLP 208,250 (109d)

**Módulo Productos (rentabilidad real por SKU):**
- 0 SKU(s) con margen NEGATIVO (destruyen margen) ·
  impacto estimado CLP 0
- 0 SKU(s) en zona de riesgo (margen 0-10%, subvaluados)
- Sin costo cargado en tabla piso: 190 SKU(s) Chile ·
  56 SKU(s) Perú (no se puede calcular margen real — completar piso)
- Bajo precio piso propuesto: 0 SKU(s) Chile ·
  0 SKU(s) Perú


**Decisión sugerida:** priorizar revisión de precio/costo en los SKU con margen
negativo listados arriba; completar costo en tabla piso para los SKU sin costo
cargado (hoy no se puede saber si son rentables). Perú es best-effort —
validar con Javier antes de tomar decisiones de pricing basadas solo en esos
números (ver nota en update_avboard.py / compute_productos).

---

## Actualización 2026-12-14 09:55 — Corte 13/12/2026

**Chile ventas:** CLP 890,672,885 YTD · Cumpl 4m: 124.2%
**Perú ventas:** USD 803,132 YTD · Cumpl 5m: 66.3%
**CxC Chile:** CLP 242,267,762 total · +90d: CLP 39,984,154
**IEC Chile:** 106.8% global

**Alertas CxC:**
- AGRICOLA SEMINARIO LIMITADA CLP 39,367,734 (112d)
- AGRICOLA MARIO ALEJANDRO VIDAL NUNEZ EIRL CLP 408,170 (104d)
- AGRICOLA SANTA ANDREA LIMITADA CLP 208,250 (109d)

**Módulo Productos (rentabilidad real por SKU):**
- 0 SKU(s) con margen NEGATIVO (destruyen margen) ·
  impacto estimado CLP 0
- 0 SKU(s) en zona de riesgo (margen 0-10%, subvaluados)
- Sin costo cargado en tabla piso: 192 SKU(s) Chile ·
  56 SKU(s) Perú (no se puede calcular margen real — completar piso)
- Bajo precio piso propuesto: 0 SKU(s) Chile ·
  0 SKU(s) Perú


**Decisión sugerida:** priorizar revisión de precio/costo en los SKU con margen
negativo listados arriba; completar costo en tabla piso para los SKU sin costo
cargado (hoy no se puede saber si son rentables). Perú es best-effort —
validar con Javier antes de tomar decisiones de pricing basadas solo en esos
números (ver nota en update_avboard.py / compute_productos).

---

## Actualización 2026-12-14 10:19 — Corte 13/12/2026

**Chile ventas:** CLP 890,672,885 YTD · Cumpl 4m: 124.2%
**Perú ventas:** USD 803,132 YTD · Cumpl 5m: 66.3%
**CxC Chile:** CLP 242,267,762 total · +90d: CLP 39,984,154
**IEC Chile:** 106.8% global

**Alertas CxC:**
- AGRICOLA SEMINARIO LIMITADA CLP 39,367,734 (112d)
- AGRICOLA MARIO ALEJANDRO VIDAL NUNEZ EIRL CLP 408,170 (104d)
- AGRICOLA SANTA ANDREA LIMITADA CLP 208,250 (109d)

**Módulo Productos (rentabilidad real por SKU):**
- 0 SKU(s) con margen NEGATIVO (destruyen margen) ·
  impacto estimado CLP 0
- 0 SKU(s) en zona de riesgo (margen 0-10%, subvaluados)
- Sin costo cargado en tabla piso: 192 SKU(s) Chile ·
  56 SKU(s) Perú (no se puede calcular margen real — completar piso)
- Bajo precio piso propuesto: 0 SKU(s) Chile ·
  0 SKU(s) Perú


**Decisión sugerida:** priorizar revisión de precio/costo en los SKU con margen
negativo listados arriba; completar costo en tabla piso para los SKU sin costo
cargado (hoy no se puede saber si son rentables). Perú es best-effort —
validar con Javier antes de tomar decisiones de pricing basadas solo en esos
números (ver nota en update_avboard.py / compute_productos).

---

## Actualización 2026-12-14 18:05 — Corte 13/12/2026

**Chile ventas:** CLP 890,672,885 YTD · Cumpl 4m: 124.2%
**Perú ventas:** USD 803,132 YTD · Cumpl 5m: 66.3%
**CxC Chile:** CLP 242,267,762 total · +90d: CLP 39,984,154
**IEC Chile:** 106.8% global

**Alertas CxC:**
- AGRICOLA SEMINARIO LIMITADA CLP 39,367,734 (112d)
- AGRICOLA MARIO ALEJANDRO VIDAL NUNEZ EIRL CLP 408,170 (104d)
- AGRICOLA SANTA ANDREA LIMITADA CLP 208,250 (109d)

**Módulo Productos (rentabilidad real por SKU):**
- 0 SKU(s) con margen NEGATIVO (destruyen margen) ·
  impacto estimado CLP 0
- 0 SKU(s) en zona de riesgo (margen 0-10%, subvaluados)
- Sin costo cargado en tabla piso: 192 SKU(s) Chile ·
  56 SKU(s) Perú (no se puede calcular margen real — completar piso)
- Bajo precio piso propuesto: 0 SKU(s) Chile ·
  0 SKU(s) Perú


**Decisión sugerida:** priorizar revisión de precio/costo en los SKU con margen
negativo listados arriba; completar costo en tabla piso para los SKU sin costo
cargado (hoy no se puede saber si son rentables). Perú es best-effort —
validar con Javier antes de tomar decisiones de pricing basadas solo en esos
números (ver nota en update_avboard.py / compute_productos).

---
