# Notas clínicas

## Requirements

### Requirement: Captura DUMMY de nota
En la demo, el psicólogo SHALL poder introducir una nota libre ficticia. La API puede confirmar la operación, pero no SHALL persistir el texto.

#### Scenario: Guardar nota de demostración
- **WHEN** el psicólogo envía una nota DUMMY
- **THEN** la interfaz confirma la operación y el backend no almacena el contenido

#### Scenario: Datos de prueba
- **WHEN** se usa la funcionalidad DUMMY
- **THEN** se emplea exclusivamente contenido ficticio

### Requirement: Persistencia clínica aplazada
La persistencia de notas clínicas SHALL permanecer fuera del MVP hasta que se definan campos, permisos, conservación y eliminación, y se realice una revisión de protección de datos aplicable.

### Requirement: Acceso futuro limitado
Si se implementa persistencia en una etapa futura, las notas SHALL ser accesibles solo al psicólogo autorizado para ese paciente y cita.

