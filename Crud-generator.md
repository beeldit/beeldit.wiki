# Repositorios
Front: https://github.com/beeldit/crud-generator

Back: https://github.com/beeldit/crud-generator-ws

# ¿Para que sirve el **hive** de **Crud generator**?
Este hive te provee de un panel de administración para definir módulos y modelos que formen parte del módulo.
Una vez definidos estos modelos. se da la opción de publicarlos. Esta acción significa que nuestras abejas obreras crearán automáticamente el modelo publicado tanto en el proyecto de Laravel como el Projecto React que se haya indicado en el formulario de publicación.

Pero nuestras abejas solo pondrán la semilla del que será tu nuevo software. Una vez publicado el módulo tendrás que continuar con el desarrollo en base a nuestras indicaciones.

# ¿Como usar el **hive** de **Crud generator**?

1. Inicializa tus proyectos segun las instrucciones: https://github.com/beeldit/beeldit/wiki/Set-up
3. Tras hacer login en el sistema veremos en el menú varias secciones que nos ayudarán a crear los nuevos módulos y modelos que necesitemos para nuestro sistema.
5. Ejecuta el comando para correr las queues con sudo 
`sudo php artisan queue:work --queue=high,default`
6. Añadir en AuthServiceProvider `$this->registerPolicies();` dentro del boot()
7. Añadir lineas de reemplazo:

**api.php**

`/**<newRoutes>**/`  <= donde quieras que se inyecten las nuevas rutas

**Providers/AuthServiceProvider.php**

`/**<newImports>**/` <= debajo de la última importación

`/**<newPolicies>**/` <= debajo del último registro de policies

8. Instalar las siguientes librerias npm en back:

`npm i he --save`

`npm i lodash --save`

`npm i moment --save`

`npm i mysql2 --save`

`npm i plop --save`

`npm i pluralize --save`

`npm i npx --save`

9. Añadir comando en los scrips del packages.json del back

`"plop": "plop --plopfile ./packages/beeldit/crud-generator-ws/js/plop-templates/plopfile.js"`

10. Asegurarse que el packages.json del back no tiene type: "module"

## Modules

En este listado tendremos todos los módulos creados en la aplicación. Los módulos los usaremos para crear paquetes con modelos que queramos que no estén en la raíz del proyecto. 
Por ejemplo, si quisieramos crear en laravel un nuevo paquete para beeldit podríamos crear un nuevo módulo con el nombre que queramos, el namespace Beeldit\\NombreDelModulo y el path /packages/beeldit/nombre-del-modulo.
Esto solo afecta a Laravel ya que en react siempre se va a crear en una carpeta src/modules

## Models

En este listado tendremos todos los modelos creados en la aplicación.
Para crear un modelo nuevo solo tenemos que meter obligatoriamente el nombre de la clase. El módulo asociado es opcional ya que se puede querer crear modelos en la raiz del proyecto. Si lo rellenamos el modelo de Laravel se generará segun lo explicado en el apartado de Modules
Una vez creado lo veremos en la tabla y tendremos la opción de publicar. Publicar un modelo significa que se va a crear en laravel y en react la estructura necesaria para empezar a desarrollar todo el crud para ese modelo. Los campos del formulario de publicación son para indicar la ruta del proyecto react y laravel donde se quieren crear el crud del módulo. Si lo dejamos vacío cogerá por defecto los valores configurados en el config de laravel llamado crud-generator.

## ¿Como crear un nuevo crud?

Una vez que hemos publicado el modelo, estos serían los pasos a seguir:

## En back

#### Configuración del config

¿Que pasa si se queda vacío el select?

#### Implementación de las reglas de los requests

#### Implementación del policy

#### Ejecutar comando para asignar roles

#### Probar en postman

### En front

- Añadimos las propiedades del modelo en el modelo creado en la carpeta modules/{nombre_del_modelo}/models

- Nos vamos al fichero modules/{nombre_del_modelo}/tableConfig

- En las columnas añadimos tantas columnas como queramos. Los parametros son:

* name: nombre de la columna (no tiene efecto)
* label: label que se mostrará en la columna
* key: el path de acceso al objeto. Se puede acceder a propiedades de array mediante dot notation

- Nos vamos a la carpeta components, al fichero de formulario y modificamos el esquema con los campos que queremos mostrar en el formulario.
Usa una librería para crear el schema: https://rjsf-team.github.io/react-jsonschema-form/docs/

- En panel-components añadir una ruta nueva en el items y en el Routes

#### Tablas

#### Formularios

#### Listados

#### Acciones

Tipos de acciones que podemos querer añadir:
- Acción con formulario
- Acción con con confirmación


#### Campos