# Requisitos del Panel de Administración para el proyecot [Nombre del proyecto]

## Roles

### Administrador (admin)
Descripción: Administrador del sistema con permisos para todas las operaciones. Se presupone sin necesidad de especificación en el documento que puede realizar todas las acciones sobre todas las entidades

### [Nombre del Rol n] ([Role Name n])
Descripción: [Descripción del rol n]

... Añadir resto de roles del sistema ...

## Entidades

### Cliente (customer)
Descripción: Hace referencia a cada uno de los compradores de un producto. 

Campos:
- Nombre (name): Nombre del cliente
- Apellido (surname): Apellido del cliente
- ...

Flujo de Estados:
- [Estado 1] ([State Name 1]): [Descripción del estado 1]
    Acciones habilitadas:
    - Obtener [Nombre de la Entidad 1] ([Entity Name 1])
        Descripción: Obtener un elemento de [Nombre de la Entidad 1]
        Roles Autorizados:
        - [Rol 1] ([Role 1])
            Condición: [Condición específica para el rol 1]
        - [Rol 2] ([Role 2])
            Condición: [Condición específica para el rol 2]
        - ...
        Condición Global: [Condición para que se pueda ejecutar la acción]
        Estado Resultante: [Estado al que se pasa después de ejecutar la acción]
    - Listar [Nombre de la Entidad 1] ([Entity Name 1])
        Descripción: Listar elementos de [Nombre de la Entidad 1]
        Roles Autorizados:
        - [Rol 1] ([Role 1])
            Condición: [Condición específica para el rol 1]
        - [Rol 2] ([Role 2])
            Condición: [Condición específica para el rol 2]
        - ...
        Condición Global: [Condición para que se pueda ejecutar la acción]
        Estado Resultante: [Estado al que se pasa después de ejecutar la acción]
    - Crear [Nombre de la Entidad 1] ([Entity Name 1])
        Descripción: Crear un nuevo elemento de [Nombre de la Entidad 1]
        Roles Autorizados:
        - [Rol 1] ([Role 1])
            Condición: [Condición específica para el rol 1]
        - [Rol 2] ([Role 2])
            Condición: [Condición específica para el rol 2]
        - ...
        Condición Global: [Condición para que se pueda ejecutar la acción]
        Estado Resultante: [Estado al que se pasa después de ejecutar la acción]
    - Editar [Nombre de la Entidad 1] ([Entity Name 1])
        Descripción: Editar un elemento de [Nombre de la Entidad 1]
        Roles Autorizados:
        - [Rol 1] ([Role 1])
            Condición: [Condición específica para el rol 1]
        - [Rol 2] ([Role 2])
            Condición: [Condición específica para el rol 2]
        - ...
        Condición Global: [Condición para que se pueda ejecutar la acción]
        Estado Resultante: [Estado al que se pasa después de ejecutar la acción]
    - Borrar [Nombre de la Entidad 1] ([Entity Name 1])
        Descripción: Borrar un elemento de [Nombre de la Entidad 1]
        Roles Autorizados:
        - [Rol 1] ([Role 1])
            Condición: [Condición específica para el rol 1]
        - [Rol 2] ([Role 2])
            Condición: [Condición específica para el rol 2]
        - ...
        Condición Global: [Condición para que se pueda ejecutar la acción]
        Estado Resultante: [Estado al que se pasa después de ejecutar la acción]

...

### [Nombre de la Entidad 2] ([Entity Name 2])
Descripción: [Descripción breve de la entidad 2]

Campos:
- [Campo 1]: [Descripción del campo 1]
- [Campo 2]: [Descripción del campo 2]
- ...

Flujo de Estados:
- [Estado 1] ([State Name 1]): [Descripción del estado 1]
    Acciones habilitadas:
    - Obtener [Nombre de la Entidad 2] ([Entity Name 2])
        Descripción: Obtener un elemento de [Nombre de la Entidad 2]
        Roles Autorizados:
        - [Rol 1] ([Role 1])
            Condición: [Condición específica para el rol 1]
        - [Rol 2] ([Role 2])
            Condición: [Condición específica para el rol 2]
        - ...
        Condición Global: [Condición para que se pueda ejecutar la acción]
        Estado Resultante: [Estado al que se pasa después de ejecutar la acción]
    - Listar [Nombre de la Entidad 2] ([Entity Name 2])
        Descripción: Listar elementos de [Nombre de la Entidad 2]
        Roles Autorizados:
        - [Rol 1] ([Role 1])
            Condición: [Condición específica para el rol 1]
        - [Rol 2] ([Role 2])
            Condición: [Condición específica para el rol 2]
        - ...
        Condición Global: [Condición para que se pueda ejecutar la acción]
        Estado Resultante: [Estado al que se pasa después de ejecutar la acción]
    - Crear [Nombre de la Entidad 2] ([Entity Name 2])
        Descripción: Crear un nuevo elemento de [Nombre de la Entidad 2]
        Roles Autorizados:
        - [Rol 1] ([Role 1])
            Condición: [Condición específica para el rol 1]
        - [Rol 2] ([Role 2])
            Condición: [Condición específica para el rol 2]
        - ...
        Condición Global: [Condición para que se pueda ejecutar la acción]
        Estado Resultante: [Estado al que se pasa después de ejecutar la acción]
    - Editar [Nombre de la Entidad 2] ([Entity Name 2])
        Descripción: Editar un elemento de [Nombre de la Entidad 2]
        Roles Autorizados:
        - [Rol 1] ([Role 1])
            Condición: [Condición específica para el rol 1]
        - [Rol 2] ([Role 2])
            Condición: [Condición específica para el rol 2]
        - ...
        Condición Global: [Condición para que se pueda ejecutar la acción]
        Estado Resultante: [Estado al que se pasa después de ejecutar la acción]
    - Borrar [Nombre de la Entidad 2] ([Entity Name 2])
        Descripción: Borrar un elemento de [Nombre de la Entidad 2]
        Roles Autorizados:
        - [Rol 1] ([Role 1])
            Condición: [Condición específica para el rol 1]
        - [Rol 2] ([Role 2])
            Condición: [Condición específica para el rol 2]
        - ...
        Condición Global: [Condición para que se pueda ejecutar la acción]
        Estado Resultante: [Estado al que se pasa después de ejecutar la acción]

...

## Acciones Personalizadas

### [Nombre de la Acción 1] ([Action Name 1])
Descripción: [Descripción breve de la acción 1]

Roles Autorizados:
- [Rol 1] ([Role 1])
    Condición: [Condición específica para el rol 1]
- [Rol 2] ([Role 2])
    Condición: [Condición específica para el rol 2]
- ...

Parámetros:
- [Parámetro 1]: [Descripción del parámetro 1]
- [Parámetro 2]: [Descripción del parámetro 2]
- ...

### [Nombre de la Acción 2] ([Action Name 2])
Descripción: [Descripción breve de la acción 2]

Roles Autorizados:
- [Rol 1] ([Role 1])
    Condición: [Condición específica para el rol 1]
- [Rol 2] ([Role 2])
    Condición: [Condición específica para el rol 2]
- ...

Parámetros:
- [Parámetro 1]: [Descripción del parámetro 1]
- [Parámetro 2]: [Descripción del parámetro 2]
- ...

...