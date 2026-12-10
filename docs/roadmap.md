# Etapas del proyecto

Las etapas describen el orden de trabajo. Cada funcionalidad se acomete como un cambio OpenSpec con tareas pequeñas y verificables; este roadmap no sustituye los `tasks.md` de cada cambio.

## Etapa 1 — Demo navegable con API DUMMY

1. Crear el esqueleto React/TypeScript/Vite.
2. Crear el esqueleto Spring Boot y endpoint de salud.
3. Definir rutas, DTO y respuestas DUMMY para psicólogos, disponibilidad, sesión, reservas y notas.
4. Implementar los servicios DUMMY con datos de ejemplo.
5. Conectar el frontend mediante un cliente HTTP tipado y reemplazable.
6. Crear búsqueda, listado y perfil público de psicólogos.
7. Crear calendario del psicólogo con huecos online manuales de 50 minutos.
8. Crear reserva como invitado.
9. Simular pago aprobado o rechazado.
10. Mostrar confirmación y enlace/código DUMMY para consultar y cancelar la cita.
11. Crear vistas DUMMY para psicólogo y gestor.
12. Añadir nota libre DUMMY sin persistir el texto; usar solo contenido ficticio.
13. Incluir la web compilada en el JAR Spring Boot.
14. Construir la imagen Docker única de producto.
15. Desplegarla en Rancher Desktop y recorrer el flujo principal.

## Etapa 2 — Backend y PostgreSQL

1. Cerrar el modelo de datos a partir del contrato del API.
2. Añadir migraciones Flyway iniciales.
3. Desplegar PostgreSQL en Kubernetes local con volumen persistente.
4. Persistir perfiles públicos, disponibilidad y reservas.
5. Implementar sesión real de backend para psicólogos y gestores y autorización por rol.
6. Guardar contacto del invitado vinculado a su reserva.
7. Implementar reserva transaccional y evitar doble reserva concurrente.
8. Confirmar la cita tras el éxito del pago DUMMY.
9. Emitir enlace/código opaco asociado a una reserva, sin cuenta de paciente.
10. Permitir consulta y cancelación con ese acceso hasta 24 horas antes.
11. Mostrar al psicólogo su calendario y los pacientes de sus citas.
12. Mantener pagos, reuniones, avisos y notas clínicas como DUMMY.

## Etapa 3 — Integraciones reales

1. Definir el flujo comercial del dinero: cobro, comisiones, pagos y reembolsos.
2. Elegir proveedor de pagos e implementar adaptador y webhooks.
3. Probar el flujo en sandbox antes de habilitar cobros.
4. Elegir proveedor de videollamadas e implementar el adaptador.
5. Decidir si se necesitan email/SMS y elegir proveedor.
6. Guardar credenciales de proveedores en `Secret`, nunca en la imagen.

## Etapa 4 — Persistencia de notas clínicas (aplazada)

Solo se inicia cuando estén definidos el formulario, permisos, conservación y eliminación, y se haya revisado la protección de datos aplicable en España/UE. Los datos de salud pertenecen a categorías especiales bajo el artículo 9 del [RGPD](https://eur-lex.europa.eu/eli/reg/2016/679/oj/eng/).

1. Definir campos y comportamiento del formulario clínico.
2. Definir acceso, edición, historial, conservación y eliminación.
3. Diseñar tablas y migraciones para notas asociadas a cita, paciente y psicólogo.
4. Implementar persistencia con acceso limitado al psicólogo autorizado.
5. Añadir auditoría y verificar aislamiento entre psicólogos.

## Fuera del MVP

- Citas presenciales y gestión de ubicaciones.
- Reprogramación de citas y propuestas de cambio por parte del psicólogo.
- Idiomas distintos del español.
- Recarga de configuración en caliente sin renovar el pod.
- Persistencia de notas clínicas y formularios clínicos ampliados.
- Despliegue en un clúster remoto o producción pública.

