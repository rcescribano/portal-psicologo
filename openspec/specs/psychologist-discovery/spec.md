# Descubrimiento de psicólogos

## Requirements

### Requirement: Búsqueda y perfil público
El sistema SHALL permitir a un paciente adulto consultar psicólogos activos y abrir el perfil público de un profesional.

#### Scenario: Consultar profesionales disponibles
- **WHEN** el paciente abre la búsqueda
- **THEN** el sistema muestra profesionales activos con la información pública disponible

#### Scenario: Consultar perfil
- **WHEN** el paciente selecciona un profesional
- **THEN** el sistema muestra su perfil, precio y huecos online disponibles

### Requirement: Disponibilidad manual
El sistema SHALL permitir al psicólogo publicar huecos online manuales de 50 minutos y consultar su calendario.

#### Scenario: Mostrar huecos
- **WHEN** el paciente consulta el perfil de un psicólogo
- **THEN** solo se ofrecen huecos publicados y disponibles para reservar

### Requirement: Idioma inicial
La primera versión SHALL mostrar la interfaz en español y dejar la internacionalización para una etapa posterior.

