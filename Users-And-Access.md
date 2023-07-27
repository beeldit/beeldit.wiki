## ¿Para que sirve el hive de Users and access?

Este hive te provee de varias cosas:
* Un back para todo el proceso de autenticación, registro, cambio de contraseña, email de registro y reseteo de contraseña.
* Gestión de roles y permisos
* Pantalla de login
* Panel de administrador con gestión de usuarios

## ¿Como usarlo?

* Seguir instrucciones de [Setup](https://github.com/beeldit/beeldit/wiki/Set-up)
* Crear en la carpeta config un nuevo fichero llamado roles donde configuraremos los roles y privilegis.
Este puede ser un ejemplo de fichero:
```
<?php
return [
    'roles' => [
        'admin',
        'pharmacy',
        'commercial',
    ],
    'role_groups' => [
        'admin' => [
            'users_admin',
        ],
        'pharmacy' => [
        ],
        'commercial' => [
        ],
    ],
    'groups' => [
        'all_menu_entries' => [ // For the moment we keep empty
        ],
        'users_admin' => [
            'users.show',
            'users.index',
            'users.store',
            'users.update',
            'users.destroy',
        ],
        /**<newPermissions>**/ // Dont touch nor remove
    ]
];
```
* En laravel crea un seeder para crear almenos un usuario de tipo administrador
* En laravel crear un seeder como este para que se le asigne el role al usuario creado
```
<?php

namespace Database\Seeders;

use Illuminate\Database\Seeder;
use LaravelUsersAndAccessFactory\Models\User;

class RoleSeeder extends Seeder
{
    /**
     * Run the database seeds.
     */
    public function run(): void
    {
        $admin = User::find(1);
        $admin->assignRole('admin');
    }
}
```
* Añadir en el DatabaseSeeder, la ejecución del seeder de usuario, el comando para generar roles y privilegios y el seeder para añadir los roles al usuario
```
public function run(): void
    {
        $this->call([
            UserSeeder::class,            
        ]);
        Artisan::call('laravel-api-factory:roles');
        $this->call([
            RoleSeeder::class,
        ]);
    }
```
* Ejecutar `php artisan migrate --seed`
* En front ejecutar `npm start`e ir a la url: http://localhost:3000/login y entramos con las credenciales que hemos creado con el seeder
