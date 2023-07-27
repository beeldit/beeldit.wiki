# Inicialización de proyectos Laravel y React

## Laravel
1. Genera tu proyecto Laravel

`composer create-project laravel/laravel {nombre del proyecto}`

2. Instala la libreria jwt-auth

https://jwt-auth.readthedocs.io/en/develop/laravel-installation/

3. Instala la libreria spatie/laravel-permission

https://spatie.be/docs/laravel-permission/v5/installation-laravel

4. Instalar libreria spatie/log-activities

https://spatie.be/docs/laravel-activitylog/v4/installation-and-setup

5. Instalar librería spatie/media

https://spatie.be/docs/laravel-medialibrary/v10/installation-setup

6. En el proyecto de Laravel, crea en el directorio raiz la carpeta packages/beeldit (En un futuro se podrá hacer mediante composer) para clonar los repositorios siguientes

No olvides añadir esta carpeta en gitignore para que no se versione

7. Dentro de la carpeta que hemos creado haz clone de los hives de **core**, **Crud generator** y **User and access**

Core: https://github.com/beeldit/core-ws.git

Crud generator: https://github.com/beeldit/crud-generator-ws.git

User and access: git@github.com:beeldit/users-and-access-ws.git

8. Configura los namespace
En el archivo composer.json añade en el array de psr-4 los siguientes elementos:
```json
"Beeldit\\Core\\": "packages/beeldit/core-ws/src",
"Beeldit\\UsersAndAccess\\": "packages/beeldit/users-and-access-ws/src",            
"Beeldit\\CrudGenerator\\": "packages/beeldit/crud-generator-ws/src"
```

9. Añade los providers

En el archivo config/app.php registra estos providers

```php
Beeldit\Core\CoreServiceProvider::class,
Beeldit\CrudGenerator\CrudGeneratorServiceProvider::class,
Beeldit\UsersAndAccess\UsersAndAccessServiceProvider::class
```

10. En el archivo auth.php cambiar defaults.guard, el  guards y el providdr.users.model de la siguiente manera:
```
'defaults' => [
        'guard' => 'api',
        'passwords' => 'users',
    ],
 'guards' => [
        'api' => [
            'driver' => 'jwt',
            'provider' => 'users',
            'hash' => false,
        ],
    ],
'providers' => [
        'users' => [
            'driver' => 'eloquent',
            'model' => Beeldit\UsersAndAccess\Models\User::class,
        ],
    ],
```

11. En los middlewareAliases del fichero app/Http/Kernel.php añadir 
`'enableQueryScopeMiddleware' => \Beeldit\Core\Middlewares\EnableQueryScopeMiddleware::class,`

12. Configurar Laravel para funcionar con queues
https://laravel.com/docs/10.x/queues#driver-prerequisites

13. Cambiar el package.json

```
{
    "scripts": {
        "dev": "vite",
        "build": "vite build",
        "plop": "plop --plopfile ./packages/beeldit/crud-generator-ws/js/plop-templates/plopfile.js"
    },
    "devDependencies": {
        "axios": "^1.1.2",
        "env-cmd": "^10.1.0",
        "laravel-vite-plugin": "^0.7.5",
        "vite": "^4.0.0"
    },
    "dependencies": {
        "dotenv": "^16.3.1",
        "he": "^1.2.0",
        "lodash": "^4.17.21",
        "moment": "^2.29.4",
        "mysql2": "^3.4.2",
        "npx": "^10.2.2",
        "plop": "^3.1.2",
        "pluralize": "^8.0.0"
    }
}

```

## React
1. Genera tu proyecto React

`npx create-react-app freelance-job-log --template typescript`

`npm install node-sass --save-dev`

2. En el proyecto de React, crea dentro de src la carpeta modules/beeldit (En un futuro se podrá hacer mediante npm) y para clonar los repositorios de beeldit tal y como se señala posteriormente

No olvides añadir esta carpeta en gitignore para que no se versione

3. Instalar las siguientes librerias 

`npm i react-app-rewired --save-dev`

`npm i customize-cra --save-dev`

`npm i env-cmd --save-dev`

`npm i react-bootstrap --save`

`npm i react-router-dom --save`

`npm i @fortawesome/fontawesome-free --save`

`npm i @fortawesome/fontawesome-svg-core --save`

`npm i @fortawesome/free-solid-svg-icons --save`

`npm i @fortawesome/free-solid-svg-icons --save`

`npm i @fortawesome/react-fontawesome --save`

`npm i plop --save-dev`

`npm i @rjsf/validator-ajv8 --save`

`npm i @rjsf/utils --save`

`npm i react-dropzone --save`

`npm i i18next --save`

`npm i react-select --save`

`npm i moment --save`

`npm i react-i18next --save`

`npm i @rjsf/core --save`

`npm i axios --save`

`npm i bootstrap --save`

`npm i react-quill --save`

`npm i pluralize --save`

`npm i mysql2 --save`
 
`npm i @rjsf/bootstrap-4 --save --force`

`npm i @tinymce/tinymce-react --save --force`

Añadir en el package.json la licencia de fontawesome al final del documento
`
"babelMacros": {
    "fontawesome-svg-core": {
      "license": "free"
    }
  }
`

Añade este script en el package.json
`"plop": "plop --plopfile ./src/modules/beeldit/crud-generator/plop-templates/plopfile.js"`

3. Dentro de la carpeta que hemos creado haz clone de los hives de **core**, **Crud generator** y **User and access**

Core: https://github.com/beeldit/core

Crud generator: https://github.com/beeldit/crud-generator

User and access: https://github.com/beeldit/user-and-access

4. Configura los namespaces
En la raiz del proyecto añade un archivo tsconfig.paths.json con este contenido:

```json
{
  "compilerOptions": {
    "baseUrl": ".",
    "paths": {
        "@beeldit/*": ["./src/modules/beeldit/*"],        
        "@main/*": ["./src/*"]
      }
  },
}
```

En el archivo tsconfig.json añadre estas lineas al final del json:

```json
"exclude": [
    "src/modules/beeldit/crud-generator/plop-templates/*",
],
"extends": "./tsconfig.paths.json"
```

Añade el siguiente fichero config-overrides.js en la raiz del proyecto:
```js
const { override, addWebpackAlias } = require('customize-cra');
const path = require('path');

module.exports = override(
  addWebpackAlias({    
    '@beeldit': path.resolve(__dirname, 'src/modules/beeldit'),
    '@main': path.resolve(__dirname, 'src')
  })
);

```
y en el package.json cambia los scripts de start, build y test por estos:
```
"start": "react-app-rewired start",
"build": "react-app-rewired build",
"test": "react-app-rewired test",
"build-css": "node-sass src/scss -o src/css",
"plop": "plop --plopfile ./src/modules/beeldit/crud-generator/plop-templates/plopfile.js",
"watch-css": "npm run build-css && node-sass src/scss -o src/css --watch --recursive",
```

5. Otros
Añade en las opciones de compilación de tsconfig.json la siguiente linea:

`"downlevelIteration": true`

6. Genera los componentes para la estructura de panel:

`npm run plop panel`

7. Añadir en la raiz del proyecto un fichero .env con la ruta del back:

REACT_APP_API_URL=http://localhost/freelance-job-log-ws/public/api/v1
