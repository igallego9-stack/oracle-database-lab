He leído la política de uso de IA de la asignatura.

# Declaración de uso de IA · Lab 8 · E022

## Entrada 1
- **Herramienta:** OpenCode (DeepSeek V4.1 Flash Free)
- **Prompt (literal, copiado tal cual):**
```text
(Pegué en el chat las salidas de las fases de los casos del Laboratorio 8 y le pedí que me explicara qué debía mirar en cada una.)
```
- **Código recibido (el fragmento, o la ruta del archivo donde está):** no aplica (solo comandos del kit: caso8 <caso> <fase>)
- **Dónde lo usé (parte, script o pregunta):** Partes B y C (casos C01, C02, C03, C04, C05, C06, C09, C12, C13, C14 y C15)
- **Propósito (para qué lo necesitaba):** ejecutar las seis fases de cada caso en el orden correcto y entender las salidas antes de responder
- **Qué hace (con mis palabras; línea a línea si es SQL corto):** me indicó el orden provocar → entender → diagnosticar → solucionar → validar → observar y qué mirar en cada salida (el árbol de bloqueos, las esperas, V$UNDOSTAT, el alert log o los segmentos de undo). Yo ejecuté todos los comandos en mi terminal y los commits los hice yo.
- **Evidencia de ejecución (archivo de docs/bitacora/lab8/evidencia con mi cabecera):** docs/bitacora/lab8/evidencia/casos/20261206T103900Z_C01_validar.txt y el resto de ficheros de docs/bitacora/lab8/evidencia/casos/

## Entrada 2
- **Herramienta:** OpenCode (DeepSeek V4.1 Flash Free)
- **Prompt (literal, copiado tal cual):**
```text
No entiendo que hay que arreglar de C05
```
- **Código recibido (el fragmento, o la ruta del archivo donde está):** no aplica
- **Dónde lo usé (parte, script o pregunta):** Parte C, C05, primera respuesta
- **Propósito (para qué lo necesitaba):** entender por qué el tiempo correcto era 20,30 s y qué significaban MAXQUERYLEN y SSOLDERRCNT en esa franja de V$UNDOSTAT
- **Qué hace (con mis palabras; línea a línea si es SQL corto):** me explicó que el 20,5 era el tiempo de la línea del script y que el informe había fallado a los 20,30 s; que SSOLDERRCNT = 1 sí cuenta el ORA-01555 de esa franja y que MAXQUERYLEN = 0 no refleja la consulta de 20 s. Corregí el párrafo con esas precisiones.
- **Evidencia de ejecución (archivo de docs/bitacora/lab8/evidencia con mi cabecera):** no aplica (la respuesta cita docs/bitacora/lab8/evidencia/casos/20261206T113014Z_C05_diagnosticar.txt)

## Entrada 3
- **Herramienta:** OpenCode (DeepSeek V4.1 Flash Free)
- **Prompt (literal, copiado tal cual):**
```text
(Pegué en el chat las salidas de incidente8 INC-801 romper, incidente8 INC-801 verificar, t8 bloqueos y t8 locks, y le pedí que identificara la sesión bloqueadora.)
```
- **Código recibido (el fragmento, o la ruta del archivo donde está):**
```bash
t8 matar 51
```
```sql
ALTER SYSTEM KILL SESSION '51,22567' IMMEDIATE;
ALTER SYSTEM SET max_idle_blocker_time = 5;
```
- **Dónde lo usé (parte, script o pregunta):** Parte D, incidente INC-801
- **Propósito (para qué lo necesitaba):** desbloquear las tres transferencias de la cuenta 122 y dejar activa una prevención para futuras sesiones inactivas que bloqueen
- **Qué hace (con mis palabras; línea a línea si es SQL corto):** t8 matar 51 busca el SERIAL# y ejecuta ALTER SYSTEM KILL SESSION '51,22567' IMMEDIATE: termina solo la sesión raíz y deshace su UPDATE; las tres transferencias continúan y confirman +5 cada una (saldo 1015). ALTER SYSTEM SET max_idle_blocker_time = 5, ejecutado dentro de FREEPDB1, hace que Oracle termine una sesión inactiva que bloquee a otra durante más de 5 minutos; lo puse en la PDB porque la verificación lo lee allí.
- **Evidencia de ejecución (archivo de docs/bitacora/lab8/evidencia con mi cabecera):** docs/bitacora/lab8/evidencia/incidentes/20261206T120141Z_INC-801_verificar.txt

## Entrada 4
- **Herramienta:** OpenCode (DeepSeek V4.1 Flash Free)
- **Prompt (literal, copiado tal cual):**
```text
(Pegué en el chat las salidas de incidente8 INC-808 romper y verificar, la consulta a u8.segmento_vetado y la definición de u8.v_campana, y le pedí que explicara por qué la vista devolvía 0.)
```
- **Código recibido (el fragmento, o la ruta del archivo donde está):**
```sql
CREATE OR REPLACE VIEW u8.v_campana AS
  SELECT c.id_cliente, c.nombre
  FROM u8.cliente c
  WHERE c.segmento IS NOT NULL
    AND NOT EXISTS (
      SELECT 1
      FROM u8.segmento_vetado v
      WHERE v.segmento = c.segmento
    );
```
- **Dónde lo usé (parte, script o pregunta):** Parte D, incidente INC-808
- **Propósito (para qué lo necesitaba):** arreglar la vista sin borrar el NULL de segmento_vetado y entender por qué NOT IN devolvía 0 filas
- **Qué hace (con mis palabras; línea a línea si es SQL corto):** la vista usaba NOT IN contra una lista con PREMIUM y NULL; x <> NULL es UNKNOWN y NOT IN exige TRUE en todas las comparaciones, así que descartaba todas las filas. La sustituí por NOT EXISTS, que solo comprueba si hay una fila con v.segmento = c.segmento (un NULL no la cumple y no veta), y añadí c.segmento IS NOT NULL porque Marketing dijo que los clientes sin segmento no entran. El NULL de segmento_vetado se quedó.
- **Evidencia de ejecución (archivo de docs/bitacora/lab8/evidencia con mi cabecera):** docs/bitacora/lab8/evidencia/incidentes/20261206T120554Z_INC-808_verificar.txt

## Entrada 5
- **Herramienta:** OpenCode (DeepSeek V4.1 Flash Free)
- **Prompt (literal, copiado tal cual):**
```text
(Pegué en el chat mis respuestas de C12 y C15 y le pedí que revisara la redacción y me ayudara con los postmortems y la reflexión.)
```
- **Código recibido (el fragmento, o la ruta del archivo donde está):** no aplica
- **Dónde lo usé (parte, script o pregunta):** Partes C (C12 y C15), D y E
- **Propósito (para qué lo necesitaba):** comprobar que las respuestas citaban bien las evidencias y expresar con claridad lo aprendido
- **Qué hace (con mis palabras; línea a línea si es SQL corto):** revisó que C12 explicara el roll forward y el rollback y que C15 distinguiera UNDO_RETENTION de una garantía y PENDING OFFLINE de OFFLINE; me ayudó a ordenar los postmortems y la reflexión. Los datos y las evidencias son míos y las respuestas las revisé antes de pegarlas.
- **Evidencia de ejecución (archivo de docs/bitacora/lab8/evidencia con mi cabecera):** no aplica (las respuestas citan los ficheros de evidencia de C12 y C15)
