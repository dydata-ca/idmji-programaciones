# IDMJI v1.3.1 — Transición de línea base

Fecha: 2026-12-04. Estado: desplegado; confirmación visual favorable del usuario.

## Alcance
Actualización de datos de diciembre de 2026 a partir de dos documentos oficiales. Noviembre y enero fuera del alcance. Sin cambios en el código PHP. Se conserva el nombre físico del archivo operativo por compatibilidad.

## Procedimiento ejecutado (pasos 190–212)
1. Inventario de datos y reemplazos; aprobación de transición.
2. Respaldo privado de programación y almacenamiento de reemplazos.
3. Preparación de JSON candidato; validación de estructura, calendario, catálogo y hash SHA-256.
4. Archivo privado de la línea base anterior y sus reemplazos e historial. Separación del historial operativo sin destruir registros.
5. Simulación de la transición con los tres validadores PHP: referencias, colaboradores y secuencia histórica.
6. Ventana de mantenimiento autorizada. Las reglas temporales de .htaccess no bloquearon las consultas; se aisló la aplicación fuera del directorio público y se verificó HTTP 404 en la URL original de la API.
7. Bloqueo exclusivo compartido con el sistema de reemplazos; comparación de datos vigentes con el archivo histórico, validación del candidato, respaldo inmediato y sustitución de los dos archivos mediante renombrados individuales. Validación posterior satisfactoria. Retirada de la regla temporal y restablecimiento del portal.
8. API de los tres meses: HTTP 200. Usuario informa funcionamiento visual favorable.

## Evidencias y límites
- 31 días, 23 con servicio, 8 sin servicio; 154 funciones y 202 asignaciones individuales reportadas por la validación estructural.
- Catálogo compatible; 92 días consolidados.
- Los tres validadores PHP superaron la simulación y la publicación reportó éxito.
- Historial anterior de diciembre conservado fuera del almacenamiento operativo; registros de otros meses preservados.
- La comprobación HTTP acredita disponibilidad, no equivalencia exhaustiva de contenido. El hash acredita identidad del candidato, no por sí mismo fidelidad a los documentos fuente. No se registró un nuevo reemplazo de prueba en producción.

## Recuperación
Ante incidencia, autorizar mantenimiento, aislar el portal, adquirir el bloqueo de reemplazos y comprobar si hubo escrituras posteriores. Recuperar conjuntamente los dos archivos del respaldo inmediato si procede, preservando cualquier evento posterior mediante reconciliación previa. Ejecutar los tres validadores y verificar las API antes de reabrir. Los renombrados individuales no constituyen una transacción atómica de dos archivos; una interrupción abrupta exige recuperación controlada.

## Pendientes y mejoras
- Investigar por qué .htaccess no aplicó el bloqueo esperado.
- Diseñar versionado explícito de líneas base y referencias históricas estables; evaluar publicación transaccional y mantenimiento nativo.
- Verificar sincronización del código desplegado con el repositorio y completar pruebas de escritura en entorno aislado.

## Confidencialidad
No incluir documentos fuente, nombres, asignaciones individuales, registros de auditoría, rutas privadas ni respaldos en el repositorio público. Esta nota documenta el procedimiento y resultados agregados, no los datos operativos.
