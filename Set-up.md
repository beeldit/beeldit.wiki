# Inicialización de proyectos Laravel y React

## Laravel
1. Genera tu proyecto Laravel

`composer create-project laravel/laravel {nombre del proyecto}`

2. En el proyecto de Laravel, crea en el directorio raiz la carpeta modules/beeldit (En un futuro se podrá hacer mediante composer) y clona el repositorio de back.

No olvides añadir esta carpeta en gitignore para que no se versione


## React
1. Genera tu proyecto React

`npx create-react-app freelance-job-log --template typescript`

`npm install node-sass`

2. En el proyecto de React, crea dentro de src la carpeta packages/beeldit (En un futuro se podrá hacer mediante npm) y clona el repositorio de front

No olvides añadir esta carpeta en gitignore para que no se versione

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
        "@react-admin-panel-factory/*": ["./src/modules/react-admin-panel-factory/*"],
        "@react-users-and-access-factory/*": ["./src/modules/react-users-and-access-factory/*"],
        "@main/*": ["./src/*"]
      }
  },
}
```

En el archivo tsconfig.json añadre estas lineas al final del json:

```json
"exclude": [
    "src/modules/beeldit/corefactory/plop-templates/*",  
],
"extends": "./tsconfig.paths.json"
```

Instala las siguientes librerias

`npm i react-app-rewired`
`npm i customize-cra`

Añade el siguiente fichero config-overrides.js en la raiz del proyecto:
```js
const { override, addWebpackAlias } = require('customize-cra');
const path = require('path');

module.exports = override(
  addWebpackAlias({
    '@react-admin-panel-factory': path.resolve(__dirname, 'src/modules/react-admin-panel-factory'),
    '@react-users-and-access-factory': path.resolve(__dirname, 'src/modules/react-users-and-access-factory'),
    '@main': path.resolve(__dirname, 'src')
  })
);

```
y en el pacjage.json cambia los scripts de start, build y test por estos:
```
"start": "react-app-rewired start",
"build": "react-app-rewired build",
"test": "react-app-rewired test"
```
