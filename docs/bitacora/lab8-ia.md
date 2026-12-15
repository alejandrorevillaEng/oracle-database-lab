He leído la política de uso de IA de la asignatura.

# Declaración de uso de IA · Lab 8 · E054

## Entrada 1

- **Herramienta:** Asistente de IA (OpenCode, agente de terminal).
- **Prompt (literal, copiado tal cual):**
```text
Vamos a hacer el Laboratorio 8 (Concurrencia y undo) paso a paso con la guía del
profesor y el kit zip, en mi copia WSL de oracle-database-lab. Encárgate de los
comandos técnicos en Docker/Oracle y de explicarme los resultados, pero no
ejecutes ningún comando de Git ni de GitHub: los commits, el push, el PR y la
etiqueta los hago yo.
```
- **Código recibido (el fragmento, o la ruta del archivo donde está):**
```bash
# Descomprimir el kit sobre la raíz del repositorio y ejecutar el instalador
cp -r ~/lab8-entrega/repo-kit/. ~/oracle-database-lab/
cd ~/oracle-database-lab
bash scripts/t8/instalar.sh

# Comprobar la configuración del alumno y preparar el banco U8
caso8 --preparar
```
- **Dónde lo usé (parte, script o pregunta):** Parte A.1–A.4: instalación del kit, `.gitignore`, `config/.env` (`ESTUDIANTE="E054"`), plantillas de respuestas y declaración de IA, y preparación del banco `U8`.
- **Propósito (para qué lo necesitaba):** Dejar el entorno de Oracle y el repositorio listos para el laboratorio, sin versionar ficheros locales ni salidas del kit, y con el banco de pruebas de 10 000 cuentas y 200 000 movimientos ya creado.
- **Qué hace (con mis palabras; línea a línea si es SQL corto):** `cp` copia el kit dentro de `scripts/` y las plantillas dentro de `docs/`; `instalar.sh` añade los alias de `t8`/`caso8`/`incidente8`, completa `.gitignore` con `scripts/t8/salidas/` y deja el resto del kit listo; `caso8 --preparar` crea el usuario `U8`, su modelo de cuentas y movimientos, el stock y el registro de incidentes, y guarda la evidencia inicial.
- **Evidencia de ejecución (archivo de docs/bitacora/lab8/evidencia con mi cabecera):** `docs/bitacora/lab8/evidencia/casos/20261215T145518Z_00_preparar.txt`.

## Entrada 2

- **Herramienta:** Asistente de IA (OpenCode, agente de terminal).
- **Prompt (literal, copiado tal cual):**
```text
Ejecuta los 11 casos ★ del Lab 8 uno a uno con sus seis fases (provocar, entender,
diagnosticar, solucionar, validar y observar) mediante scripts/t8/caso.sh, revisa
que todas las validaciones terminen en OK y explícame cada caso con mis propios
números y el archivo de evidencia donde aparecen.
```
- **Código recibido (el fragmento, o la ruta del archivo donde está):**
```bash
cd ~/oracle-database-lab
bash scripts/t8/caso.sh C13
bash scripts/t8/caso.sh C01
bash scripts/t8/caso.sh C02
bash scripts/t8/caso.sh C03
bash scripts/t8/caso.sh C04
bash scripts/t8/caso.sh C09
bash scripts/t8/caso.sh C14
bash scripts/t8/caso.sh C05
bash scripts/t8/caso.sh C06
bash scripts/t8/caso.sh C12
bash scripts/t8/caso.sh C15
```
- **Dónde lo usé (parte, script o pregunta):** Partes B y C del laboratorio, los 11 casos ★ (`C13`, `C01`, `C02`, `C03`, `C04`, `C09`, `C14`, `C05`, `C06`, `C12` y `C15`) y sus seis fases registradas en `docs/bitacora/lab8/evidencia/casos/`.
- **Propósito (para qué lo necesitaba):** Obtener evidencia real de cada caso en mi contenedor y entender el orden de diagnóstico y arreglo de cada problema de concurrencia y undo.
- **Qué hace (con mis palabras; línea a línea si es SQL corto):** `caso.sh` ejecuta la fase indicada del caso sobre Oracle: `provocar` crea el bloqueo, error o caída; `entender` lanza la aplicación y muestra el síntoma; `diagnosticar` consulta `V$SESSION`, `V$LOCK`, `V$UNDOSTAT`, el alert log o las vistas de undo; `solucionar` aplica el arreglo del kit; `validar` comprueba con `OK`/`FALLO` que el problema está resuelto; y `observar` deja el estado final y la evidencia firmada con mi código `E054`.
- **Evidencia de ejecución (archivo de docs/bitacora/lab8/evidencia con mi cabecera):** `docs/bitacora/lab8/evidencia/casos/20261215T145614Z_C13_validar.txt`, `.../20261215T145641Z_C01_validar.txt`, `.../20261215T145700Z_C02_validar.txt`, `.../20261215T145730Z_C03_validar.txt`, `.../20261215T145800Z_C04_validar.txt`, `.../20261215T145820Z_C09_validar.txt`, `.../20261215T145833Z_C14_validar.txt`, `.../20261215T145923Z_C05_validar.txt`, `.../20261215T145948Z_C06_validar.txt`, `.../20261215T150018Z_C12_validar.txt` y `.../20261215T150027Z_C15_validar.txt`.

## Entrada 3

- **Herramienta:** Asistente de IA (OpenCode, agente de terminal).
- **Prompt (literal, copiado tal cual):**
```text
Ayúdame a diagnosticar y resolver mis dos incidentes (INC-803 e INC-805) siguiendo
el playbook PB-8: usa las herramientas del kit para ver el árbol de bloqueos y el
estado del undo, aplica el arreglo mínimo y repite incidente8 ... verificar hasta
que la evidencia quede toda en OK.
```
- **Código recibido (el fragmento, o la ruta del archivo donde está):**
```sql
-- INC-803: liberar la sesión abandonada de la cafetería y resolver la FK sin índice
-- (t8 matar 222 ejecutó: ALTER SYSTEM KILL SESSION '222,32201' IMMEDIATE;)
CREATE INDEX u8.ix_movimiento_id_cuenta ON u8.movimiento (id_cuenta) ONLINE;
DELETE FROM u8.cuenta WHERE id_cuenta = 10154;
COMMIT;

-- INC-805: volver a un undo que pueda crecer y eliminar el undo fijo de 10 MB
ALTER SESSION SET CONTAINER = FREEPDB1;
ALTER SYSTEM SET undo_tablespace = UNDOTBS1;
ALTER TABLESPACE UNDO_L8 OFFLINE NORMAL;
DROP TABLESPACE UNDO_L8 INCLUDING CONTENTS AND DATAFILES;
```
- **Dónde lo usé (parte, script o pregunta):** Parte D, incidentes asignados a `E054`: `INC-803` (FK sin índice) e `INC-805` (falta de espacio en undo, ORA-30036).
- **Propósito (para qué lo necesitaba):** Recuperar el servicio y corregir la causa raíz de cada incidente, dejando la verificación del kit completa en `OK` antes de documentarlo en las respuestas.
- **Qué hace (con mis palabras; línea a línea si es SQL corto):** En `INC-803`, `t8 matar 222` termina la sesión abandonada que bloqueaba la tabla hija; `CREATE INDEX ... ONLINE` indexa `MOVIMIENTO.ID_CUENTA` para que el `DELETE` de la tabla padre `CUENTA` no tenga que recorrer ni bloquear la hija, y el `DELETE` con `COMMIT` completa la baja de la cuenta 10154. En `INC-805`, `ALTER SYSTEM SET undo_tablespace = UNDOTBS1` cambia el undo de la PDB a uno autoextensible; `ALTER TABLESPACE ... OFFLINE` y `DROP TABLESPACE ... INCLUDING CONTENTS AND DATAFILES` eliminan el tablespace fijo de 10 MB que causaba `ORA-30036` en la carga masiva.
- **Evidencia de ejecución (archivo de docs/bitacora/lab8/evidencia con mi cabecera):** `docs/bitacora/lab8/evidencia/incidentes/20261215T150152Z_INC-803_verificar.txt` y `docs/bitacora/lab8/evidencia/incidentes/20261215T150317Z_INC-805_verificar.txt` (roturas en `.../20261215T150049Z_INC-803_romper.txt` y `.../20261215T150203Z_INC-805_romper.txt`).

## Entrada 4

- **Herramienta:** Asistente de IA (OpenCode, agente de terminal).
- **Prompt (literal, copiado tal cual):**
```text
Redacta docs/bitacora/lab8-respuestas.md a partir de la plantilla oficial,
respondiendo cada pregunta en 3–6 líneas con mis números reales y citando el
archivo de evidencia correspondiente. Si falta un dato, indícalo en lugar de
inventarlo, y no dejes ningún INC-8NN ni apartado sin cubrir.
```
- **Código recibido (el fragmento, o la ruta del archivo donde está):** `docs/bitacora/lab8-respuestas.md` (texto redactado a partir de la plantilla `docs/plantillas/lab8-respuestas.md`, con fragmentos SQL y de salida citados como apoyo).
- **Dónde lo usé (parte, script o pregunta):** Parte E y todas las preguntas de las Partes B, C, D y E de `docs/bitacora/lab8-respuestas.md`.
- **Propósito (para qué lo necesitaba):** Convertir las salidas reales del contenedor en respuestas breves y trazables, una por pregunta y con la evidencia enlazada.
- **Qué hace (con mis palabras; línea a línea si es SQL corto):** Lee los archivos de evidencia de casos e incidentes, extrae de ellos los datos concretos (sesiones y esperas, ORA-00060, SAVEPOINT, ORA-01555/ORA-30036, SCN, tiempos, saldos) y completa cada apartado de la plantilla: explicación del concepto, secuencia observada, arreglo aplicado y verificación. En la Parte D documenta mis dos incidentes con sus números y en la Parte E añade la reflexión personal sobre C01 y un caso opcional.
- **Evidencia de ejecución (archivo de docs/bitacora/lab8/evidencia con mi cabecera):** `docs/bitacora/lab8/evidencia/casos/` y `docs/bitacora/lab8/evidencia/incidentes/` (cada respuesta cita su archivo), y la comprobación final en `docs/bitacora/lab8/evidencia/09-verificacion-final.txt`.

## Entrada 5

- **Herramienta:** Asistente de IA (OpenCode, agente de terminal).
- **Prompt (literal, copiado tal cual):**
```text
Prepara docs/bitacora/lab8-ia.md con la plantilla oficial de la asignatura:
primera línea obligatoria, una entrada por cada uso de IA con los siete campos
completos y evidencia real de ejecución; no inventes prompts ni resultados y
deja claro que los commits y las operaciones de GitHub los hago yo.
```
- **Código recibido (el fragmento, o la ruta del archivo donde está):** No aplica (esta entrada solo documenta; no hubo código ejecutado, únicamente el texto de `docs/bitacora/lab8-ia.md`).
- **Dónde lo usé (parte, script o pregunta):** `docs/bitacora/lab8-ia.md`, declaración de uso de IA del Lab 8.
- **Propósito (para qué lo necesitaba):** Cumplir la política de uso de IA de la asignatura y dejar constancia verificable de cada ayuda recibida, diferenciando mi autoría y mis operaciones de Git de las tareas asistidas.
- **Qué hace (con mis palabras; línea a línea si es SQL corto):** El archivo conserva la primera línea obligatoria de la política y reúne en entradas separadas cada uso: herramienta, prompt, código o comandos recibidos, parte del laboratorio donde se aplicó, propósito, explicación propia de lo que hace y el archivo de evidencia que permite comprobarlo. Las rutas citadas son archivos reales generados en mi contenedor `oralab-26ai` con mi código `E054`.
- **Evidencia de ejecución (archivo de docs/bitacora/lab8/evidencia con mi cabecera):** No aplica (es documentación de autoría; se comprueba con `python3 scripts/ops/autoria.py --lab 8 --repo . --alumno E054 --desde lab7-final` y la salida final en `docs/bitacora/lab8/evidencia/09-verificacion-final.txt`).
