# Laboratorio 7 · Respuestas · E022

<!--
CÓMO SE RELLENA
- Copia este archivo como docs/bitacora/lab7-respuestas.md y pon tu código en el título.
- Responde con TUS números: cada respuesta cita el archivo de evidencia de donde sale (docs/bitacora/lab7/evidencia/...).
  Una cifra sin evidencia no puntúa. Las cifras del PPTX son de referencia: las tuyas serán parecidas, no iguales.
- 3 a 6 líneas por pregunta. No pegues salidas enteras: el archivo de evidencia ya las tiene.
- No borres los títulos: scripts/lab7/09-verificacion-final.sh comprueba que están todos.
-->

## Parte B · C01 · Más sesiones no es más rendimiento
1. ¿Cuántas llamadas por segundo y qué p95 tuviste con 1, 2 y 8 sesiones? ¿Qué número de sesiones recomiendas y por qué?
Con 1 sesión fueron 7,4 llamadas/s (p95 de 140,9 ms), con 2 sesiones subió a 14,6 llamadas/s (p95 de 144 ms) y con 8 sesiones se quedó en 14,4 llamadas/s (p95 de 1043,6 ms). Recomiendo usar 2 sesiones porque duplican el trabajo que hace el sistema sin empeorar la espera. Con 8 sesiones no ganas más rendimiento y solo consigues que la latencia se dispare por hacer cola.
2. ¿Qué evento domina con 8 sesiones y qué significa en Oracle Free?
El evento que domina es resmgr:cpu quantum. En Oracle Free la base de datos está limitada a un máximo de 2 CPU. Esto significa que el gestor interno frena a las sesiones porque ya gastaron su turno de procesador: 2 sesiones están trabajando y las otras 6 esperan paradas en la cola.
3. Comprueba la ley de Little (N = X · R) con tus tres medidas.
Si dividimos las sesiones entre las llamadas/s (R = N / X), con 1 sesión sale 0,135 s (135 ms) y con 2 sesiones sale 0,137 s (137 ms), que encajan muy bien con los p95 medidos (140,9 ms y 144 ms) porque no hay cola. Con 8 sesiones sale una media de 0,556 s (556 ms): como las 2 CPU ya están al tope de 14,4 llamadas/s, meter más sesiones solo multiplica el tiempo de espera y dispara el p95 a 1043,6 ms.

## Parte C · C03 · Literales y análisis completos
1. Análisis completos y tiempo con literales, con variables de enlace y con CURSOR_SHARING = FORCE (tus cifras).
Con literales se dispararon los análisis completos a 5053 (C03_solucionar) y la carga tardó 3150 ms (C03_solucionar), porque Oracle tenía que compilar cada consulta como si fuera nueva. Al activar CURSOR_SHARING = FORCE, los análisis completos cayeron a 28 (C03_observar) y el tiempo bajó a 210 ms (C03_observar). Sin embargo, el mejor resultado llegó al reescribir el código con variables de enlace reales, manteniendo los 28 (C03_solucionar) análisis completos pero reduciendo el tiempo total hasta 150 ms (C03_solucionar).
2. ¿Por qué FORCE es un puente y no la solución? ¿Qué ve el DBA en V$SQL que lo delata (FORCE_MATCHING_SIGNATURE)?
CURSOR_SHARING = FORCE es solo un parche temporal porque obliga a Oracle a reescribir el texto SQL sustituyendo los literales por variables internas en cada llamada, manteniendo trabajo extra de parseo suave y arriesgando malos planes si los datos tienen valores muy desiguales. Lo que lo delata en V$SQL es la columna FORCE_MATCHING_SIGNATURE: cuando ves 859 SQL_ID distintos (C03_diagnosticar) que comparten exactamente la misma firma y cada uno tiene una sola ejecución, sabes que la aplicación está inundando la memoria con literales en lugar de usar variables de enlace.

## Parte C · C04 · El informe que se desborda a TEMP
1. Bloques de TEMP, tipo de pasada y tiempo del informe antes y después. ¿Qué hacía el disparador de logon?
Antes del arreglo, el informe necesitaba 48 MB óptimos frente a 1016 KB usados (C04_diagnosticar), lo que provocaba una ordenación en disco de tipo 1 PASS (C04_diagnosticar) consumiendo 5456 bloques de TEMP (C04_provocar, C04_entender) y tardando 2690 ms (C04_provocar, C04_entender). Tras arreglarlo en modo automático, pasó a 0 bloques de TEMP (C04_solucionar) y bajó a 660 ms (C04_solucionar). El culpable era el disparador de logon T6.C04_LEGADO, que cambiaba la sesión a workarea_size_policy = MANUAL y limitaba sort_area_size = 1 MB.
2. ¿Por qué el TOP 100 cabe en memoria y el informe completo no?
El TOP 100 cabe en memoria y tarda solo 80 ms con 0 bloques de TEMP (C04_solucionar) porque Oracle usa una ordenación optimizada (SORT ORDER BY STOPKEY): en lugar de ordenar toda la tabla, solo mantiene en RAM los 100 mejores registros y descarta el resto sobre la marcha. El informe completo también cabe perfectamente en la memoria de la instancia con la política automática (660 ms y 0 bloques de TEMP, C04_solucionar); el desbordamiento a disco no era por falta de memoria del servidor, sino porque la ordenación entera necesitaba 48 MB óptimos frente a 1016 KB usados (C04_diagnosticar) y no cabía en el límite manual de 1 MB que forzaba el disparador.

## Parte D · C07 · EXPLAIN PLAN frente al plan real
1. Copia el predicado que delata el problema en el plan real y explica de dónde sale.
El predicado que delata el fallo es filter(TO_NUMBER("CODIGO_POSTAL")=:B1). Aparece porque la columna CODIGO_POSTAL está definida como texto en la tabla, pero la aplicación le pasa una variable de enlace de tipo numérico con el valor 30038. Al comparar tipos distintos, Oracle sigue su regla de precedencia y convierte implícitamente la columna de texto a número; como el índice está creado sobre los valores sin convertir de la columna, al aplicar TO_NUMBER sobre ella Oracle ya no puede usar el índice como clave de búsqueda y fuerza a filtrar fila a fila.
2. Lecturas y p95 de V1 y V2. ¿Por qué EXPLAIN PLAN no lo vio?
En la versión V1 el plan hacía un TABLE ACCESS FULL con 5227 lecturas por búsqueda (C07_diagnosticar) y un p95 de 49,6 ms (C07_entender), mientras que al corregir el tipo en V2 pasó a usar INDEX RANGE SCAN bajando a 95 lecturas por búsqueda (C07_validar) y un p95 de 0,6 ms (C07_validar). EXPLAIN PLAN no lo detectó porque no ejecuta la consulta ni inspecciona el tipo real de la variable de enlace (:B1), asumiendo erróneamente que sería de tipo texto igual que la columna y prediciendo un INDEX RANGE SCAN (C07_entender).

## Parte D · C08 · E-Rows frente a A-Rows
1. Estimación y filas reales antes y después del grupo de columnas. ¿En qué línea del plan se separan por primera vez?
Antes de crear el grupo de columnas, el optimizador estimaba 3 clientes frente a 56 reales (C08_diagnosticar) y 28 pedidos frente a 599 reales (C08_diagnosticar). Tras aplicar las estadísticas extendidas, la estimación se ajustó a 50 clientes frente a 56 reales (C08_validar) y 496 pedidos frente a 599 reales (C08_solucionar), encajando con la realidad. La primera línea del plan donde las estimaciones se separan de las filas reales es la línea 3, correspondiente al acceso sobre la tabla CLIENTE al aplicar el filtro de comunidad.
2. ¿Por qué el optimizador multiplicaba mal las dos selectividades?
El error ocurría porque, sin estadísticas conjuntas, el optimizador asume que las columnas son independientes y multiplica sus selectividades por separado (1/2000 por CIUDAD y 1/17 por COMUNIDAD, con 18 valores distintos según C08_entender, dando unos 2,9 clientes). Sin embargo, ambas columnas están totalmente correlacionadas porque una ciudad pertenece como mucho a una única comunidad (C08_entender), así que filtrar por comunidad tras haber filtrado por ciudad no reduce nada el resultado y el optimizador dividía por 17 una estimación que ya era casi exacta.

## Parte E · C12 · Estadísticas obsoletas
1. Filas según las estadísticas y reales; método de unión y lecturas antes y después.
Antes del arreglo, las estadísticas marcaban 100 filas frente a 200 100 reales (C12_entender) porque quedaron obsoletas (STALE = YES) tras 200 000 inserciones (C12_diagnosticar). Con ese dato falso, Oracle elegía un NESTED LOOPS (C12_diagnosticar) que disparaba las lecturas lógicas a 212 293 (C12_provocar). Tras recoger estadísticas, vio las 200 100 filas reales (C12_validar), cambió a HASH JOIN (C12_solucionar) y bajó a 5 907 lecturas lógicas (C12_validar).
2. ¿Por qué la tarea automática no lo habría arreglado a tiempo? ¿Quién debe recoger y cuándo?
La tarea automática (auto optimizer stats collection) solo se ejecuta en ventanas de mantenimiento como THURSDAY_WINDOW a las 22:00 durante 4 horas (C12_observar), dejando la consulta degradada hasta la noche aunque supere el 10 % de cambios (STALE_PERCENT, C12_observar). Para evitarlo, el propio proceso ETL o el DBA que realiza la carga debe lanzar DBMS_STATS.GATHER_TABLE_STATS justo al terminar de insertar los datos.

## Parte E · C13 · El ciclo de estadísticas con red
1. Describe el ciclo que seguiste (pendientes, probar, publicar, restaurar, bloquear) con la vista que comprueba cada paso.
Partí de una tabla obsoleta (STALE = YES) sin histograma en DBA_TAB_STATISTICS y DBA_TAB_COL_STATISTICS (C13_diagnosticar). Recogí estadísticas pendientes con PUBLISH = FALSE viéndolas en DBA_TAB_PENDING_STATS (C13_solucionar), las probé en mi sesión con optimizer_use_pending_statistics = TRUE pasando de 250 000 (C13_entender) a 185 277 filas reales (C13_solucionar, C13_validar) y las publiqué con PUBLISH_PENDING_STATS (STALE = NO) (C13_validar). Luego restauré con RESTORE_TABLE_STATS usando el historial de 31 días (C13_observar) comprobando que el histograma de ESTADO volvía a NONE (C13_observar), y finalmente bloqueé con LOCK_TABLE_STATS (STATTYPE_LOCKED = ALL, C13_observar).
2. ¿Qué error obtuviste al recoger sobre estadísticas bloqueadas y cómo se recoge si de verdad hace falta?
Al intentar recoger estadísticas sobre la tabla bloqueada saltó el error ORA-20005: object statistics are locked (stattype = ALL) (C13_observar), que protege el plan estable frente a recolecciones no deseadas. Si realmente hace falta actualizarlas, hay que desbloquear antes con DBMS_STATS.UNLOCK_TABLE_STATS o pasar el parámetro force => TRUE dentro de GATHER_TABLE_STATS como decisión consciente del administrador (C13_observar).

## Parte E · C14 · El índice invisible
1. Lecturas por apertura del panel antes y después. ¿Cómo probaste el índice sin que lo viera nadie más?
Antes de indexar, cada apertura del panel hacía TABLE ACCESS FULL (C14_diagnosticar) con 5 265 lecturas (C14_provocar) y 14,3 ms (C14_provocar). Para probar el índice IX_T6_C14_PEND sin afectar al resto de usuarios, lo creé INVISIBLE y activé optimizer_use_invisible_indexes = TRUE solo en mi sesión (C14_solucionar). Al confirmar que pasaba a INDEX RANGE SCAN con 118 lecturas (C14_validar) y 0,28 ms (C14_solucionar), lo pasé a VISIBLE para todos (C14_solucionar).
2. Redo con el índice INVISIBLE y VISIBLE: ¿qué demuestra?
Al actualizar 20 000 pedidos, el redo generado fue de 9 008 KB sin índice frente a 10 403 KB tanto con el índice INVISIBLE como con el índice VISIBLE (C14_observar). Eso supone 1 395 KB más de redo (alrededor del 15 %) por mantener el índice, demostrando que ocultarlo solo evita su uso en consultas, pero genera exactamente el mismo coste de escritura en INSERT, UPDATE o DELETE que un índice visible (C14_observar).

## Parte F · C17 · INC-604 con AWR, ASH y ADDM
1. SLI y SLO; p95 antes y después; instantáneas AWR que usaste.
El SLI medido combina las 14 llamadas/s por sesión con la latencia, siendo el SLO objetivo mantener el p95 por debajo de 20 ms (C17_entender). Antes del arreglo el sistema incumplía el objetivo con un p95 de 53,9 ms y 5 049 búsquedas (C17_entender), y tras la mejora bajó a un p95 de 0,28 ms alcanzando 34 767 búsquedas (C17_validar) con la misma carga. Para diagnosticar el problema tomé el informe AWR entre las instantáneas 31 (inicio) y 32 (fin) (C17_provocar, C17_entender).
2. ¿Qué dijeron ASH, AWR y ADDM, y qué no podían decirte? ¿Cuál fue el ÚNICO cambio?
ASH señaló a la consulta 0dbx7196jdajy con 258 muestras en ON CPU y 20 en resmgr:cpu quantum (C17_diagnosticar), mientras que AWR mostró 4 964 lecturas por ejecución (C17_diagnosticar) y ADDM la culpó del 90,32 % del impacto recomendando SQL Tuning Advisor y dos ajustes de configuración (C17_diagnosticar). Sin embargo, ninguna de estas herramientas podía ver el código de la aplicación ni detectar por sí sola que el fallo nacía del tipo de dato enviado, algo que reveló el plan real (TABLE ACCESS FULL con filter(TO_NUMBER("CODIGO_POSTAL")=:B1), C17_diagnosticar). El único cambio necesario fue desplegar la versión V2 (BUSCAR_CP_V2 pasando el parámetro como VARCHAR2, C17_solucionar), bajando a 93 lecturas por ejecución (C17_validar).

## Parte F · C18 · SQL Plan Management
1. PLAN_HASH_VALUE y lecturas del lunes, del martes y con la línea base.
El lunes la consulta ejecutaba el plan 1767728868 consumiendo 194 lecturas y tardando 3,3 ms (C18_provocar, C18_entender). El martes el optimizador cambió al plan 2571571058, disparando el consumo a 5 227 lecturas y 13,3 ms (C18_provocar, C18_entender). Al activar la línea base de SPM, la consulta volvió a forzar el plan 1767728868 y estabilizó su consumo en 191 lecturas (C18_solucionar, C18_validar).
2. ¿Qué hizo la evolución con el plan nuevo y por qué? ¿Qué queda pendiente para que no vuelva a pasar?
Al evaluar el plan nuevo (SQL_PLAN_…95a18d93), la evolución de SPM lo dejó como no aceptado (ACC = NO) porque no superó el criterio de beneficio al resultar 0,13567 veces peor que la línea base original (C18_observar). Aunque el rendimiento está protegido por SPM, la causa raíz sigue sin resolverse: la recogida nocturna aplicó la preferencia METHOD_OPT = FOR ALL COLUMNS SIZE 1, lo que borró el histograma de la columna ESTADO (C18_diagnosticar) y queda pendiente restaurar los histogramas y corregir esa preferencia de la tabla para que el optimizador genere buenos planes por sí mismo.

## Parte G · Incidente 1 · INC-605
- **Síntoma (con números):**
A las 17:07:55Z, el informe de cestas se volvió muy lento tras una carga masiva de 172 000 filas, porque las estadísticas de la tabla seguían marcando solo 100 filas frente a las 172 100 filas reales.
- **Playbook y pasos seguidos (herramientas y vistas):**
Se activaron PB-3 / RB-2, diagnosticando el problema real mediante t6 estad CESTA (que reveló el bloqueo y las estadísticas obsoletas) y comprobando después del arreglo que el plan cambiaba a HASH JOIN al ejecutar incidente INC-605 verificar.
- **Causa raíz:**
Las estadísticas de la tabla CESTA estaban obsoletas y bloqueadas (LOCKED = ALL), impidiendo que Oracle actualizara el volumen real tras la inserción masiva.
- **Arreglo aplicado (órdenes exactas) y por qué ese:**
Se desbloquearon las estadísticas y se recogieron de nuevo con DBMS_STATS.UNLOCK_TABLE_STATS y DBMS_STATS.GATHER_TABLE_STATS para que el optimizador viera las 172 100 filas y cambiara el plan a un HASH JOIN eficiente.
- **Verificación (archivo de evidencia con todo OK):**
Comprobado en el archivo …20261126T171014Z_INC-605_verificar.txt con las 3 comprobaciones en OK y el plan corregido a HASH JOIN.
- **Prevención (qué evitaría que se repita):**
Solo es razonable bloquear estadísticas en tablas estáticas o muy volátiles donde un cambio puntual rompe planes estables, nunca en tablas transaccionales que reciben cargas grandes sin control. Además, el propio proceso ETL o el equipo que ejecuta la carga masiva debe incluir la recogida de estadísticas como último paso obligatorio del trabajo.

## Parte G · Incidente 2 · INC-607
- **Síntoma (con números):**
A las 17:11:16Z, la consulta del historial del cliente iba lenta consumiendo más de 5 000 lecturas, a pesar de que el índice necesario existía y estaba en buen estado.
- **Playbook y pasos seguidos (herramientas y vistas):**
Se aplicaron PB-3 / RB-4; t6 top no devolvió nada porque el cursor no estaba en memoria, pero t6 spm lista inc607 mostró la línea base activa, cuyo plan se inspeccionó después con DBMS_XPLAN.DISPLAY_SQL_PLAN_BASELINE.
- **Causa raíz:**
Existía una línea base de SPM fijada (FIXED = YES) que obligaba a ejecutar un TABLE ACCESS FULL con coste 1445, bloqueando la evolución y el uso del índice disponible.
- **Arreglo aplicado (órdenes exactas) y por qué ese:**
Se ejecutó t6 spm quitar SQL_68ec219200df8fe9 para eliminar esa línea base errónea (un intento posterior manual de DROP_SQL_PLAN_BASELINE devolvió ORA-38131 confirmando que ya estaba borrada) y dejar libre al optimizador para usar el índice real.
- **Verificación (archivo de evidencia con todo OK):**
Confirmado en …20261126T171405Z_INC-607_verificar.txt con las 4 comprobaciones en OK y el consumo reducido a 477 lecturas.
- **Prevención (qué evitaría que se repita):**
Antes de fijar (FIXED = YES) un plan en SPM debe exigirse una prueba de carga comparativa que demuestre mejora real en lecturas y latencia, documentando el motivo y asociando una alerta de revisión para no dejar planes obsoletos congelados de forma indefinida.

## Parte G · Incidente 3 · INC-610
- **Síntoma (con números):**
A las 17:14:31Z, varias pantallas de la aplicación empezaron a ir lentas a la vez justo después de que un consultor aplicara un supuesto afinado en la base de datos.
- **Playbook y pasos seguidos (herramientas y vistas):**
Se siguieron PB-3 / RB-1; la primera consulta a V$SYSTEM_PARAMETER filtrando por ISDEFAULT = 'FALSE' no mostró el fallo, pero consultar V$PARAMETER filtrando por ISMODIFIED = 'SYSTEM_MOD' delató el cambio activo en la PDB.
- **Causa raíz:**
Se había configurado optimizer_index_cost_adj = 3400 a nivel de la PDB (frente a su valor normal de 100), encareciendo artificialmente todos los accesos por índice y forzando escaneos completos en múltiples consultas.
- **Arreglo aplicado (órdenes exactas) y por qué ese:**
Se lanzó ALTER SYSTEM RESET optimizer_index_cost_adj SCOPE = BOTH seguido de ALTER SYSTEM FLUSH SHARED_POOL para devolver el parámetro a 100 y limpiar de memoria los planes malos generados bajo esa configuración.
- **Verificación (archivo de evidencia con todo OK):**
Validado en …20261126T171638Z_INC-610_verificar.txt con las 4 comprobaciones en OK y el parámetro restaurado a su valor normal de 100.
- **Prevención (qué evitaría que se repita):**
Hay que prohibir los cambios globales con ALTER SYSTEM sobre parámetros del optimizador sin pasar por control de cambios, exigir pruebas previas a nivel de sesión (ALTER SESSION) con métricas antes y después, y auditar los comandos ALTER SYSTEM junto con alertas sobre cambios en V$PARAMETER.

## Parte H · Reflexión
1. De todo el laboratorio, ¿qué cambio dio más mejora por menos riesgo? Justifícalo con tus números.
El cambio que dio mayor mejora con menor riesgo fue crear el índice invisible en C14 (IX_T6_C14_PEND), bajando de 5 265 a 118 lecturas (C14_provocar, C14_validar) y de 14,3 a 0,28 ms (C14_provocar, C14_solucionar) sin tocar el código ni el resto de consultas. Aunque C07 (de 5 227 a 95 lecturas, C07_diagnosticar, C07_validar) y C17 (p95 de 53,9 a 0,28 ms, C17_entender, C17_validar) lograron mejoras similares, exigieron modificar y redesplegar la aplicación (BUSCAR_CP_V2), mientras que en C14 se validó primero en una sola sesión y permitía una vuelta atrás inmediata con ALTER INDEX … INVISIBLE sin reconstruir nada. Aun así, fue una decisión consciente aceptando su coste en escritura: 10 403 KB de redo frente a 9 008 KB sin índice, unos 1 395 KB más al actualizar 20 000 pedidos (C14_observar).
2. Un caso no evaluable (sin ★) que hayas hecho y qué aprendiste de él (opcional, cuenta para la certificación).
