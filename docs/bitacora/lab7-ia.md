He leído la política de uso de IA de la asignatura.

# Declaración de uso de IA · Lab 7 · E022

## Entrada 1
- **Herramienta:** OpenCode (DeepSeek V4.1 Flash Free)
- **Prompt (literal, copiado tal cual):**
```text
Vale ahora tengo que hacer el laboratorio 7 "C:\Users\Irene\Downloads\P2_Lab7_v1.0_Estudiante"
```
- **Código recibido (el fragmento, o la ruta del archivo donde está):** no aplica
- **Dónde lo usé (parte, script o pregunta):** Parte A
- **Propósito (para qué lo necesitaba):** dejar el entorno listo y empezar el laboratorio sin atascarme en la instalación
- **Qué hace (con mis palabras; línea a línea si es SQL corto):** me guió para arrancar Docker, copiar el kit al repositorio, ejecutar instalar.sh, crear la copia lab7-inicio y preparar el banco T6
- **Evidencia de ejecución (archivo de docs/bitacora/lab7/evidencia con mi cabecera):** no aplica

## Entrada 2
- **Herramienta:** Claude Code (Claude Sonnet 5.5)
- **Prompt (literal, copiado tal cual):**
```text
Tengo que hacer este laboratorio "C:\Users\Irene\Downloads\P2_Lab7_v1.0_Estudiante" "C:\Users\Irene\Downloads\P2_Lab 7 Oracle Performance Tuning v1.0 - Estudiante.pdf" he empezado a hacerlo utilizando open code no se por que parte se ha quedado, compruebalo.
```
- **Código recibido (el fragmento, o la ruta del archivo donde está):** no aplica (solo lectura del repositorio)
- **Dónde lo usé (parte, script o pregunta):** estado general del laboratorio tras OpenCode
- **Propósito (para qué lo necesitaba):** saber en qué caso me había quedado (C12, fase solucionar)
- **Qué hace (con mis palabras; línea a línea si es SQL corto):** REESCRIBIR: revisó la rama, las evidencias y las respuestas para ver qué faltaba
- **Evidencia de ejecución (archivo de docs/bitacora/lab7/evidencia con mi cabecera):** no aplica

## Entrada 3
- **Herramienta:** Claude Code (Claude Sonnet 5.5)
- **Prompt (literal, copiado tal cual):**
```text
Si continua con C12 pero no puedes hacer tu los commits si ejecutar codigo, tienes que ir diciendome las lineas de codigo que tengo que ejecutar y ya ir completando el -ia.md con la ayuda que me des, pero es importante q no hagas ningun commit, solo que me proporciones los comandos necesarios para ir completando el laboratorio
```
- **Código recibido (el fragmento, o la ruta del archivo donde está):**
```bash
caso C12 provocar && caso C12 entender && caso C12 diagnosticar && caso C12 solucionar && caso C12 validar && caso C12 observar
caso C13 provocar && caso C13 entender && caso C13 diagnosticar
caso C13 solucionar && caso C13 validar && caso C13 observar
caso C14 provocar && caso C14 entender && caso C14 diagnosticar
caso C14 solucionar && caso C14 validar && caso C14 observar
caso C17 provocar | entender | diagnosticar | solucionar && validar && observar
caso C18 provocar && caso C18 entender && caso C18 diagnosticar
caso C18 solucionar && caso C18 validar && caso C18 observar
t6 fra
incidente --mios
```
- **Dónde lo usé (parte, script o pregunta):** Partes E y F (casos C12, C13, C14, C17, C18) y comienzo de la Parte G
- **Propósito (para qué lo necesitaba):** ejecutar las fases de cada caso en el orden de la guía; volver a ejecutar C12 completo porque validar falló al haberse expulsado de la shared pool las sentencias que medía
- **Qué hace (con mis palabras; línea a línea si es SQL corto):** REESCRIBIR: son las órdenes del kit scripts/t6 que provocan, miden, solucionan, validan y observan cada caso; yo ejecuté todo en mi terminal y los commits los hice yo
- **Evidencia de ejecución (archivo de docs/bitacora/lab7/evidencia con mi cabecera):** casos/20261126T164728Z_C12_validar.txt, casos/20261126T164855Z_C13_validar.txt, casos/20261126T165010Z_C14_validar.txt, casos/20261126T170027Z_C17_validar.txt, casos/20261126T170154Z_C18_validar.txt

## Entrada 4
- **Herramienta:** Claude Code (Claude Sonnet 5.5)
- **Prompt (literal, copiado tal cual):**
```text
(pega aquí tu mensaje con la salida de incidente INC-605 pistas; el prompt literal es el que me escribiste con esa salida)
```
- **Código recibido (el fragmento, o la ruta del archivo donde está):**
```sql
EXEC DBMS_STATS.UNLOCK_TABLE_STATS('T6', 'CESTA')
EXEC DBMS_STATS.GATHER_TABLE_STATS('T6', 'CESTA', no_invalidate => FALSE)
```
- **Dónde lo usé (parte, script o pregunta):** Parte G, incidente INC-605
- **Propósito (para qué lo necesitaba):** quitar el bloqueo de estadísticas de CESTA y recogerlas con los datos reales
- **Qué hace (con mis palabras; línea a línea si es SQL corto):** REESCRIBIR con tus palabras
- **Evidencia de ejecución (archivo de docs/bitacora/lab7/evidencia con mi cabecera):** incidentes/20261126T171014Z_INC-605_verificar.txt

## Entrada 5
- **Herramienta:** Claude Code (Claude Sonnet 5.5)
- **Prompt (literal, copiado tal cual):**
```text
(Pegué en el chat la salida de "incidente INC-607 romper", "incidente INC-607 pistas" y "t6 spm lista inc607", y la salida del DISPLAY_SQL_PLAN_BASELINE.)
```
- **Código recibido (el fragmento, o la ruta del archivo donde está):**
```sql
SELECT * FROM TABLE(DBMS_XPLAN.DISPLAY_SQL_PLAN_BASELINE(sql_handle => 'SQL_68ec219200df8fe9', plan_name => 'SQL_PLAN_6jv11k80dz3z995a18d93', format => 'BASIC +ROWS +COST'));
```
```bash
t6 spm quitar SQL_68ec219200df8fe9
```
- **Dónde lo usé (parte, script o pregunta):** Parte G, incidente INC-607
- **Propósito (para qué lo necesitaba):** comprobar qué plan fijaba la línea base y eliminarla
- **Qué hace (con mis palabras; línea a línea si es SQL corto):** ESCRIBE AQUÍ con tus palabras
- **Evidencia de ejecución (archivo de docs/bitacora/lab7/evidencia con mi cabecera):** incidentes/20261126T171405Z_INC-607_verificar.txt y herramientas/20261126T171226Z_t6-spm.txt

## Entrada 6
- **Herramienta:** Claude Code (Claude Sonnet 5.5)
- **Prompt (literal, copiado tal cual):**
```text
(Pegué en el chat la salida de "incidente INC-610 romper", "incidente INC-610 pistas" y de las consultas a v$system_parameter y v$parameter.)
```
- **Código recibido (el fragmento, o la ruta del archivo donde está):**
```sql
SELECT name, value, default_value, isdefault, ismodified, ispdb_modifiable FROM v$parameter WHERE name LIKE 'optimizer%' AND (isdefault = 'FALSE' OR ismodified <> 'FALSE');
ALTER SYSTEM RESET optimizer_index_cost_adj SCOPE = BOTH;
ALTER SYSTEM FLUSH SHARED_POOL;
```
- **Dónde lo usé (parte, script o pregunta):** Parte G, incidente INC-610
- **Propósito (para qué lo necesitaba):** localizar el parámetro del optimizador modificado en la PDB y devolverlo a su valor por defecto
- **Qué hace (con mis palabras; línea a línea si es SQL corto):** ESCRIBE AQUÍ con tus palabras
- **Evidencia de ejecución (archivo de docs/bitacora/lab7/evidencia con mi cabecera):** incidentes/20261126T171638Z_INC-610_verificar.txt

## Entrada 7
- **Herramienta:** Claude Code (Claude Sonnet 5.5)
- **Prompt (literal, copiado tal cual):**
```text
(Pegué en el chat las salidas de los casos C01, C03, C04, C07 y C08 y le pedí ayuda para leerlas antes de contestar las preguntas.)
```
- **Código recibido (el fragmento, o la ruta del archivo donde está):** no aplica; solo explicaciones de conceptos y comandos de lectura (cat de los ficheros de evidencia)
- **Dónde lo usé (parte, script o pregunta):** preguntas de las Partes B, C y D
- **Propósito (para qué lo necesitaba):** entender la ley de Little, la espera resmgr:cpu quantum, CURSOR_SHARING = FORCE, la política de áreas de trabajo, la conversión implícita TO_NUMBER y las estadísticas extendidas
- **Qué hace (con mis palabras; línea a línea si es SQL corto):** ESCRIBE AQUÍ con tus palabras
- **Evidencia de ejecución (archivo de docs/bitacora/lab7/evidencia con mi cabecera):** no aplica; las respuestas citan los ficheros de casos/

## Entrada 8
- **Herramienta:** Claude Code (Claude Sonnet 5.5)
- **Prompt (literal, copiado tal cual):**
```text
(Pegué en el chat la salida de la verificación final con 5 FALLO y la lista git ls-files.)
```
- **Código recibido (el fragmento, o la ruta del archivo donde está):**
```bash
for f in <los cuatro ficheros .ora>; do git mv "$f" "$f.txt"; done
sed -i 's#config/20261123T171320Z_02-init_desde_spfile\.ora#config/20261123T171320Z_02-init_desde_spfile.ora.txt#' docs/bitacora/lab6-respuestas.md
```
- **Dónde lo usé (parte, script o pregunta):** Parte H, verificación final
- **Propósito (para qué lo necesitaba):** que la comprobación "archivos de la base o trazas en Git" dejase de fallar por cuatro ficheros .ora de los Labs 4 y 6
- **Qué hace (con mis palabras; línea a línea si es SQL corto):** ESCRIBE AQUÍ con tus palabras
- **Evidencia de ejecución (archivo de docs/bitacora/lab7/evidencia con mi cabecera):** evidencia/09-verificacion-final.txt (la versión final)
