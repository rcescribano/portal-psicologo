# Reserva de citas

## Requirements

### Requirement: Reserva como invitado
El sistema SHALL permitir a un paciente adulto reservar sin crear una cuenta, proporcionando nombre completo y email o teléfono.

#### Scenario: Completar datos del paciente
- **WHEN** el paciente elige un hueco disponible y aporta sus datos de contacto
- **THEN** el sistema prepara la reserva asociada a ese hueco

### Requirement: Confirmación con pago DUMMY
En la etapa DUMMY, el sistema SHALL confirmar una reserva únicamente si el pago simulado devuelve éxito y el hueco sigue libre.

#### Scenario: Pago DUMMY aprobado
- **WHEN** el pago simulado resulta aprobado y el hueco continúa disponible
- **THEN** el sistema confirma la cita y muestra una confirmación con acceso DUMMY a la reserva

#### Scenario: Pago DUMMY rechazado
- **WHEN** el pago simulado resulta rechazado
- **THEN** el sistema no confirma la cita

### Requirement: Exclusividad del hueco persistido
Cuando PostgreSQL esté integrado, el sistema SHALL impedir que dos reservas confirmadas ocupen el mismo hueco.

#### Scenario: Dos solicitudes concurrentes
- **WHEN** dos pacientes intentan confirmar el mismo hueco
- **THEN** solo una reserva puede quedar confirmada para ese hueco

### Requirement: Acceso y cancelación del invitado
El sistema SHALL proporcionar un enlace/código asociado a una sola reserva, sin exigir cuenta de paciente. El acceso permite consultar y cancelar la cita hasta 24 horas antes de su inicio.

#### Scenario: Cancelar dentro del plazo
- **WHEN** el invitado usa el acceso de la reserva antes del límite de 24 horas
- **THEN** puede consultar y cancelar esa cita

#### Scenario: Cancelar fuera del plazo
- **WHEN** el invitado intenta cancelar a menos de 24 horas del inicio
- **THEN** el sistema no permite la cancelación

### Requirement: Sin reprogramación en MVP
La primera versión SHALL excluir la reprogramación; el paciente puede cancelar dentro del plazo y reservar otro hueco.

### Requirement: Pago como adaptador intercambiable
El sistema SHALL aislar el pago tras una interfaz/adaptador para que implementaciones DUMMY y reales puedan seleccionarse por configuración y coexistir.

#### Scenario: Seleccionar adaptador de pago
- **WHEN** la aplicación se ejecuta en modo DUMMY
- **THEN** usa el pago simulado y no realiza cobros externos

