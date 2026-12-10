# Portal de citas con psicólogos

Portal web para que adultos encuentren psicólogos y reserven citas online. El proyecto empieza con una demo navegable y servicios DUMMY; después incorpora backend y persistencia real de las reservas.

## Estado y alcance

- Paciente adulto: busca profesionales y reserva como invitado con nombre completo y email o teléfono.
- Psicólogo: mantiene su perfil y precio, publica huecos manuales de 50 minutos y consulta citas y pacientes asociados.
- Gestor: da de alta y activa psicólogos tras comprobar sus credenciales fuera del portal. No se guardan documentos de acreditación.
- Primera versión: citas online, pago y videollamada DUMMY, notas clínicas DUMMY sin persistencia y avisos solo en pantalla.
- El paciente consulta y cancela mediante un enlace/código asociado a la reserva, hasta 24 horas antes. No hay cuenta de paciente ni reprogramación.
- Las notas clínicas persistentes, los cobros reales, las citas presenciales y el despliegue público quedan aplazados.

## Tecnologías previstas

React, TypeScript, Vite y CSS para la web; Java y Spring Boot con Tomcat embebido para una API modular; PostgreSQL con Flyway para persistencia; Docker para la imagen del producto; Rancher Desktop con Kubernetes local en Windows.

La web compilada se servirá desde la misma imagen Docker que el backend. PostgreSQL se ejecutará aparte con volumen persistente. La configuración se entrega mediante `ConfigMap` y `Secret`; al cambiarla se renueva el pod, sin recarga en caliente en esta primera versión.

## Documentación

- [Arquitectura y estructura prevista](docs/architecture.md)
- [Despliegue local en Windows](docs/deployment-local.md)
- [Etapas y tareas del proyecto](docs/roadmap.md)
- [Especificaciones vigentes por capacidad](openspec/specs/)
- [Contexto e instrucciones para agentes](openspec/config.yaml)

## Desarrollo con OpenSpec

Cada cambio funcional tendrá una propuesta, especificación del comportamiento, diseño técnico cuando haga falta y `tasks.md` con el checklist de implementación. Se revisa el plan antes de ejecutar las tareas. Las especificaciones vigentes viven en `openspec/specs/`; los cambios en curso y su historial, en `openspec/changes/`.

