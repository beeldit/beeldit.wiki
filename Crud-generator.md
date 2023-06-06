# Repositorios
Front: https://github.com/beeldit/crud-generator

Back: https://github.com/beeldit/crud-generator-ws

# ¿Para que sirve el **hive** de **Crud generator**?
Este hive te provee de un panel de administración para definir módulos y modelos que formen parte del módulo.
Una vez definidos estos modelos. se da la opción de publicarlos. Esta acción significa que nuestras abejas obreras crearán automáticamente el modelo publicado tanto en el proyecto de Laravel como el Projecto React que se haya indicado en el formulario de publicación.

Pero nuestras abejas solo pondrán la semilla del que será tu nuevo software. Una vez publicado el módulo tendrás que continuar con el desarrollo en base a nuestras indicaciones.

# ¿Como usar el **hive** de **Crud generator**?

1. Inicializa tus proyectos segun las instrucciones: https://github.com/beeldit/beeldit/wiki/Set-up
2. Publicar la configuración mediante `php artisan vendor:publish` (Tendrás que seleccionar el paquete de crud generator)
3. Tras hacer login en el sistema veremos en el menú varias secciones que nos ayudarán a crear los nuevos módulos y modelos que necesitemos para nuestro sistema.

## Modules

## Models

En este listado tendremos todos los modelos creados en la aplicación.
Para crear un modelo nuevo solo tenemos que meter obligatoriamente el nombre de la clase. El módulo asociado es opcional ya que se puede querer crear modelos en la raiz del proyecto.
Una vez creado lo veremos en la tabla y tendremos la opción de publicar. Publicar un modelo significa que se va a crear en laravel y en react la estructura necesaria para empezar a desarrollar todo el crud para ese modelo. Los campos del formulario de publicación son para indicar la ruta del proyecto react y laravel donde se quieren crear el crud del módulo. Si lo dejamos vacío cogerá por defecto los valores configurados en el config de laravel llamado crud-generator.

