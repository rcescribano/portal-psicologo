# Gestión profesional y administración

## Requirements

### Requirement: Perfil y calendario del psicólogo
El psicólogo SHALL poder mantener su perfil y precio, publicar huecos manuales online de 50 minutos y consultar sus citas y los pacientes asociados.

#### Scenario: Consultar calendario propio
- **WHEN** el psicólogo accede a su área
- **THEN** ve su calendario y las citas asociadas a su cuenta

### Requirement: Alta y activación por gestor
El gestor SHALL poder dar de alta y activar psicólogos. La comprobación de credenciales se realiza fuera del portal y el portal SHALL NOT guardar documentos de acreditación.

#### Scenario: Activar psicólogo comprobado
- **WHEN** el gestor completa la comprobación externa y activa el perfil
- **THEN** el psicólogo puede aparecer en el catálogo público

### Requirement: Separación de roles
La aplicación SHALL separar las funciones de paciente, psicólogo y gestor. El gestor administra perfiles profesionales y no gestiona citas ni consulta notas clínicas.

#### Scenario: Gestor administra profesional
- **WHEN** el gestor da de alta o activa un psicólogo
- **THEN** puede realizar esa tarea sin acceder a citas o notas clínicas

### Requirement: Sesiones y autorización reales
En la etapa de backend persistente, el sistema SHALL autenticar psicólogos y gestores y autorizar operaciones según su rol.

