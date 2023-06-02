# Repositorios
Front: https://github.com/beeldit/crud-generator

Back: https://github.com/beeldit/crud-generator-ws

# ¿Para que sirve el **hive** de **Crud generator**?
Este hive te provee de un panel de administración para definir módulos y modelos que formen parte del módulo.
Una vez definidos estos modelos. se da la opción de publicarlos. Esta acción significa que nuestras abejas obreras crearán automáticamente el modelo publicado tanto en el proyecto de Laravel como el Projecto React que se haya indicado en el formulario de publicación.

Pero nuestras abejas solo pondrán la semilla del que será tu nuevo software. Una vez publicado el módulo tendrás que continuar con el desarrollo en base a nuestras indicaciones.

# ¿Como usar el **hive** de **Crud generator**?

1. Genera tu proyecto Laravel y tu proyecto React.

Crear proyecto de laravel

`composer create-project laravel/laravel {nombre del proyecto}`

Crear proyecto de React

`npx create-react-app freelance-job-log --template typescript`

`npm install node-sass`

2. En el proyecto de Laravel, crea en el directorio raiz la carpeta packages/beeldit (En un futuro se podrá hacer mediante composer) y clona el repositorio de back.

No olvides añadir esta carpeta en gitignore para que no se versione

3. En el proyecto de React, crea dentro de src la carpeta packages/beeldit (En un futuro se podrá hacer mediante npm) y clona el repositorio de front

No olvides añadir esta carpeta en gitignore para que no se versione