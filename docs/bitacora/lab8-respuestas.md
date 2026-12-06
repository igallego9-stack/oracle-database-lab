# Laboratorio 8 · Respuestas · E022

<!--
CÓMO SE RELLENA
- Copia este archivo como docs/bitacora/lab8-respuestas.md y pon tu código en el título.
- Responde con TUS números: cada respuesta cita el archivo de evidencia de donde sale (docs/bitacora/lab8/evidencia/...).
  Una cifra sin evidencia no puntúa. Las cifras del PPTX son de referencia: las tuyas serán parecidas, no iguales.
- 3 a 6 líneas por pregunta. No pegues salidas enteras: el archivo de evidencia ya las tiene.
- No borres los títulos: scripts/lab8/09-verificacion-final.sh comprueba que están todos.
-->

## Parte B · C01 · La sesión bloqueadora
1. En el árbol de `t8 bloqueos`, ¿quién bloqueaba, en qué estado (STATUS) y cuántos segundos llevaba así? ¿Cuántas sesiones esperaban y qué evento?
Según docs/bitacora/lab8/evidencia/casos/20261206T103011Z_C01_diagnosticar.txt (y docs/bitacora/lab8/evidencia/casos/20261206T103008Z_C01_entender.txt), bloqueaba la sesión SID 51 (SERIAL# 3056, usuario U8, pantalla-ana), en estado INACTIVE desde hacía 32 s reteniendo un bloqueo TX X(6) de la transacción 6.13.913. En cola esperaban tres sesiones (59, 64 y 215) bajo el evento enq: TX - row lock contention apuntando a BLOCKING_SESSION = 51.

2. ¿Por qué no se arregla subiendo el aislamiento ni reiniciando la base? ¿Qué hace MAX_IDLE_BLOCKER_TIME y qué valor pusiste?
Subir el aislamiento no libera una fila retenida por una transacción abierta (en SERIALIZABLE además añade ORA-08177) y reiniciar corta el servicio, pierde trabajo no confirmado y no evita que una sesión inactiva vuelva a bloquear. El incidente se resuelve con ALTER SYSTEM KILL SESSION '51,3056' IMMEDIATE (alcanzando el saldo final 1015) y se previene en 26ai fijando MAX_IDLE_BLOCKER_TIME = 5 (minutos; 0 lo desactiva) para cerrar sesiones bloqueadoras inactivas (docs/bitacora/lab8/evidencia/casos/20261206T103900Z_C01_validar.txt).

## Parte B · C02 · El interbloqueo (ORA-00060)
1. Copia las dos filas del grafo (*deadlock graph*) y explica qué tenía y qué pedía cada sesión.
Resource Name                             process session holds waits serial  process session holds waits serial
TX-0009000E-0000039D-CE1992F3-00000000         90      51     X        22286      92      59           X  35204
TX-00010001-0000037F-CE1992F3-00000000         92      59     X        35204      90      51           X  22286
Según docs/bitacora/lab8/evidencia/casos/20261206T104149Z_C02_diagnosticar.txt, el proceso/sesión 90/51 (serial 22286) retiene (holds X) el recurso TX-0009000E-0000039D-CE1992F3-00000000 y espera (waits X) por TX-00010001-0000037F-CE1992F3-00000000, mientras que el proceso/sesión 92/59 (serial 35204) retiene ese mismo TX-00010001... y espera por TX-0009000E..., formando el ciclo cerrado donde cada sesión tiene lo que la otra pide.

2. ¿Qué deshizo Oracle exactamente (la sentencia o la transacción)? ¿Por qué el orden fijo de bloqueo lo evita?
Oracle detecta el ciclo y deshace únicamente la sentencia de la víctima (ORA-00060, segundo UPDATE en la línea 5), dejando la transacción abierta hasta que la aplicación ejecuta el ROLLBACK completo en su manejador (docs/bitacora/lab8/evidencia/casos/20261206T104055Z_C02_provocar.txt, docs/bitacora/lab8/evidencia/casos/20261206T104144Z_C02_entender.txt y docs/bitacora/lab8/evidencia/casos/20261206T104822Z_C02_observar.txt). Al imponer un orden fijo mediante SELECT ... ORDER BY id_cuenta FOR UPDATE, todas las sesiones bloquean los recursos en la misma secuencia ascendente, evitando el ciclo y logrando 2 transferencias OK sin ORA-00060, con saldos 201 = 1010 y 202 = 990 (docs/bitacora/lab8/evidencia/casos/20261206T104759Z_C02_solucionar.txt y docs/bitacora/lab8/evidencia/casos/20261206T104819Z_C02_validar.txt).

## Parte B · C03 · La clave ajena sin índice
1. ¿Qué evento y qué petición (REQUEST) tenía el DELETE en 26ai, y sobre qué tabla apuntaba ROW_WAIT_OBJ#?
Según docs/bitacora/lab8/evidencia/casos/20261206T105415Z_C03_diagnosticar.txt y docs/bitacora/lab8/evidencia/casos/20261206T105409Z_C03_entender.txt, la sesión 64 (bajas) ejecutando el DELETE llevaba 9 s detenida en el evento enq: TX - row lock contention, solicitando REQUEST = S(4) sobre la transacción TX de la sesión bloqueadora 222 (cafeteria, que tenía un INSERT sin confirmar sobre la cuenta 55). El campo ROW_WAIT_OBJ# apuntaba a la tabla MOVIMIENTO, debido a que su clave foránea MOVIMIENTO.FK_MOV_CUENTA carecía de índice (la otra FK detectada, CUENTA.SYS_C009262, no es la causa).

2. Tiempo del DELETE antes y después del índice. ¿Por qué creaste el índice ONLINE?
Antes de crear el índice, el DELETE quedaba bloqueado esperando más de 9 s (docs/bitacora/lab8/evidencia/casos/20261206T105409Z_C03_entender.txt), mientras que tras crear u8.ix_mov_cuenta sobre u8.movimiento(id_cuenta) (docs/bitacora/lab8/evidencia/casos/20261206T110019Z_C03_solucionar.txt), el borrado termina al instante en 0,00 s (Elapsed: 00:00:00.00) con 0 sesiones esperando bloqueos TM o TX (docs/bitacora/lab8/evidencia/casos/20261206T110032Z_C03_validar.txt). El índice se creó con la cláusula ONLINE para permitir que las operaciones DML concurrentes siguieran trabajando sobre la tabla durante la construcción del índice, esperando únicamente a que finalizaran las transacciones ya abiertas previamente (docs/bitacora/lab8/evidencia/casos/20261206T110036Z_C03_observar.txt).

## Parte B · C04 · La actualización perdida
1. Saldo esperado y saldo obtenido. Dibuja (en texto) la secuencia de lecturas y escrituras que pierde el ingreso.
Partiendo de un saldo inicial de 1000 tras tres ingresos concurrentes de 100 sin esperas de bloqueo (esperando_tx = 0), el saldo esperado era 1300, pero el obtenido fue 1100 (se pierden 200 porque las escrituras posteriores sobrescriben las anteriores; docs/bitacora/lab8/evidencia/casos/20261206T110349Z_C04_entender.txt). La secuencia que provoca la pérdida ocurre porque las tres sesiones leen el saldo inicial antes de que ninguna escriba (docs/bitacora/lab8/evidencia/casos/20261206T110343Z_C04_provocar.txt):I1 lee 1000 -> I2 lee 1000 -> I3 lee 1000 -> I1 escribe 1100 (COMMIT) -> I2 escribe 1100 (COMMIT) -> I3 escribe 1100 (COMMIT).

2. Compara SELECT ... FOR UPDATE, UPDATE atómico y control optimista con versión: qué ganas y qué pierdes con cada uno.
Según docs/bitacora/lab8/evidencia/casos/20261206T110527Z_C04_solucionar.txt, docs/bitacora/lab8/evidencia/casos/20261206T110558Z_C04_validar.txt y docs/bitacora/lab8/evidencia/casos/20261206T110611Z_C04_observar.txt: con SELECT ... FOR UPDATE (solución aplicada en L8_INGRESAR, logrando saldo 1300 y 0 errores en 4 s) ganas seguridad al impedir que otra sesión modifique la fila entre la lectura y la escritura, pero pierdes concurrencia al serializar y arriesgarte a esperas o interbloqueos; con UPDATE ... SET saldo = saldo + :importe ganas velocidad y evitas la lectura previa delegando el cálculo atómico al motor, pero pierdes la posibilidad de decidir o validar en la aplicación con el valor anterior; y con control optimista (WHERE version = :v) ganas concurrencia al no bloquear la fila durante la espera, pero pierdes simplicidad al exigir una columna de versión y lógica de reintento cuando se actualizan 0 filas.

## Parte B · C09 · ORA-00054 y la cola de pagos
1. ¿Qué sesión, MODULE/ACTION y modo (LOCKED_MODE) tenía la tabla cuando falló el ALTER TABLE? ¿Cuánto valía DDL_LOCK_TIMEOUT?
Según docs/bitacora/lab8/evidencia/casos/20261206T111601Z_C09_diagnosticar.txt y docs/bitacora/lab8/evidencia/casos/20261206T111556Z_C09_entender.txt, cuando falló el ALTER TABLE con ORA-00054, la tabla PAGO_PENDIENTE estaba bloqueada en modo RX(3) (ROW EXCLUSIVE) por la sesión 212 (MODULE = L8-C09, ACTION = cobros), en estado INACTIVE tras 15 s sin actividad (transacción XID 1.11.897). El parámetro DDL_LOCK_TIMEOUT valía 0, por lo que el ALTER TABLE no esperó al requerir un bloqueo TM exclusivo y falló al instante.

2. ¿Qué filas cogió el segundo cobrador con SKIP LOCKED y cuántos segundos esperó el ALTER TABLE con DDL_LOCK_TIMEOUT = 60? ¿Qué diferencia hay entre NOWAIT, WAIT n y SKIP LOCKED?
Al aplicar SKIP LOCKED, el segundo cobrador omite las filas 1 y 2 (reservadas por la sesión de cobros) y toma las filas 3, 4, 5 y 6; por su parte, con DDL_LOCK_TIMEOUT = 60, el ALTER TABLE esperó 5,12 s hasta que se cerró/mató la sesión bloqueadora de cobros, liberando el bloqueo y permitiendo modificar la columna a ESTADO VARCHAR2(12) sin bloqueos pendientes (docs/bitacora/lab8/evidencia/casos/20261206T111903Z_C09_solucionar.txt, docs/bitacora/lab8/evidencia/casos/20261206T111906Z_C09_validar.txt y docs/bitacora/lab8/evidencia/casos/20261206T111910Z_C09_observar.txt). Respecto a las cláusulas: NOWAIT falla al instante con ORA-00054 si la fila está ocupada, WAIT n espera hasta n segundos antes de abortar, y SKIP LOCKED salta las filas bloqueadas para procesar solo las libres.

## Parte B · C13 · SAVEPOINT y LOCK TABLE
1. Saldos de 501, 502 y 503 antes y después del arreglo. ¿Qué deshace ROLLBACK TO SAVEPOINT, qué deja y por qué la transacción sigue abierta?
Antes del arreglo los saldos quedan en 501 = 1000, 502 = 1000 y 503 = 0 porque el ROLLBACK del manejador anula toda la transacción (docs/bitacora/lab8/evidencia/casos/20261206T101859Z_C13_entender.txt), mientras que tras el arreglo pasan a 501 = 900, 502 = 1100 y 503 = 0 más la comisión pendiente. En docs/bitacora/lab8/evidencia/casos/20261206T101859Z_C13_diagnosticar.txt se comprueba que ROLLBACK TO SAVEPOINT deshace únicamente lo posterior a la marca (+100 en 502) y conserva lo anterior (-100 en 501, quedando 501 = 900 y 502 = 1000). La transacción sigue abierta (mantiene el ID 7.15.876) porque retroceder hasta el savepoint no confirma ni cierra la operación, requiriendo un COMMIT posterior.

2. ¿Por qué S2, que ya esperaba la fila 502, siguió esperando tras el ROLLBACK TO, y S3 sí la obtuvo? ¿Qué modo TM tenía la tabla y por qué SHARE NOWAIT dio ORA-00054 y ROW SHARE no?
Aunque ROLLBACK TO libera el bloqueo de la fila 502, S2 ya estaba en cola esperando la liberación del bloqueo TX de S1 (enq: TX - row lock contention, bloqueador 175) y no se reevalúa hasta que S1 cierre su transacción, la cual sigue abierta por el UPDATE en 501. En cambio, S3 entra después como sesión nueva y obtiene la fila 502 libre con FOR UPDATE NOWAIT (docs/bitacora/lab8/evidencia/casos/20261206T101859Z_C13_diagnosticar.txt). Por otro lado, el UPDATE deja la tabla CUENTA en modo TM RX(3), compatible con RS(2) pero incompatible con S(4); por ello LOCK TABLE ... SHARE MODE NOWAIT lanza ORA-00054 y ROW SHARE MODE NOWAIT sí funciona.

## Parte B · C14 · Lectura consistente del cuadre
1. DIFERENCIA con READ COMMITTED, con SERIALIZABLE y con READ ONLY. ¿Por qué cambia, si cada consulta es consistente por sí sola?
Sobre un total de 10 001 cuentas con saldo agregado de 9 999 300, con READ COMMITTED la DIFERENCIA es 500 (docs/bitacora/lab8/evidencia/casos/20261206T112142Z_C14_entender.txt), mientras que tanto con SERIALIZABLE como con READ ONLY la DIFERENCIA es 0 (docs/bitacora/lab8/evidencia/casos/20261206T112148Z_C14_diagnosticar.txt y docs/bitacora/lab8/evidencia/casos/20261206T112258Z_C14_validar.txt). Aunque cada SELECT individual es consistente, READ COMMITTED garantiza consistencia a nivel de sentencia (mezclando en el mismo informe una foto anterior al ingreso y otra posterior), mientras que SERIALIZABLE y READ ONLY fijan la consistencia a nivel de transacción, haciendo que ambas consultas lean exactamente la misma foto temporal. 

2. ¿Qué error dio el UPDATE dentro de READ ONLY? ¿Qué precio tiene alargar una transacción de solo lectura (piensa en el undo y en ORA-01555)?
Al intentar ejecutar un UPDATE dentro de una transacción READ ONLY, Oracle prohíbe cualquier modificación y devuelve el error ORA-01456 (docs/bitacora/lab8/evidencia/casos/20261206T112148Z_C14_diagnosticar.txt). El precio de mantener abierta una transacción larga de solo lectura es que el motor debe reconstruir versiones anteriores de los bloques mediante los segmentos de undo (UNDO_TABLESPACE = UNDOTBS1, UNDO_RETENTION = 900, recogidos en docs/bitacora/lab8/evidencia/casos/20261206T112148Z_C14_diagnosticar.txt); si la transacción excede esa retención y el espacio de undo se sobrescribe por nueva actividad, la consulta falla con ORA-01555: snapshot too old (docs/bitacora/lab8/evidencia/casos/20261206T112305Z_C14_observar.txt).

## Parte C · C05 · ORA-01555
1. Tamaño del undo, AUTOEXTENSIBLE, UNDO_RETENTION y a qué segundo falló el informe. ¿Qué dicen MAXQUERYLEN y SSOLDERRCNT de V$UNDOSTAT?
Según docs/bitacora/lab8/evidencia/casos/20261206T113014Z_C05_diagnosticar.txt y docs/bitacora/lab8/evidencia/casos/20261206T112934Z_C05_entender.txt, el tablespace UNDO_L8 tenía un tamaño fijo de 10 MB, AUTOEXTENSIBLE = NO y UNDO_RETENTION = 900 segundos, y el informe falló a los 20,30 s tras leer solo 1 fila. En V$UNDOSTAT (franja 11:22–11:30), SSOLDERRCNT = 1 registra el error ORA-01555 producido al caer TUNED_UNDORETENTION a 61 s por la generación masiva de 6345 bloques de undo, mientras que MAXQUERYLEN = 0 no refleja la consulta de 20 s en esa franja.

2. ¿Quién sufre el error y quién lo provoca? ¿Por qué RETENTION GUARANTEE no es gratis?
El error ORA-01555 lo sufre el lector (el informe de cierre, que necesita reconstruir una foto consistente al SCN de apertura del cursor), mientras que lo provocan las sesiones concurrentes de escritura (los 200 lotes con COMMIT frecuente) que sobrescriben el undo confirmado en un espacio insuficiente (docs/bitacora/lab8/evidencia/casos/20261206T112934Z_C05_entender.txt). Tras ampliar UNDO_L8 a 200 MB autoextensible y fijar UNDO_RETENTION = 1800 el informe lee las 200 000 filas sin errores (docs/bitacora/lab8/evidencia/casos/20261206T113351Z_C05_solucionar.txt y docs/bitacora/lab8/evidencia/casos/20261206T113414Z_C05_validar.txt), evitando recurrir a RETENTION GUARANTEE, que impide reutilizar extensiones UNEXPIRED a costa de provocar errores ORA-30036 a los escritores si falta espacio (docs/bitacora/lab8/evidencia/casos/20261206T113420Z_C05_observar.txt).

## Parte C · C06 · ORA-30036
1. Bloques y MB de undo que necesitaba la carga (USED_UBLK) y tamaño del undo cuando falló.
Cuando falló el UPDATE masivo en una sola transacción a los 0,60 s con "ORA-30036: unable to extend segment by 8", el tablespace UNDO_L8 tenía un tamaño fijo de 10 MB (AUTOEXTENSIBLE = NO, con 8,4 MB UNEXPIRED, 0,6 MB EXPIRED y NOSPACEERRCNT = 1 en V$UNDOSTAT; docs/bitacora/lab8/evidencia/casos/20261206T113742Z_C06_provocar.txt, 20261206T113745Z_C06_entender.txt y 20261206T113748Z_C06_diagnosticar.txt). Al ampliar UNDO_L8 a 200 MB autoextensible y ejecutar las 200 000 filas completas, la carga consumió USED_UBLK = 5651 bloques (44,1 MB de undo; docs/bitacora/lab8/evidencia/casos/20261206T113925Z_C06_solucionar.txt y 20261206T113930Z_C06_validar.txt).

2. ¿Qué pasaría con la atomicidad si partieras la carga en lotes con COMMIT? ¿Cuándo lo aceptarías?
En una única sentencia sin COMMIT intermedios, Oracle garantiza la atomicidad: si falla con ORA-30036, deshace la sentencia entera sin dejar cambios a medias (docs/bitacora/lab8/evidencia/casos/20261206T113745Z_C06_entender.txt). Partir la carga en lotes con COMMIT rompe la atomicidad global —si falla a mitad, los lotes previos quedan confirmados y exige reanudación— y además libera antes el undo, aumentando el riesgo de provocar ORA-01555 a lectores concurrentes (docs/bitacora/lab8/evidencia/casos/20261206T113937Z_C06_observar.txt). Solo es aceptable en cargas masivas idempotentes o reanudables por rangos donde no haya lectores largos simultáneos sobre la tabla.

## Parte C · C12 · Recuperación de la instancia
1. ¿Qué valores tenían las cuentas 1 y 2 tras la caída y por qué una sobrevive y la otra no? Copia las líneas del alert log que lo prueban.
Tras arrancar de nuevo la instancia, la cuenta 1 conserva 1111 porque su transacción ejecutó COMMIT antes del corte (LGWR volcó su redo a disco: durabilidad), mientras que la cuenta 2 vuelve a 1000 (descarta el 2222) porque no estaba confirmada al producirse el SHUTDOWN ABORT (docs/bitacora/lab8/evidencia/casos/20261206T114354Z_C12_provocar.txt y 20261206T114526Z_C12_validar.txt). Las líneas del alert log que prueban la caída abrupta y la recuperación automática posterior son (docs/bitacora/lab8/evidencia/casos/20261206T114406Z_C12_diagnosticar.txt y 20261206T114523Z_C12_solucionar.txt):
Shutting down Oracle instance (abort) (OS id: 40749).
Instance terminated by USER, PID = 40749
Started redo application at
Completed redo application of 37.79MB
Completed crash recovery at

2. ¿Qué parte hace el roll forward (redo) y qué parte el rollback (undo)? ¿Por qué no hubo que restaurar nada?
Durante la recuperación automática de instancia (SMON), el roll forward (redo) reaplica desde los online redo logs todos los cambios posteriores al último checkpoint —tanto los confirmados de la cuenta 1 como los pendientes de la cuenta 2—, se abre la base de datos y a continuación el rollback (undo) deshace las transacciones no confirmadas devolviendo la cuenta 2 a 1000 (docs/bitacora/lab8/evidencia/casos/20261206T114523Z_C12_solucionar.txt y 20261206T114530Z_C12_observar.txt). No hubo que restaurar nada desde backup ni usar archivelogs porque todos los ficheros de datos, controlfiles y online redo logs permanecieron intactos en disco (solo cayó la instancia en memoria).

## Parte C · C15 · Flashback, undo temporal y cambio de undo
1. SCN anotado, filas de la cuenta 77 antes del borrado, después y recuperadas con AS OF SCN. ¿Hasta cuándo habrías podido recuperarlas?
Antes del borrado se anotó el SCN 15794312 con 20 filas para la cuenta 77; tras el DELETE confirmado quedaron 0 filas, y la consulta AS OF SCN 15794312 permitió leer y reinsertar las 20 filas originales (docs/bitacora/lab8/evidencia/casos/20261206T115005Z_C15_provocar.txt, 20261206T115008Z_C15_entender.txt, 20261206T115013Z_C15_diagnosticar.txt, 20261206T115156Z_C15_solucionar.txt y 20261206T115202Z_C15_validar.txt). Habrías podido recuperarlas mientras los bloques de undo de esa transacción siguieran disponibles dentro de UNDO_RETENTION = 900 s en UNDOTBS1; una vez expirada la retención y reutilizados esos extents por nueva actividad, la consulta devolvería ORA-01555 (docs/bitacora/lab8/evidencia/casos/20261206T115206Z_C15_observar.txt).

2. Redo generado por la carga en la tabla temporal con TEMP_UNDO_ENABLED = FALSE y = TRUE. Al cambiar UNDO_TABLESPACE, ¿qué estado tenían los segmentos del undo antiguo y del nuevo?
Al insertar 20 000 filas en la tabla temporal global u8.l8_tmp, con TEMP_UNDO_ENABLED = FALSE se generaron 124 732 bytes de redo (al escribir el undo en UNDOTBS1), mientras que con TEMP_UNDO_ENABLED = TRUE bajó a 280 bytes al desviarse el undo al tablespace temporal TEMP (docs/bitacora/lab8/evidencia/casos/20261206T115013Z_C15_diagnosticar.txt). Al cambiar en caliente UNDO_TABLESPACE a UNDO_L8B, sus 10 segmentos pasaron a ONLINE, mientras que los 10 segmentos del antiguo (UNDOTBS1) pasaron a OFFLINE (quedarían en PENDING OFFLINE si aún tuviesen transacciones activas pendientes de confirmar o deshacer; docs/bitacora/lab8/evidencia/casos/20261206T115013Z_C15_diagnosticar.txt y 20261206T115206Z_C15_observar.txt).

## Parte D · Incidente 1 · INC-8NN
- **Síntoma (con números):**
- **Pasos del PB-8 seguidos (herramientas y vistas):**
- **Causa raíz:**
- **Arreglo aplicado (órdenes exactas) y por qué ese:**
- **Verificación (archivo de evidencia con todo OK):**
- **Prevención (qué evitaría que se repita) y qué precio aceptas:**

## Parte D · Incidente 2 · INC-8NN
- **Síntoma (con números):**
- **Pasos del PB-8 seguidos (herramientas y vistas):**
- **Causa raíz:**
- **Arreglo aplicado (órdenes exactas) y por qué ese:**
- **Verificación (archivo de evidencia con todo OK):**
- **Prevención (qué evitaría que se repita) y qué precio aceptas:**

## Parte E · Reflexión
1. De los once casos ★, ¿cuál se parece más a algo que hayas visto en una aplicación real o en tus prácticas? ¿Qué harías distinto ahora?
2. Un caso sin ★ (C07, C08, C10 o C11) que hayas hecho y qué aprendiste de él (opcional, cuenta para la certificación).
