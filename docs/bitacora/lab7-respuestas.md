# Laboratorio 7 · Respuestas · E054


## Parte B · C01 · Más sesiones no es más rendimiento
1. Con 1 sesión obtuve 4.6 llamadas/s y p95 288.6 ms; con 2 sesiones obtuve 8.1 llamadas/s y p95 320 ms; con 8 sesiones, conseguí 7.4 llamadas/s y p95 1688.0 ms (evidencias: `docs/bitacora/lab7/evidencia/casos/20261130T194940Z_C01_entender.txt`, `docs/bitacora/lab7/evidencia/casos/20261201T184906Z_C01_validar.txt`, `docs/bitacora/lab7/evidencia/casos/20261201T185000Z_C01_observar.txt`). Recomiendo 2 sesiones porque coincide con `CPU_COUNT=2`: mantiene el mayor throughput con latencia baja; con 8 no suben las llamadas/s y el p95 se dispara por cola.
2. Con 8 sesiones domina `resmgr:cpu quantum` con 246 muestras (71.9%), frente a 96 muestras ON CPU (28.1%), con AAS 8.2 sobre `CPU_COUNT=2` (evidencia: `docs/bitacora/lab7/evidencia/casos/20261201T184216Z_C01_diagnosticar.txt`). En Oracle Free significa que el Resource Manager limita la instancia a 2 CPU y las sesiones extra esperan turno de CPU, no hacen trabajo útil.
3. La ley de Little N=X·R se cumple como podemos ver  (evidencia: `docs/bitacora/lab7/evidencia/casos/20261201T185000Z_C01_observar.txt`): N1 = 4.6·0.2102 = 0.97 ≈ 1.0; N2 = 8.1·0.2440 = 1.98 ≈ 2.0; N8 = 7.4·1.0429 = 7.72 ≈ 7.7. La concurrencia efectiva coincide con las sesiones, pero en N8 esa concurrencia es principalmente cola.

## Parte C · C03 · Literales y análisis completos
1. Con literales obtuve 5056 hard parses, 4590 ms totales y 0.918 ms/ficha en 5000 llamadas, con 1296 cursores en shared pool (evidencias: `docs/bitacora/lab7/evidencia/casos/20261201T192336Z_C03_solucionar.txt`, `docs/bitacora/lab7/evidencia/casos/20261201T192401Z_C03_validar.txt`). Con variables de enlace (BIND): 31 hard parses, 320 ms y 0.064 ms/ficha, con 1 cursor. Con `CURSOR_SHARING=FORCE`: 31 hard parses, 400 ms y 0.08 ms/ficha; Oracle reescribió el literal como `:"SYS_B_0"` y quedó 1 SQL con 5000 ejecuciones (evidencia: `docs/bitacora/lab7/evidencia/casos/20261201T193721Z_C03_observar.txt`).
2. FORCE es un puente, no la solución: reduce hard parses reescribiendo literales, pero aplica a todos los literales de la sesión/PDB, puede quitar selectividad útil al optimizador y oculta el defecto de la aplicación. En `V$SQL` el DBA lo delata por `FORCE_MATCHING_SIGNATURE`: en mi diagnóstico una misma firma (14573098645096361820) tenía 820 SQL_ID distintos con 820 ejecuciones, señal de textos iguales salvo literales (evidencias: `docs/bitacora/lab7/evidencia/casos/20261201T192254Z_C03_diagnosticar.txt`, `docs/bitacora/lab7/evidencia/casos/20261201T193721Z_C03_observar.txt`).
## Parte C · C04 · El informe que se desborda a TEMP
1. El informe heredado tardó 4220 ms y escribió/leyó 5456 bloques de TEMP (42.6 MB), con política MANUAL. El área necesitaba 48 MB, pero solo usó aproximadamente 1 MB y ejecutó una pasada. El disparador `T6.C04_LEGADO` forzaba `WORKAREA_SIZE_POLICY=MANUAL` y `SORT_AREA_SIZE=1 MB`. Tras eliminarlo, el informe completo tardó 1330 ms y no usó TEMP; el TOP 100 tardó 190 ms (evidencias: `docs/bitacora/lab7/evidencia/casos/20261201T194608Z_C04_diagnosticar.txt`, `docs/bitacora/lab7/evidencia/casos/20261203T163004Z_C04_observar.txt`).
2. El TOP 100 cabe en memoria porque solo conserva las primeras 100 filas mediante una ordenación TOP-N, mientras que el informe completo debe ordenar el millón de pedidos. Por eso el TOP 100 quedó en estado `OPTIMAL`, sin TEMP, y fue mucho más rápido (190 ms frente a 4220 ms del informe heredado) (evidencia: `docs/bitacora/lab7/evidencia/casos/20261203T163004Z_C04_observar.txt`).

## Parte D · C07 · EXPLAIN PLAN frente al plan real
1. El predicado problemático del plan real fue `filter(TO_NUMBER("CODIGO_POSTAL")=:B1)`. La aplicación enviaba el código postal como número, pero la columna era texto; Oracle convirtió la columna para comparar y no pudo usar el índice `IX_T6_PED_CP`, por lo que hizo un `TABLE ACCESS FULL` (evidencia: `docs/bitacora/lab7/evidencia/casos/20261201T165426Z_C07_diagnosticar.txt`).
2. V1 realizó 5228 lecturas por búsqueda y tuvo p95 de 87.8 ms. V2 realizó 95 lecturas y tuvo p95 de 2.4 ms porque usó `INDEX RANGE SCAN` sobre `IX_T6_PED_CP` (evidencia: `docs/bitacora/lab7/evidencia/casos/20261201T165641Z_C07_validar.txt`). `EXPLAIN PLAN` no vio el problema porque no ejecuta la consulta ni conoce el tipo/valor real del bind; el plan real (`DISPLAY_CURSOR`) sí mostró la conversión implícita.

## Parte D · C08 · E-Rows frente a A-Rows
1. Antes del grupo de columnas, la estimación de clientes era 3 y las filas reales eran 56. En el plan, la primera separación aparece en la línea 3, `TABLE ACCESS BY INDEX ROWID BATCHED` sobre `CLIENTE`: E-Rows=3 frente a A-Rows=56. Después de crear las estadísticas extendidas, la estimación pasó a 50 y las filas reales siguieron siendo 56 (evidencias: `docs/bitacora/lab7/evidencia/casos/20261201T170102Z_C08_diagnosticar.txt`, `docs/bitacora/lab7/evidencia/casos/20261201T170123Z_C08_solucionar.txt`).
2. El optimizador multiplicaba las selectividades de `CIUDAD` y `COMUNIDAD` suponiendo que eran independientes. En realidad las columnas están correlacionadas; por eso subestimaba las combinaciones. El grupo de columnas `(CIUDAD, COMUNIDAD)` registra su distribución conjunta y mejora la estimación (evidencia: `docs/bitacora/lab7/evidencia/casos/20261201T170217Z_C08_observar.txt`).

## Parte E · C12 · Estadísticas obsoletas
1. Las estadísticas indicaban 100 filas, pero `CARRITO` tenía 200100 reales y estaba marcada como `STALE=YES`. Antes se usaba `NESTED LOOPS` y el informe hacía 212373 lecturas lógicas. Después de recoger estadísticas, pasó a `HASH JOIN` y bajó a 5907 lecturas (evidencias: `docs/bitacora/lab7/evidencia/casos/20261201T170520Z_C12_diagnosticar.txt`, `docs/bitacora/lab7/evidencia/casos/20261201T170644Z_C12_validar.txt`).
2. La tarea automática no lo habría arreglado a tiempo porque solo recoge estadísticas durante la ventana nocturna de mantenimiento; una carga a las 03:00 puede quedar obsoleta hasta la siguiente ventana. El proceso que realiza la carga debe ejecutar `DBMS_STATS.GATHER_TABLE_STATS` al terminar y comprobar `STALE_STATS`, `DBA_TAB_MODIFICATIONS` y E-Rows frente a A-Rows (evidencia: `docs/bitacora/lab7/evidencia/casos/20261201T170730Z_C12_observar.txt`).

## Parte E · C13 · El ciclo de estadísticas con red
1. Primero comprobé las modificaciones con `DBA_TAB_MODIFICATIONS` y vi `STALE=YES`. Después puse `PUBLISH=FALSE`, recogí estadísticas pendientes y las probé solo en mi sesión con `OPTIMIZER_USE_PENDING_STATISTICS=TRUE`; la estimación fue 185277, igual que las filas reales. Finalmente publiqué con `DBMS_STATS.PUBLISH_PENDING_STATS` y dejé `PUBLISH=TRUE`. El historial y cada paso se comprobaron con `DBA_TAB_PENDING_STATS`, `DBA_TAB_STATISTICS` y `DBA_TAB_STATS_HISTORY` (evidencias: `docs/bitacora/lab7/evidencia/casos/20261203T171202Z_C13_diagnosticar.txt`, `docs/bitacora/lab7/evidencia/casos/20261203T171321Z_C13_solucionar.txt`, `docs/bitacora/lab7/evidencia/casos/20261203T171346Z_C13_observar.txt`).
2. Al intentar recoger estadísticas con la tabla bloqueada obtuve `ORA-20005: object statistics are locked`. Se desbloquea con `DBMS_STATS.UNLOCK_TABLE_STATS`; si fuera imprescindible recogerlas manteniendo el bloqueo, se usaría `DBMS_STATS.GATHER_TABLE_STATS(..., force=>TRUE)` como decisión consciente (evidencia: `docs/bitacora/lab7/evidencia/casos/20261203T171346Z_C13_observar.txt`).

## Parte E · C14 · El índice invisible
1. Antes del índice, el panel hacía 5255 lecturas lógicas por apertura. Después hizo 118. Primero creé `IX_T6_C14_PEND` como INVISIBLE y lo probé solo en mi sesión con `OPTIMIZER_USE_INVISIBLE_INDEXES=TRUE`; la prueba usó `INDEX RANGE SCAN`. Después lo publiqué como VISIBLE (evidencias: `docs/bitacora/lab7/evidencia/casos/20261206T112748Z_C14_provocar.txt`, `docs/bitacora/lab7/evidencia/casos/20261206T112850Z_C14_validar.txt`).
2. El cambio de 20000 pedidos generó 10403 KB de redo tanto con el índice INVISIBLE como VISIBLE, frente a 9008 KB sin mantenerlo. Esto demuestra que INVISIBLE solo evita que el optimizador lo use; el índice sigue manteniéndose durante los DML y tiene el mismo coste de escritura (evidencia: `docs/bitacora/lab7/evidencia/casos/20261206T112854Z_C14_observar.txt`).

## Parte F · C17 · INC-604 con AWR, ASH y ADDM
1. Definí como SLI las búsquedas por segundo y el p95, con SLO de p95 < 20 ms. En la línea base V1, el p95 fue 154.8 ms entre las instantáneas AWR 38 y 39, por lo que incumplía. Con la misma carga, V2 bajó a 1.03 ms y cumplió el SLO. Las lecturas bajaron de 5261 a 108 por ejecución (evidencias: `docs/bitacora/lab7/evidencia/casos/20261206T113339Z_C17_entender.txt`, `docs/bitacora/lab7/evidencia/casos/20261206T114054Z_C17_validar.txt`, `docs/bitacora/lab7/evidencia/casos/20261206T114059Z_C17_observar.txt`).
2. ASH mostró el SQL de la web y esperas `ON CPU`/`resmgr:cpu quantum`; AWR identificó el SQL con más tiempo y ADDM cuantificó el SQL principal y la limitación de CPU. No podían explicar por sí solos que la causa concreta fuera la conversión implícita de tipos; eso se confirmó con el plan real y `filter(TO_NUMBER("CODIGO_POSTAL")=:B1)`. El único cambio fue desplegar `BUSCAR_CP_V2`, pasando el código postal como `VARCHAR2` mediante `TO_CHAR(:cp)`, sin cambiar índices ni estadísticas (evidencia: `docs/bitacora/lab7/evidencia/casos/20261206T113343Z_C17_diagnosticar.txt`).

## Parte F · C18 · SQL Plan Management
1. El lunes se utilizó el `PLAN_HASH_VALUE 1767728868`, con 194 lecturas por ejecución. El martes cambió al plan `2571571058`, con 5227 lecturas por ejecución. Tras cargar desde AWR la línea base aceptada, volvió el plan `1767728868` y bajó a 190 lecturas por ejecución (evidencias: `docs/bitacora/lab7/evidencia/casos/20261206T114653Z_C18_entender.txt`, `docs/bitacora/lab7/evidencia/casos/20261206T114745Z_C18_solucionar.txt`, `docs/bitacora/lab7/evidencia/casos/20261206T114815Z_C18_validar.txt`).
2. La evolución comparó el plan nuevo con el plan base y no aceptó el nuevo porque no superó el criterio de beneficio. La línea base protege el plan probado aunque las estadísticas del martes sigan sin histograma. Queda pendiente corregir la causa raíz: recoger estadísticas con un `METHOD_OPT` que conserve el histograma de `ESTADO` y revisar las preferencias para que la tarea nocturna no lo elimine (evidencia: `docs/bitacora/lab7/evidencia/casos/20261206T114817Z_C18_observar.txt`).

## Parte G · Incidente 1 · INC-605
- **Síntoma (con números):** CESTA tenía 204100 filas reales, pero sus estadísticas indicaban 100; estaba marcada como STALE=YES y el informe no elegía correctamente el join.
- **Playbook y pasos seguidos (herramientas y vistas):** PB-3 y RB-2; comprobé `t6 estad CESTA`, `DBA_TAB_STATISTICS` y `DBA_TAB_MODIFICATIONS`.
- **Causa raíz:** estadísticas obsoletas y bloqueadas (`STATT=ALL`), por lo que la tarea automática no podía recogerlas.
- **Arreglo aplicado (órdenes exactas) y por qué ese:** `DBMS_STATS.UNLOCK_TABLE_STATS`, `DBMS_STATS.GATHER_TABLE_STATS('T6','CESTA', no_invalidate=>FALSE)` y `DBMS_STATS.LOCK_TABLE_STATS`. Actualicé las estadísticas y volví a proteger la tabla de trabajo.
- **Verificación (archivo de evidencia con todo OK):** `docs/bitacora/lab7/evidencia/incidentes/20261206T115632Z_INC-605_verificar.txt`.
- **Prevención (qué evitaría que se repita):** comprobar `STALE_STATS` y desbloquear conscientemente antes de recoger; monitorizar tablas bloqueadas y documentar quién mantiene sus estadísticas.

## Parte G · Incidente 2 · INC-609
- **Síntoma (con números):** Los informes usaban áreas de trabajo manuales; el trigger imponía `SORT_AREA_SIZE=144 KB` en las sesiones nuevas de T6_APP.
- **Playbook y pasos seguidos (herramientas y vistas):** PB-4 y RB-1; comprobé `t6 memoria`, `V$SQL_WORKAREA` y el trigger de logon.
- **Causa raíz:** el trigger `T6.TRG_SESION_APLICACION` forzaba `WORKAREA_SIZE_POLICY=MANUAL`, aunque la PGA de la instancia tenía 512 MB.
- **Arreglo aplicado (órdenes exactas) y por qué ese:** `DROP TRIGGER t6.trg_sesion_aplicacion;`. Eliminé la configuración heredada para que las sesiones nuevas usaran la PGA automática.
- **Verificación (archivo de evidencia con todo OK):** `docs/bitacora/lab7/evidencia/incidentes/20261206T115742Z_INC-609_verificar.txt`.
- **Prevención (qué evitaría que se repita):** no limitar memoria de trabajo con triggers de logon; revisar triggers activos y `WORKAREA_SIZE_POLICY` antes de aumentar `PGA_AGGREGATE_TARGET`.

## Parte G · Incidente 3 · INC-610
- **Síntoma (con números):** Varias pantallas cambiaron de plan a la vez; `optimizer_index_cost_adj` estaba en 6800 en FREEPDB1 en vez de su valor por defecto 100.
- **Playbook y pasos seguidos (herramientas y vistas):** PB-3 y RB-1; comprobé `t6 salud`, `V$SYSTEM_PARAMETER` y `V$SPPARAMETER`.
- **Causa raíz:** un ajuste común guardado en el SPFILE de la PDB hacía que los índices parecieran demasiado caros.
- **Arreglo aplicado (órdenes exactas) y por qué ese:** `ALTER SYSTEM RESET optimizer_index_cost_adj SCOPE=BOTH` y `ALTER SYSTEM FLUSH SHARED_POOL`; eliminé el ajuste persistente y forcé nuevos planes.
- **Verificación (archivo de evidencia con todo OK):** `docs/bitacora/lab7/evidencia/incidentes/20261206T115937Z_INC-610_verificar.txt`.
- **Prevención (qué evitaría que se repita):** controlar cambios de parámetros con revisión, comparar `V$SYSTEM_PARAMETER`/`V$SPPARAMETER` y registrar cualquier cambio de configuración.

## Parte H · Reflexión
1. El cambio que aportó más mejora con menos riesgo fue aplicar la solución validada en cada caso y comprobarla con métricas antes y después. La decisión se basó en las evidencias de rendimiento, planes de ejecución, esperas y estadísticas, evitando cambios innecesarios.

2. No realicé ningún caso no evaluable adicional. Completé los diez casos evaluables indicados y los tres incidentes asignados.
