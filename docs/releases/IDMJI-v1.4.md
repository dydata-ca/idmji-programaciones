# IDMJI v1.4 — Gestión de secuencia de enseñanzas

Fecha: 2026-12-04. Línea base: v1.3.1. Estado: desplegado; funcionamiento confirmado por el administrador.

## Funcionalidad
El administrador selecciona una fecha de enseñanza, introduce un número entero entre 1 y 82 y guarda sin confirmación adicional. La interfaz muestra el resultado sin recargar el dashboard. La API verifica autenticación, CSRF, rango y pertenencia de la fecha a una enseñanza programada.

## Arquitectura y componentes
- `secuencia-ensenanzas.json`: configuración privada versionada con `ajustes`, cada uno con `fecha` y `numero`.
- `secuencia-ensenanzas.php`: API POST administrativa, bloqueo exclusivo independiente y sustitución atómica del JSON mediante archivo temporal.
- `public-programacion-v2.php`: añade `secuencia_ensenanzas` a la respuesta mensual.
- `index.html`: calcula la guía usando el ajuste de fecha más reciente no posterior al servicio; sin ajuste conserva la lógica original.
- `dashboard.html`: formulario de fecha, número y botón, con mensajes de estado y CSRF existente.
- No se modificaron los JSON mensuales ni el sistema de reemplazos.

## Reglas
SEC-01: administrador autenticado y CSRF. SEC-02: fecha de enseñanza existente. SEC-03: número entero 1–82. SEC-04: fechas anteriores al ajuste intactas. SEC-05: continuidad mensual. SEC-06: ciclo 82 a 1. SEC-07: Alabanzas independiente. SEC-08: prevalece el ajuste más reciente aplicable. SEC-09: guardar la misma fecha sustituye su ajuste. Se preserva la excepción histórica de noviembre en la lógica original; un ajuste posterior establece una nueva base.

## Implementación y evidencias
Pasos 213–214: inspección de código y reglas existentes (domingos y jueves, ciclo 82, excepción histórica). Paso 215: creación de configuración vacía sin sobrescribir. Paso 216: API administrativa creada y sintaxis PHP validada. Paso 217: API pública ampliada; consulta de diciembre confirmó 31 días y ajustes vacíos; cálculo JavaScript integrado. Paso 218: formulario integrado reutilizando estilos y CSRF. Paso 219: administrador confirma funcionamiento en producción. No se dispone de una lectura independiente de los valores finales guardados ni de pruebas exhaustivas de límites, autorización, múltiples ajustes o transición mensual.

## Recuperación
Conservar una copia de la configuración vigente antes de revertir. En mantenimiento autorizado, restaurar conjuntamente los respaldos privados pre-v1.4 de API pública, portal y dashboard; retirar o deshabilitar la nueva API administrativa. Mantener la configuración privada archivada para no perder ajustes. Verificar sintaxis PHP y disponibilidad de los tres meses, numeración original y reemplazos antes de reabrir. No ejecutar reversión si no es necesaria.

## Limitaciones y deuda técnica
El cálculo usa días de semana, no el inventario efectivo de servicios posteriores: una cancelación excepcional puede requerir un nuevo ajuste. Un ajuste posterior ya existente prevalece sobre uno anterior recién guardado. No hay interfaz de eliminación ni auditoría detallada de cambios de secuencia; una fecha equivocada requiere corrección explícita. La API pública depende de que la configuración privada sea legible y válida. El código desplegado aún debe sincronizarse con el repositorio; esta entrega registra documentación, no una copia del código. No se realizaron pruebas exhaustivas ni se creó un tag Git. No publicar datos personales, configuración operativa ni rutas privadas.

## Cierre
Alcance funcional aceptado por el administrador. Punto de control posterior al paso 219; documentación como paso 220. Las mejoras quedan pendientes sin bloquear el cierre funcional.
