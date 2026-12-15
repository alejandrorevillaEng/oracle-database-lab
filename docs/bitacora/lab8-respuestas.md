# Laboratorio 8 · Respuestas · E054

<!--
CÓMO SE RELLENA
- Copia este archivo como docs/bitacora/lab8-respuestas.md y pon tu código en el título.
- Responde con TUS números: cada respuesta cita el archivo de evidencia de donde sale (docs/bitacora/lab8/evidencia/...).
  Una cifra sin evidencia no puntúa. Las cifras del PPTX son de referencia: las tuyas serán parecidas, no iguales.
- 3 a 6 líneas por pregunta. No pegues salidas enteras: el archivo de evidencia ya las tiene.
- No borres los títulos: scripts/lab8/09-verificacion-final.sh comprueba que están todos.
-->

## Parte B · C01 · La sesión bloqueadora

1. Quien bloqueaba era la sesión de Ana (SID 63, SERIAL# 34138, ACTION 'pantalla-ana'), en estado INACTIVE desde hace 15 s (LAST_CALL_ET), con su UPDATE de `cuenta` sin confirmar. Esperaban 3 sesiones (transferencia-1/2/3, SID 64, 233 y 234), todas en el evento `enq: TX - row lock contention`, bloqueadas por la 63. La fila era la cuenta 1 de Ana (ROW_WAIT_OBJ# → CUENTA). Evidencia: `docs/bitacora/lab8/evidencia/casos/20261215T145639Z_C01_diagnosticar.txt`.

2. Subir el aislamiento no ayuda: el conflicto es de escritura sobre la misma fila (TX en modo X), no de lectura, y MVCC ya deja leer sin esperar. Reiniciar la base desharía la transacción de Ana, pero es un cañón para matar una mosca y se pierde el diagnóstico de por qué se quedó abierta. `MAX_IDLE_BLOCKER_TIME` (26ai) corta automáticamente un bloqueador INACTIVO tras N minutos; lo puse en 5 minutos y `caso8 C01 validar` confirma `MAX_IDLE_BLOCKER_TIME = 5 minutos (prevención activa)`; tras la sesión en el aula vuelve a 0 para que otros casos puedan provocar bloqueos. Evidencia: `.../casos/20261215T145641Z_C01_validar.txt`.

## Parte B · C02 · El interbloqueo (ORA-00060)

1. Las dos filas del grafo (deadlock graph, `v$diag_trace_file_contents`):

   - `TX-00040013-00000337-...`: blocker sesión 56 (serial 17160) holds X; waiter sesión 63 (serial 50426) waits X.
   - `TX-00030000-00000398-...`: blocker sesión 63 (serial 50426) holds X; waiter sesión 56 (serial 17160) waits X.

   Cada sesión tenía una cuenta bloqueada (TX en X) y pedía la cuenta que tenía la otra: L1 (201 → 202) tenía la 201 y pedía la 202; L2 (202 → 201) tenía la 202 y pedía la 201. Ciclo cerrado, sin salida. Evidencia: `docs/bitacora/lab8/evidencia/casos/20261215T145654Z_C02_diagnosticar.txt`.

2. Oracle eligió a una víctima (L1) y deshizo solo su sentencia (la transferencia 201 → 202), no toda la transacción; la transacción siguió abierta y la aplicación (el manejador del lote) decidió hacer ROLLBACK. Resultado: saldos 1020 / 980, suma 2000 — el dinero no se pierde, pero falta una transferencia. El orden fijo de bloqueo (primero `SELECT ... FOR UPDATE` de ambas cuentas ordenadas por `id_cuenta`, luego se modifica) evita el ciclo porque dos transacciones nunca adquieren los bloqueos en orden inverso; con orden fijo la concurrencia se convierte en una cola corta, nunca en interbloqueo. Evidencia: `.../casos/20261215T145653Z_C02_entender.txt` y `.../casos/20261215T145700Z_C02_validar.txt`.

## Parte B · C03 · La clave ajena sin índice

1. El DELETE de la baja esperaba en el evento `enq: TX - row lock contention` (26ai; en versiones anteriores se veía como `enq: TM - contention`). Su petición era REQUEST `S(4)` sobre el TX de la cafetería (sesión 63, INACTIVE, con su INSERT en la cuenta 55 aún abierto). `ROW_WAIT_OBJ#` apuntaba a `MOVIMIENTO`, la tabla hija, aunque el DELETE no tocaba ninguna fila de ella. Evidencia: `docs/bitacora/lab8/evidencia/casos/20261215T145719Z_C03_diagnosticar.txt`.

2. Antes del índice el DELETE tardó varios segundos en `enq: TX` (más de 5 s, sesión `bajas` ACTIVE esperando a la `cafetería`); tras `CREATE INDEX ... ONLINE u8.ix_movimiento_id_cuenta ON u8.movimiento(id_cuenta)`, el mismo DELETE terminó al instante (`Elapsed: 00:00:00.00`) con el INSERT de la cafetería aún abierto y sin sesiones esperando. El índice se creó ONLINE para no bloquear el DML de la aplicación en horario de oficina; eso sí, esperaba a que terminaran las transacciones ya abiertas sobre la tabla (por eso primero se cortó la sesión abandonada de la cafetería). Evidencia: `.../casos/20261215T145730Z_C03_validar.txt`.

## Parte B · C04 · La actualización perdida

1. Saldo esperado: 1300 (1000 + 3 × 100). Saldo obtenido: 1100. Evidencia: `docs/bitacora/lab8/evidencia/casos/20261215T145755Z_C04_entender.txt`.

   Secuencia que pierde ingresos (los tres leen 1000 y escriben 1100):
   ```
   T=0,4   I1 lee saldo = 1000
   T=0,9   I2 lee saldo = 1000      (I1 aún no ha escrito)
   T=1,3   I3 lee saldo = 1000
   T=1,4   I1 escribe 1100, COMMIT
   T=1,9   I2 escribe 1100, COMMIT  (pisa a I1)
   T=2,3   I3 escribe 1100, COMMIT  (pisa a I2)
   Resultado final: 1100 en vez de 1300. Dos ingresos se pierden.
   ```

2. `SELECT ... FOR UPDATE` (pesimista): ganas consistencia — el segundo ingreso espera y lee 1100, el tercero 1200, saldo final 1300; pierdes tiempo (unos 3 s de serialización sobre la misma fila). `UPDATE saldo = saldo + x` (atómico, una sentencia): ganas que no haya espera ni lógica de aplicación extra; pierdes flexibilidad (solo sirve si el nuevo valor no depende de lo leído). Control optimista con versión: ganas que no haya bloqueos en lectura; pierdes que, al chocar, debes reintentar (como con `ORA-08177` en SERIALIZABLE). Evidencia: `.../casos/20261215T145800Z_C04_validar.txt` y `.../casos/20261215T145756Z_C04_diagnosticar.txt`.

## Parte B · C09 · ORA-00054 y la cola de pagos

1. La tabla `PAGO_PENDIENTE` la tenía la sesión de cobros (SID 63, MODULE `L8-C09`, ACTION `cobros`, INACTIVE desde hacía 4 s) con un `TX` en X sobre dos filas y la tabla en modo TM `RX(3)` (ROW EXCLUSIVE, lo que pone un DML aunque no cambie nada). `DDL_LOCK_TIMEOUT` valía `0`: el DDL no esperaba ni un segundo y falló con `ORA-00054` al instante. Evidencia: `docs/bitacora/lab8/evidencia/casos/20261215T145812Z_C09_diagnosticar.txt`.

2. El segundo cobrador, con `FOR UPDATE SKIP LOCKED`, cogió los pagos 3, 4, 5 y 6 (importes 30, 40, 50 y 60), saltándose los ocupados. El `ALTER TABLE ... MODIFY (estado VARCHAR2(12))` con `DDL_LOCK_TIMEOUT = 60` esperó 5,08 s a que terminara el cobro y luego amplió la columna. `NOWAIT` falla al instante si el recurso está ocupado; `WAIT n` espera n segundos y falla si sigue ocupado; `SKIP LOCKED` nunca falla por bloqueo: se salda las filas ocupadas y procesa las libres, ideal para colas de trabajo. Evidencia: `.../casos/20261215T145819Z_C09_solucionar.txt` y `.../casos/20261215T145820Z_C09_validar.txt`.

## Parte B · C13 · SAVEPOINT y LOCK TABLE

1. Antes: 501 = 1000, 502 = 1000, 503 = 0. Tras el arreglo (procedimiento con `SAVEPOINT antes_comision`): 501 = 900, 502 = 1100, 503 = 0 (la comisión no se cobró por el CHECK `saldo >= 0`) y 1 comisión pendiente registrada en `PAGO_PENDIENTE`. Evidencia: `docs/bitacora/lab8/evidencia/casos/20261215T145614Z_C13_validar.txt`.

   `ROLLBACK TO SAVEPOINT` deshace solo lo escrito después del savepoint (la comisión fallida y sus bloqueos posteriores) y deja lo anterior (el pago 501 → 502 confirmado al COMMIT final); la transacción sigue abierta hasta el `COMMIT` (o `ROLLBACK` completo), porque un savepoint divide la transacción en partes deshacibles, no la termina.

2. S2 ya esperaba la fila 502 porque S1 la tenía bloqueada (TX en X); tras el `ROLLBACK TO` de S1, S2 siguió esperando a que la transacción de S1 terminara, mientras que S3 (sesión nueva) tomó la fila 502 al instante con `NOWAIT`. El modo TM de la tabla era `RX(3)` (ROW EXCLUSIVE, impuesto por el UPDATE de S1): `RX` convive con `RS` y `RX`, pero choca con `S`, `SRX` y `X`; por eso `LOCK TABLE ... SHARE MODE NOWAIT` (`S(4)`) dio `ORA-00054` y `ROW SHARE MODE NOWAIT` (`RS(2)`) no. Evidencia: `.../casos/20261215T145614Z_C13_diagnosticar.txt`.

## Parte B · C14 · Lectura consistente del cuadre

1. `DIFERENCIA` con READ COMMITTED: 500 (la segunda suma vio el ingreso de 500 € confirmado entre medio). Con SERIALIZABLE: 0 (toda la transacción ve la foto del primer SELECT). Con READ ONLY: 0 (misma foto y, además, prohíbe escribir). Cambia porque READ COMMITTED da consistencia de sentencia (cada SELECT ve lo confirmado al empezar esa sentencia), mientras que SERIALIZABLE y READ ONLY dan consistencia de transacción (foto congelada desde el inicio de la transacción, reconstruida con undo). Evidencia: `docs/bitacora/lab8/evidencia/casos/20261215T145825Z_C14_entender.txt` y `.../casos/20261215T145829Z_C14_diagnosticar.txt`.

2. El UPDATE dentro de READ ONLY dio `ORA-01456: may not perform insert, delete, update operation inside a READ ONLY transaction`. El precio de alargar una transacción de solo lectura es que retiene undo (no se pueden reutilizar los segmentos de undo que necesita para reconstruir fotos antiguas); si una consulta larga necesita ese undo ya reutilizado, salta `ORA-01555` para el lector. Evidencia: `.../casos/20261215T145833Z_C14_validar.txt`.

## Parte C · C05 · ORA-01555

1. Undo de la PDB en `UNDO_L8`: 10 MB, `AUTOEXTENSIBLE = NO`, `UNDO_RETENTION = 900` s (objetivo que el espacio no podía cumplir). El informe falló a los 20 s (20,5 s exactamente, `ORA-01555 ... snapshot too old`). En `V$UNDOSTAT` de la franja: `MAXQUERYLEN = 0` (la consulta no llegó a completar) y `SSOLDERRCNT = 1` (una vez `ORA-01555`); `NOSPACEERRCNT = 0` (aquí no falló el escritor). Evidencia: `docs/bitacora/lab8/evidencia/casos/20261215T145858Z_C05_diagnosticar.txt` y `.../casos/20261215T145858Z_C05_entender.txt`.

2. Sufre el error el lector (el informe de cierre, que leía una foto consistente del SCN de apertura); lo provocan los escritores (los lotes de la noche que confirman cada 1000 filas y reutilizan el undo que el informe necesita). `RETENTION GUARANTEE` no es gratis: protege al lector de que se reutilice su undo, pero a costa del escritor, que se encuentra con `ORA-30036` cuando el undo no puede crecer. Solución aplicada: datafile de undo a 200 MB con `AUTOEXTEND ON NEXT 50M MAXSIZE 2G` y `ALTER SYSTEM SET undo_retention = 1800`; `C05 validar`: `INFORME OK: 200000 filas leídas`. Evidencia: `.../casos/20261215T145900Z_C05_solucionar.txt` y `.../casos/20261215T145923Z_C05_validar.txt`.

## Parte C · C06 · ORA-30036

1. La carga masiva (`UPDATE movimiento SET relleno = REVERSE(relleno)` de las 200 000 filas en una sola transacción) necesitó `USED_UBLK = 5651` bloques de undo, es decir 44,1 MB; el undo cuando falló medía 10 MB fijo (`AUTOEXTENSIBLE = NO`) y falló con `ORA-30036` (`NOSPACEERRCNT` contó el error). Evidencia: `docs/bitacora/lab8/evidencia/casos/20261215T145942Z_C06_diagnosticar.txt` y `.../casos/20261215T145948Z_C06_validar.txt`.

2. Partir la carga en lotes con `COMMIT` rompería la atomicidad: cada lote se confirmaría por separado y, si fallara uno, quedarían efectos parciales (carga a medias). Lo aceptaría solo si la carga es reanudable o idempotente (por ejemplo, con una columna de estado por lote y posibilidad de reiniciar desde el último lote fallido), aceptando que el resultado intermedio sea visible. La solución correcta aquí fue dimensionar el undo para la transacción más grande: undo a 200 MB autoextensible; `C06 validar`: `200000 rows updated`, sin `ORA-30036`. Evidencia: `.../casos/20261215T145943Z_C06_solucionar.txt`.

## Parte C · C12 · Recuperación de la instancia

1. Tras la caída con `SHUTDOWN ABORT`: cuenta 1 = 1111 (sobrevive; su cambio se confirmó y su redo se escribió en el COMMIT) y cuenta 2 = 1000 (no sobrevive; su 2222 estaba sin confirmar y se deshizo). Evidencia: `docs/bitacora/lab8/evidencia/casos/20261215T150018Z_C12_validar.txt`.

   Líneas del alert log que lo prueban:
   ```
   Shutting down Oracle instance (abort) (OS id: 3458).
   Instance terminated by USER, PID = 3458
   ...
   Crash Recovery excluding pdb 2 which was cleanly closed.
   Started redo application at 15:00:08
   Completed redo application of 16.63MB
   Completed crash recovery at 15:00:10
   ```
   Evidencia: `.../casos/20261215T150005Z_C12_diagnosticar.txt` y `.../casos/20261215T150015Z_C12_solucionar.txt`.

2. El roll forward (rehacer) lo hace el redo en línea: SMON reaplica todo, también lo no confirmado, hasta abrir la base. El rollback (deshacer) lo hace el undo: deshace las transacciones sin confirmar (la cuenta 2 vuelve a 1000). No hubo que restaurar nada porque la caída fue de la instancia (memoria/procesos), no de los ficheros: la base de datos estaba intacta en disco y el redo en línea bastó. Evidencia: `.../casos/20261215T150015Z_C12_solucionar.txt`.

## Parte C · C15 · Flashback, undo temporal y cambio de undo

1. SCN anotado: `9786212` (guardado en la tabla `u8.l8_c15_marca` justo antes del borrado). Filas de la cuenta 77: 20 antes del borrado, 0 después (`DELETE ... COMMIT`), y 20 recuperadas con `SELECT ... FROM movimiento AS OF SCN 9786212`. Evidencia: `docs/bitacora/lab8/evidencia/casos/20261215T150025Z_C15_provocar.txt` y `.../casos/20261215T150026Z_C15_solucionar.txt`.

   Hasta cuándo se podrían recuperar: mientras el undo de ese `DELETE` no se haya reutilizado, es decir, como mínimo durante el `UNDO_RETENTION` (900 s ≈ 15 minutos, aquí con `NOGUARANTEE` no hay garantía absoluta si el undo se necesita para otra cosa); pasado ese punto, la consulta flashback falla con `ORA-01555`. Evidencia: `.../casos/20261215T150027Z_C15_observar.txt`.

2. Carga de 20 000 filas en la tabla temporal: con `TEMP_UNDO_ENABLED = FALSE` generó 124 708 bytes de redo; con `TEMP_UNDO_ENABLED = TRUE` solo 280 bytes (el undo temporal va a `TEMP` y casi no genera redo). Al cambiar el undo en caliente (`ALTER SYSTEM SET undo_tablespace = UNDO_L8B`): `UNDOTBS1` quedó con sus segmentos en estado `OFFLINE` (10 segmentos) y `UNDO_L8B` en `ONLINE` (11 segmentos); el viejo queda `PENDING OFFLINE` hasta que terminan sus transacciones y solo entonces se puede borrar. Solución aplicada: `INSERT INTO movimiento SELECT ... AS OF SCN 9786212` (20 filas creadas, IDs regenerados por IDENTITY), luego `undo_tablespace = UNDOTBS1` y `DROP TABLESPACE undo_l8b`. Evidencia: `.../casos/20261215T150025Z_C15_diagnosticar.txt` y `.../casos/20261215T150026Z_C15_solucionar.txt`.

## Parte D · Incidente 1 · INC-803

- **Síntoma (con números):** La baja de la cuenta 10154 no termina: el `DELETE FROM cuenta WHERE id_cuenta = 10154` esperaba sin error. La sesión `bajas` estaba ACTIVE 42 s en `enq: TX - row lock contention`, bloqueada por la sesión `cafeteria` (SID 222, INACTIVE 44 s, con un `INSERT` abierto en `movimiento`). Árbol de bloqueos: 222 → espera 199. Evidencia: `docs/bitacora/lab8/evidencia/incidentes/20261215T150049Z_INC-803_romper.txt` y `docs/bitacora/lab8/evidencia/casos/.../t8 bloqueos` (PB-8 paso A).
- **Pasos del PB-8 seguidos:** Paso 0 (clasificar síntoma: espera/bloqueo), paso 1 `t8 bloqueos` (árbol: quién bloquea a quién, evento, objeto), paso 2 `t8 locks MOVIMIENTO` / `V$LOCK` (TM y TX, LMODE/REQUEST), `t8 fk U8` (confirmó `FK_MOV_CUENTA` sobre `MOVIMIENTO.ID_CUENTA` sin índice), paso 3-4 (causa y arreglo), paso 5 (verificación).
- **Causa raíz:** clave ajena `FK_MOV_CUENTA` sin índice: borrar en la padre `CUENTA` obliga a esperar a toda transacción abierta en la hija `MOVIMIENTO`, aunque no compartan filas (la cafetería insertaba en la cuenta 55).
- **Arreglo aplicado (órdenes exactas) y por qué ese:**
  1. `t8 matar 222` → `ALTER SYSTEM KILL SESSION '222,32201' IMMEDIATE;` (la transacción de la cafetería se deshace; matar solo el síntoma no basta, pero libera el bloqueo abandonado).
  2. `CREATE INDEX u8.ix_movimiento_id_cuenta ON u8.movimiento (id_cuenta) ONLINE;` (arregla la causa sin bloquear el DML en horario de oficina; `ONLINE` espera a que terminen las transacciones abiertas).
  3. `DELETE FROM u8.cuenta WHERE id_cuenta = 10154; COMMIT;` (termina la baja ahora que el índice existe).
  El `ONLINE` se eligió porque no bloquea la tabla para los demás usuarios.
- **Verificación (archivo de evidencia con todo OK):** `docs/bitacora/lab8/evidencia/incidentes/20261215T150152Z_INC-803_verificar.txt` — índice presente (1), 0 sesiones esperando (`enq: TX` o `TM`), cuenta 10154 borrada (0 filas).
- **Prevención (qué evitaría que se repita) y qué precio aceptas:** Indexar toda FK cuya tabla padre reciba `DELETE`/`UPDATE` de la clave, y evitar transacciones abiertas mientras el usuario piensa (o usar `MAX_IDLE_BLOCKER_TIME`). Precio: el índice ocupa espacio y ralentiza ligeramente las escrituras en `MOVIMIENTO`; `ONLINE` consume más redo/undo que un índice normal y espera a las transacciones preexistentes.

## Parte D · Incidente 2 · INC-805

- **Síntoma (con números):** La carga masiva (`UPDATE movimiento SET relleno = REVERSE(relleno)` de las 200 000 filas en una sola transacción) fallaba con `ORA-30036: space limits exceeded in undo tablespace`. El undo de la PDB estaba en `UNDO_L8`: 10 MB, `AUTOEXTENSIBLE = NO`, `UNDO_RETENTION = 900` s; `NOSPACEERRCNT` contaba el error. Evidencia: `docs/bitacora/lab8/evidencia/incidentes/20261215T150203Z_INC-805_romper.txt`.
- **Pasos del PB-8 seguidos:** Paso 0 (clasificar: error de escritor, sin espacio de undo), `t8 undo` (tablespace, tamaño, autoextensión, estados EXPIRED/UNEXPIRED, `V$UNDOSTAT`), paso de causa (transacción grande que no cabe en el undo fijo) y arreglo.
- **Causa raíz:** el tablespace de undo no puede crecer y la transacción genera más undo del que cabe (44,1 MB necesarios frente a 10 MB disponibles); como no puede liberar undo hasta terminar, la sentencia se deshace entera.
- **Arreglo aplicado (órdenes exactas) y por qué ese:**
  1. `ALTER SESSION SET CONTAINER = FREEPDB1;`
  2. `ALTER SYSTEM SET undo_tablespace = UNDOTBS1;` (vuelve al tablespace de 200 MB que sí puede crecer).
  3. `ALTER TABLESPACE UNDO_L8 OFFLINE NORMAL;` y `DROP TABLESPACE UNDO_L8 INCLUDING CONTENTS AND DATAFILES;` (elimina el undo de 10 MB roto).
  Por qué: la carga necesita que el undo pueda crecer; `UNDOTBS1` ya era autoextensible (495 MB, `AUTOEXTENSIBLE = YES`).
- **Verificación (archivo de evidencia con todo OK):** `docs/bitacora/lab8/evidencia/incidentes/20261215T150317Z_INC-805_verificar.txt` — la carga masiva cabe en el undo (`200000 rows updated`, sin `ORA-30036`) y el datafile del undo de la PDB es autoextensible (1).
- **Prevención (qué evitaría que se repita) y qué precio aceptas:** Dimensionar el undo a partir de la transacción más grande en pruebas, con margen, y dejarlo autoextensible; evitar transacciones monolíticas masivas cuando no sean necesarias. Precio: más espacio en disco reservado al undo y, con `RETENTION GUARANTEE`, mayor riesgo de `ORA-30036` para escritores (aquí se mantuvo `NOGUARANTEE`).

## Parte E · Reflexión

1. El caso C01 (sesión abandonada que bloquea la cuenta) es el más parecido a lo que se ve en aplicaciones reales: usuarios que dejan pantallas abiertas con transacciones sin confirmar y el resto de la aplicación se queda colgada silenciosamente. Ahora harían distinto: antes de matar, demostrar con `V$SESSION`/`V$LOCK`/`BLOCKING_SESSION` que el bloqueador está abandonado, usar `KILL` solo como última instancia y prevenir con `MAX_IDLE_BLOCKER_TIME` o cierres de transacción en la capa de aplicación.

2. (Opcional) El caso C08 (atomicidad de sentencia frente a transacción y `COMMIT` implícito del DDL): aprendí que un `ALTER TABLE` confirma la transacción pendiente, por lo que nunca se debe ejecutar DDL dentro de una unidad de trabajo que quiera poder deshacerse; cuenta para la certificación 1Z0-183.
