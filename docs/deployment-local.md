# Despliegue local en Windows

## Combinación prevista

- Rancher Desktop con Kubernetes local habilitado.
- Una imagen Docker para frontend y backend.
- PostgreSQL en un pod separado, con volumen persistente local.
- Manifiestos Kubernetes sencillos en `deploy/kubernetes/`.
- `ConfigMap` para configuración no secreta y `Secret` para credenciales.
- Acceso local mediante `kubectl port-forward`.

No se incluirá PostgreSQL dentro de la imagen de la aplicación. La primera versión no tendrá recarga dinámica de configuración: tras cambiar manifiestos se renueva el pod. Se usará la misma imagen etiquetada por versión al actualizar el despliegue.

## Preparación prevista

1. Instalar Git, Node.js LTS, JDK LTS y Rancher Desktop.
2. Habilitar Kubernetes local y comprobar `kubectl get nodes`.
3. Construir la imagen de producto desde el `Dockerfile`.
4. Aplicar los manifiestos de `deploy/kubernetes/`.
5. Acceder a la aplicación local con `kubectl port-forward`.

Los comandos definitivos se documentarán cuando existan el `Dockerfile` y los manifiestos; no se añaden comandos ficticios en esta etapa.

