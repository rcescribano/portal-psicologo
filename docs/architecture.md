# Arquitectura y estructura prevista

Esta es la estructura objetivo del proyecto; describe la organización prevista, no afirma que esos módulos ya estén implementados.

## Tecnologías

| Capa | Tecnología | Responsabilidad |
| --- | --- | --- |
| Web | React, TypeScript, Vite y CSS | Interfaz en español; preparada para internacionalización futura. |
| Backend | Java, Spring Boot y Tomcat embebido | API REST modular y entrega de los ficheros web compilados. |
| Datos | PostgreSQL y Flyway | Persistencia de perfiles, disponibilidad y reservas; cambios de esquema versionados. |
| Empaquetado | Docker | Una imagen de producto con frontend compilado y JAR de Spring Boot. |
| Ejecución local | Rancher Desktop y Kubernetes | Despliegue local en PC Windows mediante manifiestos simples. |
| Configuración | Kubernetes `ConfigMap` y `Secret` | Valores por entorno y credenciales fuera de la imagen. Se aplica un rollout para actualizar. |
| Pruebas previstas | Vitest/React Testing Library y JUnit/Spring Boot Test | Verificar interfaz, API, roles y concurrencia al implementar esas etapas. |

La primera versión del backend será un monolito modular; no se requieren microservicios para este alcance.

## Integraciones externas

Las dependencias de terceros se encapsulan detrás de interfaces/adaptadores. Cada capacidad tendrá un adaptador DUMMY y podrá añadirse un adaptador real. Deben poder coexistir, por ejemplo, pago DUMMY y pago real, seleccionados mediante configuración. Las capas previstas son pagos, reuniones y notificaciones.

En la primera versión, los DUMMY no realizan operaciones externas: el pago devuelve resultado simulado, la reunión no crea una videollamada y los avisos se muestran en pantalla. Las notas clínicas también responden en modo DUMMY y no persisten texto.

## Estructura objetivo

```text
portal-psicologo/
  README.md
  .env.example
  contracts/
    openapi.yaml
  frontend/
    src/
      app/
      components/
      features/
        patient/
        psychologist/
        manager/
      services/api/
      i18n/
      styles/
      types/
  backend/
    src/main/java/<package>/
      auth/
      users/
      psychologists/
      availability/
      appointments/
      clinicalnotes/
      manager/
      integrations/
        payments/
        meetings/
        notifications/
    src/main/resources/
      application.yml
      db/migration/
  deploy/kubernetes/
    app.yaml
    configmap.yaml
    secret.example.yaml
    postgres.yaml
  docs/
  openspec/
    config.yaml
    specs/
    changes/
```

`contracts/openapi.yaml` se definirá en el cambio OpenSpec de API; este documento no inventa endpoints que aún no se han acordado.


