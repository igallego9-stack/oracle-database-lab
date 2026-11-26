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
